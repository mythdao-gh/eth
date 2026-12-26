# PLAN: WOTS+C as a shared standard (`eth/wots`)

Status: **implemented** · 2026-12-26 (package at `eth/utils/wots`)

Measured: `WotsC.verify` = **81,891 gas** (target ≤ 400k); forge 17/17, JS 5/5,
Rust 2/2; `WotsCAccount` rotation + reuse refusal, `WotsCLinkable` bind to
(role, this, counterpart) + single use; floret `wotsSignerModule` rotates its
leaf index (floret suite 48/48).

One WOTS+C variant, specified once, implemented four times against the same
vectors, and used for three jobs:

1. **Dependency-cycle links.** A contract that must be told another contract's
   address — an address that cannot exist until that other contract is deployed,
   which itself needs an address — is configured **once**, permissionlessly and
   trustlessly, by presenting a pre-signed WOTS+C signature at construction.
2. **A stateful signer for floret** (a smart account) whose key **rotates on
   every signature**, because WOTS+C is one-time by construction.
3. **The Flutter/site build signing** already shipped in `websites` keeps
   working, now against this spec rather than a local copy.

## 1. The variant (pinned)

This is leanXMSS's WOTS+C, pinned to its exact parameters so the four
implementations are bit-identical. Everything here repeats
`spec/SPEC-wots-c.md`, which is the normative document.

```text
hash        Th(P, A, M) = truncate_16(Keccak256(P ‖ A ‖ M))
            P: 16-byte public parameter    A: 16-byte address
            A = [lo:4 LE ‖ hi:3 LE ‖ t ‖ step<<5 | 0:8]
            t = PRF 0, CHAIN 1, LEAF 2, MSG 12;  hi = field | layer<<23
digest      n = 16 bytes, w = 2 bits, DIGITS = 64, ZERO_DIGITS = 6, V = 58
codeword    the 64 2-bit digits: last 6 zero, first 58 sum to TARGET_SUM = 106
randomizer  R = 16 bytes; signer grinds R until the digest is a codeword
signature   (R, [58 × 16-byte chain values])
public key  (P, leaf)  where leaf = Th(P, LEAF(A_e), [58 chain ends])
```

A signature verifies by recomputing the digest from `(P, message, R)`, walking
each chain from the digit's position to its end, hashing the ends into the leaf,
and comparing against the pinned leaf.

**Cost.** 58 chains × up to 3 steps + the leaf hash + the digest ≈ 180 Keccak
permutations per verification, and the public key is 32 bytes. That is why this
variant: it is the cheapest post-quantum signature a contract can check without
a precedent pairing, and it is the one floret already ships.

## 2. `eth/wots` — the standard package

New package at `eth/utils/wots` (published as part of eth-utils, so every
mythdao repo pins it the same way it pins `@mythdao/contract-api`):

```text
eth/utils/wots/
  spec/SPEC-wots-c.md        normative: parameters, encodings, test vectors
  src/WotsC.sol              keccak/tweak/hash/chain/leaf/verify  (library)
  src/IWotsCVerifier.sol     verify(bytes32 pk, bytes32 message, bytes sig)
  src/WotsCRegistry.sol      pin a (context, pk) once; consumers read it
  src/WotsCLinkable.sol      base: a contract configured ONCE by a signature
  src/WotsCAccount.sol       ERC-4337 account, key rotates every signature
  src/WotsCAccountFactory.sol permissionless, unupgradeable deploys
  rust/                      reference signer/verifier (leanXMSS WOTS+C, std)
  js/                        signer for build-time + browser (already proven)
  vectors/                   the cross-language vectors (§5)
  test/                      forge tests incl. the 4-way vector check
```

`WotsC.sol` is written memory-first with 16-byte digests packed two to a word,
a `TC` helper for the tweakable hash, and no per-call allocation in the hot
loop. Target: **≤ 400k gas** per verification (measured, recorded in the spec).

### Permissionless, unupgradeable, and upgradeable

Every contract in this package ships in **both** forms, and the upgradeable form
uses the **same proxy targets** as the plain one:

- plain: `new WotsCAccount(...)`, `new WotsCLinkable(...)`
- upgradeable: `WotsCAccountProxy` / `WotsCLinkableProxy` (ERC-1967, one
  implementation each) with an `initialize` that carries exactly the plain
  constructor's arguments.

Both forms are **permissionless**: no owner, no allowlist, `initialize` callable
once by anyone with a valid signature (the signature *is* the permission), and
deployment via a factory that anyone can call. Upgradeability is a separate
choice made by the deployer picking the proxy; the implementation contracts are
never owned by the package author.

## 3. The dependency-cycle link (`WotsCLinkable`)

The problem, concretely: `A` needs `B`'s address, `B` needs `A`'s address, and
neither address is knowable before both are deployed (CREATE2 helps only if the
init code and the deployer are already fixed, which is exactly what a cycle
breaks). The current answer is a mutable setter with an owner — upgradeable
trust, which the brief rejects.

The WOTS+C answer:

1. Before deploying either side, the deployer generates a **one-time key** for
   the link and publishes its public key `pk_link` (32 bytes: `P ‖ leaf`).
2. Each contract's constructor takes `(context, pk_link, signature)` where
   `context` is a domain separator it computes from **its own** address and the
   role it plays (e.g. `keccak256("mythdao.link.v1", this, "A→B")`). It verifies
   the signature over `context` against `pk_link` and, on success, stores `pk_link`
   as "this slot is configured".
3. The counterpart, when it learns the address, presents the **same signature**
   (or the other half of the pair) to register the link.
4. `link(address)` is then a function that succeeds **only** when the caller is
   the address the signed context commits to, and only until it has been called
   once. Trustless: the signature cannot be used for any other address, because
   the address is inside the signed message; and it cannot be used twice,
   because the slot is marked.

Because a WOTS+C key signs **once**, the signed message commits to a single
`(from, to)` pair. A cycle of N dependencies therefore needs N keys — one per
directed edge. That is a feature: each edge is independently auditable.

The one-time nature is also the reason this must be **construction-time**. A
signature presented later is a permanent liability; presented at construction it
is consumed before the contract has any state worth attacking.

## 4. The stateful signer for floret (`WotsCAccount`)

floret's user-activation gate already refuses spontaneous signatures. The
natural extension is an account whose **signing key is one-time**: every
signature consumes a leaf and the account advances to the next one, so a leaked
signature (or a leaked leaf secret) cannot be replayed and a compromised key
signs **once**.

- **Root key** (off-chain, in floret's keybox): a WOTS+C **XMSS** structure —
  leanXMSS's two layers give 2^32 leaves from one 32-byte seed. floret signs
  `hash(UserOp)` with the current leaf and includes the next leaf's public key
  in the call data.
- **On-chain state**: `{ usedLeaves: bitmap or monotonic index, currentPk }`.
  `validateUserOp` verifies the signature against `currentPk`, requires the
  leaf index to be the next unused one **and** strictly monotonic, then stores
  the published next `currentPk`. That is the rotation: the account's key for
  entry *n+1* is pinned by entry *n*.
- **ERC-1271** for the same path off-chain.
- **Recovery**: the XMSS structure means the account never runs out in practice
  (2^32), and the seed stays in floret's sealed store; a fresh key can be
  installed by the current leaf (a rotation entry), which is the only
  administrative operation and needs no owner.

floret side: a new module (`wotsSignerModule`) that derives the leanXMSS key
from the keybox, tracks the local leaf index, signs the UserOp, and emits the
next leaf's public key. The user-activation gate applies unchanged — the account
is *how* a permitted signature is made, not a bypass.

## 5. Vectors (the 4-way check)

The Rust reference, the JS signer, the Solidity verifier, and a Python port all
produce the **same** values for the same inputs. The existing floret vectors
(`websites/packages/wots-c/tests`) already pin 5 of these against Rust; they move
here and gain Solidity + Python columns.

Fixed vector (leaf index 3, seed `07…07`, message `414a53…4f58`):

| value | expected |
| --- | --- |
| schemeSeed | `3f35a4a8…cff0` |
| publicParam | `9d60352e…390c` |
| randomizer | `6ffdd3d7…2fe3` |
| value[0] | `e5058353…8f0d` |
| value[57] | `a564accc…359f` |
| leaf | `dfb96fb6…761c` |

## 6. Milestones

- **W-1 — spec + vectors.** `spec/SPEC-wots-c.md` normative; move the existing
  vectors into `eth/utils/wots/vectors`, add two more (a second leaf index, and
  a randomizer-grind edge with the maximum trial count reached).
- **W-2 — Solidity library + verifier.** `WotsC.sol`, `IWotsCVerifier`,
  forge tests against the vectors, gas measurement in the spec.
- **W-3 — the link base.** `WotsCLinkable` (plain + proxy), `WotsCRegistry`,
  tests: a real two-contract cycle configured by two signatures; a replay
  refused; a signature for another address refused; a signature for another
  role (context) refused.
- **W-4 — the account.** `WotsCAccount` + factory (plain + proxy), ERC-4337
  `validateUserOp` + ERC-1271, tests: key rotation each entry, replay refused,
  non-monotonic leaf refused, recovery entry.
- **W-5 — floret integration.** `wotsSignerModule` in floret, deriving the key
  from the keybox, signing a UserOp, publishing the next leaf; tests through the
  user-activation gate.
- **W-6 — publish.** `eth-utils` gets the package (gate updated); floret and
  `websites` drop their local copies and import it. Docs in `eth/README.md`.

## 7. Gas targets

| operation | target |
| --- | --- |
| `WotsC.verify` (one signature) | ≤ 400k |
| `WotsCLinkable.initialize` (verify + store) | ≤ 450k |
| `WotsCAccount.validateUserOp` | ≤ 500k |
| deploy plain account | ≤ 700k |

If a target is missed, record the measured value here — do not loosen the target
silently.

## 8. Non-goals

- Not a general signature scheme for value transfer (one-time keys need leaf
  management; that is the account's job).
- Not a replacement for SLH-DSA in sphinc-wallet (different tree, already
  shipped, different trade-off).
- No upgradeability of the implementation contracts; only the proxy form is
  upgradeable, and only for the deployer who chose it.
