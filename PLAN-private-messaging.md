# PLAN: batched private messages on Ethereum — a transport that speaks MLS

Status: **DRAFT v1 for review** · 2026-12-19

The goal is one messaging interface with two interchangeable transports:

- **MLS (private):** the standards-track group key agreement and message layer.
  The group secret never touches the chain; only ciphertext is published.
- **Ethereum (public):** the same interface, same key directory, same group
  model — but the group's key material and the batched ciphertext live on chain.

Tools written against this one interface should work with either transport, the
same way `txtx` makes a transaction's rewrite path invisible to its caller. The
Ethereum transport is deliberately *not* an MLS ciphersuite: it has no
`TreeKEM` ratchet and no forward-secret state chain, because on-chain state is
public and permanent. It is rather a **group data layer** with MLS-shaped
operations, so the shared interface is honest on both sides.

This plan builds on two pieces that already exist:

- [`utils/auth/src/KeyRegistry.sol`](../utils/auth/src/KeyRegistry.sol) — the
  encryption-key PKI: pluggable kinds (`keccak256(kind)`), account-authorized
  publishing via the existing contract-signature path, scopes, supersession and
  revocation. A conversation id is a natural **scope**.
- [`utils/contract-api/src/core/flow.ts`](../utils/contract-api/src/core/flow.ts)
  — GKE1 steps (`send`, `call`, `await`, `sign712`) and the multi-host
  interpreter. "Batched" here means the only on-chain operation per message
  batch is a single `call` step.

## 1. The shared interface

Both transports implement the same small set of operations. Nothing in the
interface mentions trees, ratchets, epochs, or block numbers.

```ts
export interface GroupMessaging {
  /** Create a group and add the initial members. */
  create(group: GroupId, members: Member[], opts?: CreateOpts): Promise<GroupState>;

  /** Add a member (the MLS "Add" proposal; on chain, a permissioned write). */
  addMember(group: GroupId, member: Member): Promise<GroupState>;
  removeMember(group: GroupId, member: Member): Promise<GroupState>;

  /** Encrypt one plaintext for every member, as one batch. */
  send(group: GroupId, plaintext: Uint8Array): Promise<MessageId>;

  /** Decrypt the messages addressed to a member since a cursor. */
  receive(group: GroupId, member: Member, cursor?: Cursor): Promise<Uint8Array[]>;

  /** Group identity as a caller can compare across transports. */
  describe(group: GroupId): Promise<GroupDescriptor>;
}
```

Design commitments:

- **One method set, two transports.** No transport-specific method appears in
  the interface; the caller picks a transport at construction.
- **Key identity is the `KeyRegistry`.** A `Member` is
  `{ account: Address, kind: Hex, pubkey: Hex }`, where `kind`/`pubkey` resolve
  through the registry. The shared interface never invents its own key format.
- **A group has a stable id.** `GroupId` is derived from the creator and a
  creation nonce, so it is the same identifier on both transports. The transport
  binds it to whatever its own anchors are (an MLS group context on one side, a
  contract address + scope on the other).
- **Ciphertext is opaque and authenticated.** The interface passes bytes through
  unchanged. For MLS those bytes are an MLS `PublicMessage`/`PrivateMessage`; for
  Ethereum they are the batched envelope described in §3.

## 2. The MLS transport

Thin: the reference implementation does the work. The adapter's only jobs are
mapping `Member` to an MLS credential, mapping `GroupId` to an MLS `GroupContext`
extension, and keeping MLS's own ordering guarantees intact (the client keeps
the group state; the transport merely moves ciphertext).

Open points: which MLS library (`openmls` in Rust, `ts-mls` in TS) is the
reference, and how passkey/SLH-DSA credentials are represented in an MLS
`LeafNode`. Both are implementation-time choices, not interface changes.

## 3. The Ethereum transport: batched, public state, private payload

The rule that makes this transport different from MLS: **the chain holds the
group's public key material (and never a private key), and a message batch is
one transaction.**

### 3.1 What is on chain

- **Group anchor.** A small contract per group, or one registry keyed by
  `GroupId`. It holds: the member set (as `KeyRegistry` key hashes), the group's
  current epoch, and a cursor of processed message ids.
- **The batch envelope.** Ciphertexts for all members of one send go into **one
  transaction**. To keep payloads off the hot path, the batch is written to
  calldata and only its commitment (`keccak256` of the serialized batch) is
  stored; readers reconstruct the batch from the transaction's data. This is the
  same "commit to a hash on chain, keep the bytes in calldata" shape GKE1 flows
  already use.
- **No plaintext, ever.** The transport is not trusted with message content: it
  is handed already-encrypted per-recipient payloads and only orders and commits
  them.

### 3.2 "Batched" precisely

The unit of work is **one send → one on-chain call**. The envelope carries the
per-recipient ciphertexts, the epoch it was sealed under, and a batch nonce.
One `call` step through `contract-api`'s existing flow interpreter submits it,
so the same approval/display/deflator path applies and the action is never
opaque bytecode.

- A single transaction may carry a **batch of independent sends** (what the
  participant asked for), which is what saves gas: witness hashing and the
  envelope commitment are paid once per batch, not once per message.
- Because calldata is cheaper than storage, the commitment is the only stored
  word per batch. A batch is ~ a few hundred bytes of fixed overhead plus the
  ciphertexts themselves.

### 3.3 Reading

Readers page by (group, epoch) and filter by their own key. The on-chain cursor
is a transaction/block reference; `receive` returns messages in chain order,
which is a total order both transports can agree on (MLS gets its order from
the delivery service; Ethereum gets it from the chain).

### 3.4 What does *not* carry over from MLS

Stated plainly so nobody expects it:

- **No forward secrecy from the chain.** On-chain data is permanent. Forward
  secrecy has to come from the key layer above the transport (short-lived keys,
  scope-scoped keys from `KeyRegistry`), never from the chain forgetting.
- **No TreeKEM / ratchet state.** Group keys are managed above the transport
  (an MLS session, or a simple sender-key scheme the transport does not
  interpret).
- **No sealed sender.** The `from` of an on-chain batch is public. Transport
  metadata is public by construction; only the payload is private.

## 4. Where the two meet

```ts
const mls = createMessaging({ transport: "mls", ... });
const eth = createMessaging({ transport: "ethereum", keyRegistry, flow, ... });
for (const m of [mls, eth]) {
  const group = await m.create(id, members);
  await m.send(id, plaintext);
  await m.receive(id, me);
}
```

The shared conformance suite (vectors, not implementation) pins:

- `GroupId` derivation is transport-independent.
- `describe()` returns the same member set and epoch shape on both.
- `send`/`receive` round-trip for 1..N recipients, including empty batches.
- A member removed is still readable for history but receives nothing new.
- A batch containing a ciphertext for an unknown member is rejected whole (the
  batch is atomic in both transports).

## 5. Milestones

- **M-1 — Interface + conformance vectors.** `GroupMessaging`,
  `Member`/`GroupId`/`Cursor`, the shared test-vector file, no implementations.
- **M-2 — Ethereum transport, one-to-one.** Single recipient, one send one call
  through `contract-api`, key discovered from `KeyRegistry`. Anvil e2e.
- **M-3 — Ethereum transport, batched.** Batching multiple sends into one
  transaction; gas measurements; atomic rejection of a bad batch.
- **M-4 — MLS transport.** Adapter over the chosen MLS library behind the same
  interface; the conformance suite runs on both transports.
- **M-5 — Tooling.** A minimal CLI/UI that lists groups and reads them via
  either transport, built once.

## 6. Open questions

- **MLS library + credential shape** (§2): `openmls` vs `ts-mls`; how SLH-DSA
  and passkey credentials map into an MLS `LeafNode`.
- **Group anchor deployment**: one contract per group (addressable, costs a
  deploy) vs one registry keyed by `GroupId` (cheaper, shared). A registry is
  the natural default; the group contract is the escape hatch.
- **Epoch semantics on chain**: who advances the epoch, and whether a rejected
  send advances it. Nothing in the interface depends on the answer.
- **Membership writes**: reusing `KeyRegistry` scopes for membership vs a
  separate membership set. Scopes are attractive but membership needs ordering.
- **Whether the Ethereum transport should also carry a `SenderKey`-style
  group-key distribution**, which would let it be used without MLS on the other
  side — a wiring choice, not an interface change.
- **Cost**: what a realistic batch costs at today's L1/L2 gas, and whether the
  commitment-only shape holds up for large groups.
