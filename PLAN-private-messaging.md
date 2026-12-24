# PLAN: batched private messages on Ethereum — a transport that speaks MLS

Status: **DRAFT v4 for review** · 2026-12-19

v4: made the ZK layer a planned part of the design instead of a footnote —
sender anonymity plus hidden membership (§3.2b), a K-1..K-4 milestone track
after the main one, and the v1 constraints that make those proofs land without
an interface break. The end state is vanilla MLS tooling over an anonymous
on-chain delivery layer.

v3: resolved the anchor (one registry keyed by `GroupId`), the group-key
distribution (on-chain, per-epoch, so the transport works without MLS), and
where validation lives (this layer). v2 aligned the plan with the permissionless
key registry.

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
operations — carrying its own per-epoch group-key distribution (§3.1a) so it
works standalone — so the shared interface is honest on both sides.

This plan builds on two pieces that already exist:

- [`utils/auth/src/KeyRegistry.sol`](../utils/auth/src/KeyRegistry.sol) — the
  encryption-key PKI: **permissionless** (no admin, no verifier registry, no
  kind allowlist), account-authorized publishing via the existing
  contract-signature path, convention-pinned kinds, scopes, supersession and
  revocation. A conversation id is a natural **scope**.
- [`utils/contract-api/src/core/flow.ts`](../utils/contract-api/src/core/flow.ts)
  — GKE1 steps (`send`, `call`, `await`, `sign712`) and the multi-host
  interpreter. "Batched" here means the only on-chain operation per message
  batch is a single `call` step.

## 0. The key layer this builds on

The messaging layer consumes the registry as-is, so its properties carry over
and constrain the design:

- **Kinds are convention, not registration.** A kind is a canonical name and its
  on-chain id is `keccak256(name)`. Names carry provenance and an exact pin —
  standards `<scheme>.std.<pin>`, papers `<scheme>.pub.<hash>`, autoresearch
  `<scheme>-ar.<commit>` — so two independent tools derive the same id without a
  shared registry. This matters for messaging because a *group algorithm* is a
  kind: a newly designed group key scheme can be used the moment its convention
  is agreed, with no chain upgrade.
- **The registry is a bulletin board, not a trust anchor.** It records what an
  account says its encryption keys are. Nothing on chain checks that a key is
  well-formed, so **the messaging layer must treat discovered keys as untrusted
  input**: validate length and structure for the kind before use, and fail
  closed. Registering bogus keys is out of the threat model (as with a bogus
  address), but a *reader* crashing or silently accepting a malformed key is
  not.
- **No possession proof exists, and the design must not assume one.** An account
  does not hold its encryption keys' private halves, so there is nothing for the
  chain to verify. A group therefore cannot bind membership to proof of key
  control at registration time; it establishes shared secrets when members
  actually speak (§3.2), not when they publish.
- **Supersession is atomic and revocation is immediate.** Discovery returns
  active keys newest-first, which is the only rotation signal the messaging
  layer needs.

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
  `{ account: Address, kindId: Hex, pubkey: Hex }`, where the pair resolves to a
  key the registry says the account published. The shared interface never
  invents its own key format, and it never re-derives a kind name — the `kindId`
  is taken from the registry, not guessed from a string.
- **A group has a stable id.** `GroupId` is derived from the creator and a
  creation nonce, so it is the same identifier on both transports. The transport
  binds it to its own anchor (an MLS group context on one side, a record in the
  `GroupId`-keyed group registry on the other — never a contract address, §3.1).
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

- **Group anchor: one registry keyed by `GroupId`.** A single shared contract
  holds every group: the member set (as `KeyRegistry` key hashes), the group's
  current epoch, the current group key, and a cursor of processed message ids.
  All groups share one deployment, so creating a group costs a storage write
  rather than a contract deploy, and readers have one address to watch. A group
  is addressed by `GroupId` (`keccak256` of creator and creation nonce), never
  by a contract address, which is what lets the id stay transport-independent.
- **The batch envelope.** Ciphertexts for all members of one send go into **one
  transaction**. To keep payloads off the hot path, the batch is written to
  calldata and only its commitment (`keccak256` of the serialized batch) is
  stored; readers reconstruct the batch from the transaction's data. This is the
  same "commit to a hash on chain, keep the bytes in calldata" shape GKE1 flows
  already use.
- **No plaintext, ever.** The transport is not trusted with message content: it
  is handed already-encrypted per-recipient payloads and only orders and commits
  them.
- **The stored record is the proof's public input.** Every field a sender proof
  would need (group id, epoch, batch commitment, membership root) is stored by
  v1, even where v1 could get away with less. That is deliberate: it is what
  lets a proof be *added over an existing commitment* rather than forcing a
  storage migration (§3.2b).

### 3.1a Group-key distribution is on chain

The Ethereum transport **carries its own group-key distribution** rather than
requiring MLS on the other side. A group's key material is a first-class,
on-chain, rotating value, so a group works standalone:

- Each group has a **current group key**, published to the registry's group
  record under an epoch. Advancing the epoch installs the next key.
- The current group key is itself distributed to members the same way messages
  are: sealed per member under each member's `KeyRegistry` encryption key, in a
  batched envelope. A member joins by collecting the sealed key for the current
  epoch; a member that missed a rotation collects the ones it lacks.
- Because distribution goes through the same batch shape as messages, the two
  share the validation, atomicity, and ordering rules below. There is no second
  mechanism to secure.
- This is a `SenderKey`-shaped scheme: what it buys is that every member can
  read the group and the group can rotate without an out-of-band channel. What
  it does **not** buy is per-pair forward secrecy or post-compromise security —
  those are the MLS transport's job (§2, §3.4), and a deployment that needs them
  uses MLS rather than this transport.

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

### 3.2a Trusting the member keys

The anchor's member set is a list of `KeyRegistry` key hashes, and the registry
is permissionless: nothing checked those keys when they were published. Two
rules follow, and they are part of the transport contract, not advice:

- **Validate here, in the shared layer, fail closed.** Validation lives in this
  layer (one implementation, both transports), not in the registry and not
  per transport. Before sealing to a member, the sender re-reads the key from
  the registry (it may have been revoked or superseded since the member set was
  written) and validates its bytes for its kind. An invalid or revoked key fails
  the whole batch rather than being skipped — a silently narrowed batch is a
  confidentiality bug, not a convenience.
- **Establish shared secrets by speaking, not by registering.** Since no
  possession proof exists, membership in the member set is an assertion. A
  member proves control of its key by successfully decrypting and by producing
  the group's next key material when the scheme calls for it. A member that
  never speaks is assumed to have a working key; nothing is lost if it does not,
  beyond that member being unable to read the group.

#### Validation may later become a proof

Keeping validation in this layer is also the migration path to stronger in-group
privacy. Today the sender reads and checks every member key locally, so the
sender learns the full membership and every member's key. The whole
validate-and-verify step is a self-contained function of public inputs (the
member set, the keys, their kinds), which makes it a candidate for a ZK proof:
the sender could prove "every member key in this batch is valid and unrevoked"
without revealing the member set, and the registry contract could check the
proof instead of trusting a committed list. That is not v1 — it is why v1 keeps
the check in one place rather than spreading it across transports.

### 3.2b Writing for a ZK layer

The Ethereum transport is built so two ZK proofs can be added **without
changing the interface or the storage layout**, and this shapes v1 decisions
rather than being a wish:

1. **Validation proof** (§3.2a): *every member key in this batch is valid and
   unrevoked* — hides the member set from the sender and from the chain.
2. **Sender proof**: *some current group member posted this ciphertext* — hides
   **which** member, replacing the public `from` writer check with a
   membership proof.

The second proof is what turns the transport into a substrate for **vanilla
MLS-style tooling**: once the chain accepts "a member wrote this" without
naming the member, the group record behaves like an anonymous delivery service,
and an MLS session can ride on top unmodified — order from the chain, sender
anonymity from the proof, secrecy from MLS itself. Neither proof is in v1, but
three v1 rules exist to make them land cleanly:

- **Keep decision logic `view` and self-contained.** Authorization and validation
  are pure functions of public inputs, called from thin non-`view` writers that
  only move state. Anything that would be inside a circuit is already isolated
  in one function rather than smeared through the call path.
- **Write inputs to a state transition as data, not as control flow.** A batch is
  a declared shape (member set, epoch, commitment, membership root), so a proof
  can attest to *that shape* without replaying the writer. Nothing branches on
  caller identity in a way a proof cannot express.
- **Commit before you post.** Members are identified by `KeyRegistry` key hashes,
  and a batch commits to its member set before the ciphertext arrives. A
  membership- or validation-proof therefore has a stable, already-on-chain
  statement to prove about — the proof is added over an existing commitment
  rather than retrofitted onto a mutable list.

Concretely, v1 should keep the `from` of a batch as *authorization data the
writer checks* rather than as the only thing binding a batch to its author, so
that v2 can swap that check for `verifyProof(senderProof, publicInputs)` with no
layout change. The public inputs a sender proof needs — group id, epoch, batch
commitment, current membership root — are exactly the fields §3.1 already
stores, which is why that section commits to them now.

### 3.3 Reading

Readers page by (group, epoch) and filter by their own key. The on-chain cursor
is a transaction/block reference; `receive` returns messages in chain order,
which is a total order both transports can agree on (MLS gets its order from
the delivery service; Ethereum gets it from the chain).

### 3.4 What does *not* carry over from MLS

Stated plainly so nobody expects it:

- **No forward secrecy from the chain.** On-chain data is permanent. Forward
  secrecy has to come from the key layer above the transport (short-lived keys,
  scope-scoped keys from `KeyRegistry`), never from the chain forgetting. The
  on-chain group key (§3.1a) rotates, but a compromised past epoch key stays
  compromised for the ciphertext that epoch produced.
- **No post-compromise security.** A `SenderKey`-shaped distribution has no
  healing property: after a key leaks, the group is only as private as its next
  rotation. MLS's ratchet is what restores security after compromise, and this
  transport does not have it.
- **No TreeKEM / ratchet state.** Group keys are managed above the transport
  (an MLS session, or the on-chain group key in §3.1a, which the transport
  distributes but does not itself ratchet).
- **No sealed sender.** The `from` of an on-chain batch is public. Transport
  metadata is public by construction; only the payload is private. The sender
  proof in §3.2b is what would change this (K-2); v1 keeps the field so the
  proof can replace the check rather than the shape.
- **No hidden membership — yet.** The member set lives in the group record. The
  validation proof in §3.2b is what would hide it (K-1); until then, group
  membership is public.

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
- **A revoked or superseded member key fails the batch**, and a rotated key is
  picked up on the next send without re-creating the group — the rotation path
  the permissionless registry makes the only revocation signal (§0).
- **A malformed key for its kind fails the batch** rather than being skipped or
  accepted, pinning the fail-closed rule in §3.2a.
- **A new member can read only from its join epoch**, and a member that missed
  epochs collects each one it lacks (§3.1a) — the group-key distribution
  contract, which only the Ethereum transport implements today.
- **The validation and authorship decisions are pure `view` functions of public
  inputs** (§3.2b), asserted structurally so K-1/K-2 can substitute a proof for
  the check without touching the writer. This one is about *shape*, not
  behaviour: it fails if a decision needs state a circuit could not see.

## 5. Milestones

- **M-1 — Interface + conformance vectors.** `GroupMessaging`,
  `Member`/`GroupId`/`Cursor`, the shared test-vector file, no implementations.
  Includes the key-validation wrapper (§3.2a) so both transports share one
  fail-closed read path from the start.
- **M-2 — Ethereum transport, one-to-one.** Single recipient, one send one call
  through `contract-api`, key discovered from `KeyRegistry`, validated and
  re-read at send time. Anvil e2e, including a revoked-key rejection.
- **M-3 — Ethereum transport, batched.** Batching multiple sends into one
  transaction; gas measurements; atomic rejection of a bad batch; rotation via
  supersession picked up without re-creating the group.
  *Done.* `sendBatch(id, plaintexts)` seals N messages to every member and
  commits once. `messageIndex` is inside the commitment, so a reader reassembles
  separate sends in author order. `batchShapeErrors` rejects a batch before
  signing unless every message reaches every member exactly once — atomic, never
  narrowed. Measured on Anvil (1 member, 8 messages): 1,415,676 gas across 8
  transactions vs 159,547 in one batch, **88.7% less per message**. Rotation is
  picked up by `resolveBatch`, which re-reads each member's current key from
  `KeyRegistry` at send time and refuses the batch if any is missing, revoked,
  wrong-length, or of an undeclared kind — `RecipientResolutionError` lists every
  bad recipient. This also closes the M-2 gap where the transport sealed to the
  member set's stored key material without re-reading the registry.
- **M-4 — On-chain group-key distribution.** The `GroupId`-keyed group registry
  and per-epoch group key (§3.1, §3.1a): create a group, seal the current key to
  every member through the batch path, advance the epoch, and let a member
  collect the epochs it missed. This is what makes the Ethereum transport usable
  without MLS on the other side.
  *Done.* `GroupRegistry` stores a group-key commitment per epoch
  (`groupKeyAtEpoch`, `groupKeyOf`) and never the key. Two enforcement points
  matter: **a membership change must rotate** (`KeyRequiredOnMembershipChange`),
  because a removed member still holds the previous key and would otherwise read
  everything sent after leaving; and `rotateGroupKey` covers rotating without a
  membership change. The key is derived (`deriveGroupKey`) and distributed
  through the same batched, per-member sealed path as a message, marked
  `kind: "group-key"` inside the commitment so `receive` does not surface it as a
  message. `collectGroupKey` finds the sealed copy and checks it against the
  chain's commitment — a mismatch means the member missed a rotation.
- **M-5 — MLS transport.** Adapter over the chosen MLS library behind the same
  interface; the conformance suite runs on both transports.
  *Done.* `MlsTransport` over `ts-mls` (RFC 9420, optional peer dependency).
  Resolved both open points from §2: `ts-mls` is the reference library, and an
  MLS credential carries the account address as a basic identity (no
  passkey/SLH-DSA credential type yet). The suite now runs green on both
  transports, and forcing that exposed three on-chain assumptions baked into it:
  epochs start at zero (MLS runs a commit per member), one membership change
  advances the epoch by exactly one, and a member can read messages addressed to
  it including its own. The first two are transport-specific counters, now
  asserted as monotonic; the third is real — MLS cannot re-decrypt its own
  ciphertext, so the transport keeps sent and read plaintexts to preserve the
  interface's read contract. Membership requires a published key package and an
  explicit join from a Welcome carrying the ratchet tree, which is the MLS shape
  of §3.2a's "seal to the right recipient".
- **M-6 — Tooling.** A minimal CLI/UI that lists groups and reads them via
  either transport, built once.
  *Done.* `myth-msg` (`node dist/cli-main.js`), configured by env vars: `list`,
  `create`, `describe`, `send`, `read`. Verified end to end against Anvil across
  separate process invocations (create → two sends → read returns both messages).
  State is a JSON file with 0600 permissions, holding posted batches so `read`
  verifies calldata against the commitment without an indexer. The default cipher
  is pass-through and every confidentiality-implying command warns about it. MLS
  groups are listed and described but not read: a ratchet tree cannot be rebuilt
  from a JSON file, and how to persist it is a design decision this tool does not
  make.

### ZK track (after the main track)

These are deferred, but the main track is designed so they land without an
interface break, a storage migration, or a second transport (§3.2b). Each is
independently shippable.

- **K-1 — Validation proof.** Prove *every member key committed in this batch is
  valid, unrevoked, and of a pinned kind* without revealing the member set. The
  circuit's inputs are exactly §3.2a's validation function plus the membership
  root §3.1 already stores; the writer checks the proof instead of trusting a
  committed list. Delivers hidden membership for senders and on chain. Gate: the
  validation function must still be a single `view` function (M-1's shape) — if
  it has drifted, fix that first.
- **K-2 — Sender proof.** Prove *some current group member authored this
  ciphertext* without revealing which. Public inputs: group id, epoch, batch
  commitment, membership root (all already stored). This is what removes the
  public `from` from §3.4 and turns the group record into an anonymous delivery
  service.
- **K-3 — Vanilla MLS on top.** With K-1 and K-2 in place, run an MLS session
  unmodified: the chain supplies order and sender anonymity, MLS supplies
  forward secrecy and post-compromise security. This is the end state the plan
  is built toward — it is where the two "no forward secrecy / no PCS" caveats in
  §3.4 stop applying, because MLS provides them rather than the transport.
- **K-4 — Prove-and-verify in one deployment path.** Bundle the circuits' verifier
  keys and the registry's proof check so a deployment enables K-1/K-2 with a
  configuration change, and without K-1/K-2 a group still runs exactly as M-4
  shipped (fail-open to the current committed-list behaviour, never a broken
  group).

Design constraints the main track must respect for these to be possible:

- No decision logic in the writer that a circuit could not express (no branching
  on caller identity as the *only* binding of a batch to its author — §3.2b).
- No state whose canonical form differs from the data a proof would attest to.
- Validation and authorization stay `view` and single-sourced; a duplicated
  check in a second place is a proof that cannot be written.

## 6. Resolved and open

Decided (v3):

- **Group anchor deployment:** **one registry keyed by `GroupId`.** Creates cost
  a storage write, not a deploy; `GroupId` stays an id, never an address (§3.1).
- **Group-key distribution:** **the Ethereum transport carries its own**, as a
  `SenderKey`-shaped per-epoch key sealed to members through the same batch path
  as messages, so the transport works without MLS on the other side (§3.1a).
  It does not provide forward secrecy or post-compromise security; MLS remains
  the choice when those are needed.
- **Malformed-key validation:** **here**, in the shared layer, once — fail
  closed (§3.2a). Deliberately the single place a later ZK validation proof
  would replace, so the stronger in-group privacy guarantee lands in one module
  instead of across transports.
- **ZK is a planned layer, not a later bolt-on** (§3.2b, §5 K-1..K-4): validation
  and sender authorship become proofs after the main track, and the main track
  is shaped so they land without an interface break or storage migration. The
  end goal is vanilla MLS tooling over an anonymous on-chain delivery layer.

Still open:

- **MLS library + credential shape** (§2): `openmls` vs `ts-mls`; how SLH-DSA
  and passkey credentials map into an MLS `LeafNode`.
- **Epoch semantics on chain**: who may advance the epoch (any member, or the
  sender of the batch that triggered it), and whether a rejected send advances
  it. Nothing in the interface depends on the answer, but §3.1a makes it
  load-bearing for group-key rotation, so it needs a decision before M-3.
- **Group-key scheme details**: whether the per-epoch key is a single symmetric
  key or per-sender keys under a shared root, and how a member proves it holds
  the current epoch when advancing it.
- **Membership writes**: reusing `KeyRegistry` scopes for membership vs a
  separate ordered membership set in the group record. Scope selects the traffic
  class; the record keeps the ordered set, because scope alone cannot express
  "this key, at this epoch".
- **Cost**: what a realistic batch costs at today's L1/L2 gas, and whether the
  commitment-only shape holds up for large groups — now including the per-epoch
  key distribution, which adds one sealed envelope per member per rotation.
- **Group algorithm as a kind**: nothing stops a group from advertising its
  key-agreement algorithm as a pinned kind (`<scheme>-ar.<commit>`), letting
  peers negotiate a scheme from chain state alone. Worth adopting once one
  autoresearched scheme is worth standardizing.
- **ZK circuit design (K-1..K-4)**: which proving system and where proofs are
  checked (in the group registry vs a dedicated verifier), how the membership
  root is maintained so a proof can be made against it cheaply, and whether K-2's
  sender proof also needs to attest to the epoch's group key. Deferred, but the
  v1 storage shape (§3.1) is chosen to keep these open rather than foreclose
  them.
