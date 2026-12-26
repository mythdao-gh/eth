# PLAN: blobvernance — public-data commitments, futarchy, Lean-in-zkVM verification

**Status:** v1.5 · 2026-12-25 (PR-1/PR-2 complete; PR-3 measured: 1.5 h module path) · workstream: `~/Code/blobvernance/`
**Scope:** three PRs across `eth-utils` and `markets`, plus the `eth` superproject plan

**Goal in one line.** Make external contribution safe: commit public data cheaply
(blobs) behind a pluggable commitment scheme, decide with markets (futarchy), and
verify artifacts trustlessly (the canonical Lean kernel run in a zkVM) — so
autoresearch and governance vetting can pay out on-chain without a trusted
middle.

**How this document stays alive**

- Tasks carry `[ ]` / `[x]` / `[~]` / `[-]` and a status; update the checkbox and
  the "Last updated" header line in the same edit.
- New decisions append rows to the **Change log** (§9) instead of rewriting
  history; superseded decisions are marked, not deleted.
- Each PR carries its own slice: the plan section is re-emitted into the touched
  repo (`utils/blobs/README.md`, `markets/PLAN-futarchy.md`,
  `utils/attest/README.md`) when the phase is accepted.

---

## 0. Worktrees (already created)

| Path | Repo | Branch | PR |
| --- | --- | --- | --- |
| `~/Code/blobvernance/eth` | `eth` (superproject) | `blobvernance/plan` | this plan + README |
| `~/Code/blobvernance/utils-blobs` | `eth-utils` | `blobvernance/blobs` | PR-1 |
| `~/Code/blobvernance/markets-futarchy` | `markets` | `blobvernance/futarchy` | PR-2 |
| `~/Code/blobvernance/utils-lean-zk` | `eth-utils` | `blobvernance/lean-zk` | PR-3 |

- PR-1 and PR-3 are two PRs against **one** repo (`eth-utils`), so they are two
  worktrees of it on separate branches. They touch disjoint code
  (`blobs/**` vs `attest/**` + a new guest crate); both will edit the root
  `README.md` and package lists — land PR-1 first and rebase PR-3, or keep
  PR-3's root edits to one line each.
- Not created (and why): `relaned` (leanVM tooling) only if the PQ path in §4.5
  is chosen; `fakeable` only if a futarchy decision needs a token-level seam
  (none planned — §3.2 reuses the existing supply views); `sc` only when a
  futarchy decision is wired to `GovernanceAuthority`'s governor (§3.6, a
  config change, not a code change).
- No new Lima VM or container is needed: everything here is Foundry + Node, plus
  one native zkVM toolchain (§4.4) whose install is gated on Milestone 0.

---

## 1. Requirements and non-goals

**R-1 — Commit to public data in blobs, behind a pluggable commitment scheme.**
Publication is cheap (EIP-4844), the on-chain record is a commitment, and the
scheme is an interface: the EIP-4844 KZG binding is the first implementation, a
post-quantum hash-based commitment slots in later without touching consumers.

**R-2 — Futarchy in `markets`, on the same core.** A decision is two conditional
markets built from the existing `Event`/`OutcomeToken`/`Resolver`/
`CreditsRegistry`/`EventFactory` stack; the winner is decided by comparing the
markets' implied odds, and the decision executes (a payout, a merge, an
ownership change) only when it passes.

**R-3 — The canonical Lean kernel and compiler in a zkVM.** Not a port: run the
real Lean toolchain's checker inside a zkVM and prove that execution, so a Lean
proof term is verified on-chain by the kernel Lean itself trusts. Pin some data,
generate the rest from code, leave everything else freeform — so an autonomous
agent can submit an artifact and be paid, with the artifact available to the
next agent.

**R-4 — The three compose.** A proposal's payload is committed via PR-1, the
decision is made by PR-2, and the evidence is verified by PR-3.

**Non-goals (explicitly)**

- No re-implementation of the Lean kernel in a circuit or a DSL. The kernel is
  Lean's; the zkVM proves we ran it. (`revold` is a WIP framework and is not a
  dependency; switching to it later is a backend swap, §4.5.)
- No permanent storage protocol: blobs are ~18-day data availability, not an
  archive (§2.4). Archival is a user/consumer choice recorded, not enforced.
- No change to `fakeable`'s real/fake invariants, `markets`' resolution rules, or
  `attest`'s hub model. PR-1 and PR-2 add; PR-3 adds a verifier backend.
- No new governance body: futarchy decisions are contracts that can *be*
  governors/owners; they do not replace `sc`'s authority modules.
- Not a general-purpose DA layer for arbitrary chain data; scope is: data that a
  proof or a market references by commitment.

---

## 2. PR-1 — the commitment core (`eth-utils/blobs/`)

### 2.1 The split that makes it pluggable

Two different things are being conflated by "commit in a blob", and they must be
separated to get pluggability:

| Layer | What it is | Who checks it | PQ-safe? |
| --- | --- | --- | --- |
| **Transport / availability** | the blob itself (128 KiB, published in a type-3 tx) | the EVM's `blobhash(i)` (opcode 0x49) in the publishing tx | hashing yes; the *binding* to data is KZG, so no |
| **Commitment** | what a proof binds to: `commitmentId = H(schemeId ‖ scheme)` | the scheme's `verifyOpening` (on-chain) or in-circuit | depends on the scheme: a SHA-256 Merkle root is PQ-safe |

So the blob is only the **availability anchor**. The commitment is whatever the
scheme says, and a PQ commitment is bound to the blob's bytes **by a proof**,
not by the EVM (the EVM cannot read blob data). That is exactly the seam the
user asked for: "a pluggable library so pq commitments can slot right in, in
proofs".

Consequence for the interface: a scheme declares whether it is
**blob-anchored** (the versioned hash *is* the commitment, KZG today) or
**proof-bound** (the commitment lives inside the blob and a proof binds it to
the versioned hash). Consumers ask `isAvailable(commitmentId)` and the registry
answers from whichever path the scheme takes.

### 2.2 What lands

```
eth-utils/blobs/
  README.md                  # the slice of this plan + the digests table
  foundry.toml               # src/out/libs, solc 0.8.37, no remappings needed
  src/
    IDataCommitment.sol      # the scheme seam (§2.3)
    DataRegistry.sol         # canonical record + availability query (§2.3)
    BlobLib.sol              # blobhash(i) read, versioned-hash math, domain tags
    KzgBlobScheme.sol        # EIP-4844, blob-anchored
    MerkleCommitment.sol     # PQ, proof-bound: sha256 binary Merkle over leaves
    mocks/
  test/                      # forge, incl. a `vm.blobhashes` publish path
  js/  index.mjs, test/      # commit/open + the canonical digests
  rust/ blobs-core/          # no_std, guest-safe: the same digests
```

One canonical digest set, mirrored in Solidity / JS / Rust with a pinned
cross-language vector (the pattern `attest` already uses for `batchDigest`):

| Digest | Domain tag | Definition |
| --- | --- | --- |
| `commitmentId` | `mythdao.commit.v1` | `keccak256(abi.encode(DOMAIN, schemeId, commitment))` |
| `availabilityStatement` | `mythdao.blob.binding.v1` | `keccak256(abi.encode(DOMAIN, schemeId, commitment, blobVersionedHash))` |
| `blobVersionedHash` | — | `0x01 ‖ sha256(kzgCommitment)[1:]` (EIP-4844, `VERSIONED_HASH_VERSION_KZG = 0x01`) |

### 2.3 Interfaces

```solidity
/// The pluggable seam. One deployment per scheme; the registry holds many.
interface IDataCommitment {
    /// keccak256("mythdao.scheme." ++ name ++ ".v" ++ version)
    function schemeId() external pure returns (bytes32);
    /// True when the commitment is the blob's versioned hash (KZG): no extra
    /// proof is needed to bind it to the blob. False for proof-bound schemes.
    function isBlobAnchored() external pure returns (bool);
    /// Is `opening` a valid proof that `leaf` is at `index` under `commitment`?
    /// For KzgBlobScheme: a point-evaluation opening via precompile 0x0a.
    /// For MerkleCommitment: a sha256 sibling path.
    function verifyOpening(bytes32 commitment, uint256 index, bytes32 leaf, bytes calldata opening)
        external view returns (bool ok);
    /// Leaf count, so callers know the shape of the committed data.
    function leafCount(bytes32 commitment) external view returns (uint256);
}

contract DataRegistry {
    struct Record {
        bytes32 schemeId;
        bytes32 commitment;         // scheme-native
        bytes32 blobVersionedHash;  // == blobhash(i) of the publishing tx, or 0
        address publisher;
        uint64  publishedAt;
        uint64  availableUntil;     // block hint: blob DA horizon (see §2.4)
        string  archiveURI;         // optional permanent location, "" if none
        bool    exists;
    }

    /// Publish a commitment. Reads blobhash(blobIndex) from the *current* tx, so
    /// the run of the registry inside a plain tx (no blob) cannot claim DA.
    function publish(bytes32 schemeId, bytes32 commitment, uint256 blobIndex, string calldata archiveURI)
        external returns (bytes32 commitmentId);

    function recordOf(bytes32 commitmentId) external view returns (Record memory);
    function isAvailable(bytes32 commitmentId) external view returns (bool);
}
```

Availability, precisely:

- **blob-anchored** (KZG): `isAvailable` is true iff the record's
  `blobVersionedHash` is non-zero and it equals `commitment` (they are the same
  value) — the data was in a blob of the publishing tx, so it was available to
  the network.
- **proof-bound** (PQ): `isAvailable` is true iff the registry (or the caller)
  can show an attestation of `availabilityStatement(schemeId, commitment,
  blobVersionedHash)` from the `AttestationHub` (PR-3's hub, already landed in
  `attest/`), i.e. a proof that the blob's bytes are what the commitment commits
  to. No proof → not available → the consumer must not trust the commitment.

`AttestationGate`/`isAttested` is the existing read path; the registry holds the
hub address as config (zero hub = blob-anchored schemes only).

### 2.4 Availability is temporary — say so in the record

EIP-4844 guarantees availability for **4096 epochs (~18 days)**, then blobs are
pruned. `availableUntil` records the horizon as a block hint, and `archiveURI`
records a permanent location if the publisher supplied one. Consumers that must
be able to reconstruct data later (PR-3's export, PR-2's proposal text) reject
records past the horizon unless an archive is present. This is a policy the plan
pins, not a footgun to rediscover.

### 2.5 Notes on the EIP-4844 surface (verified this session)

- `blobhash(index)` (0x49, Cancun+): returns the versioned hash of blob `index`
  in the current transaction; out-of-range → zero. `block.blobbasefee` (0x4a) is
  read via `block.blobbasefee` (a bare `blobbasefee` identifier does not compile
  under solc 0.8.37 — verified).
- `VERSIONED_HASH_VERSION_KZG = 0x01`; versioned hash = `0x01 ‖ sha256(commitment)[1:]`.
- Point evaluation precompile `0x0a`, **50 000 gas**, verifies a KZG opening.
- Blob = 4096 field elements × 32 B = **131 072 B**; a tx may carry many.
- Blob capacity post-Pectra: **6 target / 9 max** per block (EIP-7691, up from
  3/6); Fusaka's EIP-7594 (PeerDAS) changes the networking, not the opcode
  surface. Foundry 1.8.3 `cast` distinguishes `--blob` (EIP-7594) from
  `--eip4844`; re-verify the current target/max before writing budget claims.
- Test surface: `vm.blobhashes(bytes32[])` (forge-std) sets the tx's blob hashes;
  `anvil --hardfork cancun` supports them. Both exist in the pinned forge-std
  (v1.17.0-9-gbd8c870) — verified in `attest/lib/forge-std/src/Vm.sol`.

### 2.6 Milestones

- [x] B-0 Supply-chain hardening in `eth-utils/pnpm-workspace.yaml` (config only, do it
      first so every later install is policed): `minimumReleaseAge: 10080` (7 days),
      `trustPolicy: no-downgrade` with a 3-entry `trustPolicyExclude` (below).
      `blockExoticSubdeps` stays `false` — every `@mythdao/*` dep is a git-hosted
      subdirectory package (`eth/README.md` "Dependency model"), and `true` would
      refuse them. Verified: `pnpm install --lockfile-only --ignore-scripts` passes
      supply-chain policy for all 930 lockfile entries on pnpm 11.8.0.
      - **Bumped** (the 4th flag, `undici-types@6.19.8`, lost SLSA provenance when
        published; pinned via scoped override `@types/node@22.7.5>undici-types:
        6.19.2` — attested, and inside the parent's `~6.19.2` range). The lockfile
        is committed so the resolved tree is frozen; the exclusion is deleted.
      - **Not bumpable — vendored instead** (all 3 have NO attested version inside
        their parents' ranges, and the parents are at their own latest: engine
        9.9.1, wallet 11.3.5, waku/enr 0.0.33): `@noble/ed25519@1.7.5`,
        `@noble/secp256k1@1.7.2`,
        `@railgun-community/waku-broadcaster-client-web@10.0.1`. Tracked as the
        railgun vendor/upgrade task (see `utils/LINK-OUTBOX.md`, 2026-12-25):
        vendor `@railgun-community/{engine,wallet,shared-models,waku-broadcaster-client-web}`,
        pin exact versions, patch the 1.x noble API (`utils.sha512`,
        `Point.fromHex`, `CURVE.l/n`) onto the attested 2.x/3.x line, then delete
        the 3 exclusions. `contract-api/package.json` also floats `engine: "*"` and
        `shared-models: "*"` — pin those in the same pass.
- [x] B-1 `IDataCommitment` + `DataRegistry` + `BlobLib`, with the three
      canonical digests and a cross-language vector (Solidity/JS/Rust).
      `utils-blobs` `7e78c72`.
- [x] B-2 `KzgBlobScheme` (blob-anchored) + a forge test that publishes with
      `vm.blobhashes` and one that must fail without a blob.
- [x] B-3 `MerkleCommitment` (PQ, proof-bound): sha256 binary Merkle, on-chain
      single-opening verify, JS/Rust mirrors. (Balanced split — **not** node
      promotion: promotion let a path be confused across depths, fixed before
      landing.)
- [x] B-4 Registry↔hub: `availabilityStatement` digest and an
      `isAvailable` that consults `AttestationHub.isAttested` when the scheme is
      proof-bound; forge test with a mock verifier.
- [x] B-5 `README.md` slice + the package listed in `eth-utils/README.md`.

**Definition of done (PR-1):** `cd blobs && forge test` green; JS and Rust tests
green; the cross-language vector agrees in all three; a test proves a
proof-bound scheme cannot report availability without an attestation.

**Versioning:** new package `@mythdao/blobs` at **0.0.1** (unpublished, per the
global policy — announced in the PR body).

---

## 3. PR-2 — futarchy in `markets` (`markets/`)

### 3.1 The decision, on the existing core

`markets` is already a parimutuel market over outcomes with stake-weighted
resolution, defer, and appeals. Futarchy needs **two conditional markets** and a
comparison; it does not need a new market primitive.

A **decision** is: a proposal, a metric, and two `Event`s over the same
underlying with the same `resolutionBlock` `T`:

- `passEvent`: "if the proposal passes, will metric ≥ threshold at T?"
  (outcomes `GOOD` / `BAD`),
- `failEvent`: "if the proposal fails, will metric ≥ threshold at T?".

**Implied odds** come from the existing supply views, no `Event` change needed:
`p_good(market) = realSupply(GOOD) / (realSupply(GOOD) + realSupply(BAD))`,
where the two supplies are the outcome tokens' real legs
(`Event.outcomeToken(k).realSupply()`). Deposits close at `T`, so the ratio is
**frozen at `T`** — reading it later gives the price the market actually held
before the outcome was known (no post-hoc reading).

**Decision rule:** pass iff `p_good(passEvent) > p_good(failEvent)`.

**Guards (must be explicit or the rule is gameable):**

- `minPool` on each market (a floor on `realSupply(GOOD)+realSupply(BAD)`): a
  thin market must not decide. Below the floor the decision is `Undecided` and
  the caller may retry after re-funding or the decision lapses.
- `p` is compared in exact integer arithmetic (cross-multiply the two ratios),
  never with floats.
- Deposits are real underlying: manipulation costs capital and loses to
  arbitrage; that is the futarchy incentive, not a guarantee. `minPool` is the
  guard against a market too small for arbitrage to be worth it.

### 3.2 What lands

```
markets/src/FutarchyDecision.sol     # the decision: two Events, odds, execution
markets/src/FutarchyFactory.sol      # deploys a decision via EventFactory (beacon-proxied)
markets/src/interfaces/IFutarchy.sol
markets/test/Futarchy.t.sol
markets/site/...                     # milestone F-3: a decision view + odds readout
```

- `FutarchyDecision` is created by `FutarchyFactory`, which calls
  `EventFactory.createEvent` twice for the two `Event`s — reusing the beacon,
  the implementation pinning, and the trustless-verification story the dApp
  already relies on.
- `decide()` is permissionless once `block.number > T` and both markets are
  past close: computes the odds, records `Decided(pass, pPass, pFail)`, and — if
  pass — executes the single configured `(target, data, value)` call exactly
  once. Failed execution reverts the decision (no half-applied payout), and a
  reentrancy guard covers the execution path.
- `execute()` is split from `decide()` so the decision record exists even if the
  target call reverts (observable, retryable), matching `markets`' existing
  pull-over-push style.
- Resolution of the two underlying metric markets stays with `Resolver` — the
  decision never resolves them itself; it only reads their frozen odds. That
  keeps `Resolver`'s slashing/appeal economics untouched.

### 3.3 Where the payout comes from

Two shapes, both reusing the core:

1. **Bounty decided by market** (the vetting case): the decision's `target` is a
   treasury/escrow `pay(author, amount)`; pass ⇒ the contributor is paid. The
   escrow is funded before the decision opens; on `Undecided`/fail the funds
   stay put (or are reclaimable by the funder per the decision's own config).
2. **Ownership decided by market** (the governance case): `FutarchyDecision`
   implements the minimal owner surface (`execute(to, data)`), so an
   `Ownable`/`UpgradeableBeacon` owner — e.g. `markets`' own factory, or an
   `sc` `GovernanceAuthority` governor slot — can be pointed at it. No `sc`
   code change: a governor is an address.

`FutarchyDecision` holds no upgradeable storage of its own beyond a namespaced
slot (house style: ERC-7201 + gap); the implementation stays ≤ 16 KiB or splits
along the existing `ApplyCore`-style seam.

### 3.4 Milestones

- [x] F-1 `FutarchyDecision` + `FutarchyFactory`: two `Event`s per decision, odds
      from the frozen supplies, `minPool`, exact cross-multiplied comparison,
      `Decided`/`Executed` split. `markets-futarchy` `bcb8787`.
- [x] F-2 `Futarchy.t.sol`: pass, fail, `Undecided` (thin market), no-double-execute,
      odds frozen at `T`, and a manipulation case (a large one-sided deposit
      moves the odds and costs the deposit when wrong). 11 new tests.
- [x] F-3 dApp readout: `site/src/futarchy.ts` reads a decision (pinned config +
      verdict), renders the frozen odds as p(good) percentages with decide/execute
      buttons; `e2e/futarchy.test.mjs` drives two decisions on fresh anvil (one
      passes, one fails). `markets-futarchy` `ac1c667`.
- [x] F-4 `markets/PLAN-futarchy.md` slice (a `README.md` section is folded in).

**Definition of done (PR-2):** `forge test` green including the existing 27
tests and 3 invariants; `forge build --sizes` all impls ≤ 16 KiB; the dApp e2e
(if F-3 lands) passes on fresh anvil.

---

## 4. PR-3 — the canonical Lean kernel and compiler in a zkVM

### 4.1 The shape: run the toolchain, prove the run

Not a port. Lean's trusted computing base is its **kernel**; the elaborator
(compiler) is not trusted and does not need to be proven. So the artifact to
prove is: **the canonical Lean checker accepted this exported declaration**.

- The export is the lean4export NDJSON format (v3.2.0; merged into core as of
  Lean v4.35.0, which is exactly the toolchain `revold` pins and this is aligned
  with).
- The checker is the canonical one shipped with the toolchain: `leanchecker
  --from-export` (also reachable as `lake check --from-export`). It is a
  standalone binary that reads the NDJSON and replays every declaration through
  the kernel — so the guest needs the checker, not the whole elaborator.
- The guest's public output is: `(imageId, statementDigest, exportDigest, ok)`.
  The on-chain statement is the pair `(programId = checker image, statementDigest)`,
  attested through the existing `AttestationHub` (`eth-utils/attest`).

### 4.2 Pin some data, generate others from code, everything else freeform

| Class | What | Where it lives | Who checks it |
| --- | --- | --- | --- |
| **Pinned** | `statementDigest` (the theorem statement + environment pin), the Lean version, the checker `imageId`, a baseline artifact digest, the metric spec | on-chain (`LeanTask` storage/calldata), small and immutable | contracts recompute ids from it |
| **Generated from code** | `commitmentId`s, `statementId`s, `availabilityStatement`s, payout amounts, odds | *nowhere* — derived deterministically by contracts and the JS/Rust mirrors | anyone; no storage cost |
| **Freeform** | candidate source, the export, packaging, the agent's strategy, the search | the blob (PR-1) + an optional archive | the kernel proof + attestation, and nothing else |

That is the whole contract surface: a `LeanTask` pins the first row, the chain
derives the second, and the third is unconstrained — which is what lets an
autonomous agent compete on approach rather than on conformance.

### 4.3 The flow

```
agent:  lake build → export (NDJSON)         ← free, off-chain, unsigned
        publish export in a blob             ← PR-1 DataRegistry (availability)
        prove: leanchecker --from-export ok  ← inside the guest (below)
        submit attestation                    ← AttestationHub.attest(...)
contract: isAttested(programId = checker image, statementDigest)
          && DataRegistry.isAvailable(commitmentId of the export)
          → pay the agent from the task escrow
```

`LeanProofRegistry` (or a thin consumer of `AttestationHub`): `taskId →
(statementDigest, deadline, escrow, paid)`. Payment is either a direct escrow
release (simple optimisation tasks) or a `FutarchyDecision` payout (PR-2) for
tasks where the *value* of the result is contested.

### 4.4 Milestone 0 — the feasibility gate (blocking, fail-closed)

**Constraint found this session: Ziren cannot host this.** Ziren is MIPS32r2
(32-bit registers, 32-bit addresses), and Lean 4 is 64-bit-only (Tier 1 is
x86-64/aarch64; there is no 32-bit Lean runtime). So "start with Ziren's
hash-based prover" gives the *outer* proof, not the host for the Lean guest.

The plan therefore:

- [x] L-0.1 **Resolved by in-VM emulation**: the guest host is Ziren itself — a
      32-bit guest that *emulates* a 64-bit machine (see L-0.2a), so no rv64
      zkVM toolchain is needed. Original candidate text kept for the record: **SP1** (rv64, Rust
      std guests; its RV-64 chips are themselves Lean-verified — `sp1-lean`),
      **ZisK** (rv64ima, follows the EF zkVM standards), **leanVM** (rv64im,
      hash-based/PQ, but `no_std`, memory-mapped, continuations still planned).
      Deliverable: a decision row in the change log with the reason.
- [x] L-0.1a RV64IM emulator + Ziren guest (`attest/rust/rv64-emu`,
      `attest-rv64-guest`, `attest-rv64-host`): the 32-bit guest runs an rv64 ELF
      by emulation and commits `(ok, exit_code)`. Measured: a real rustc-built
      rv64 ELF (1400 B, exits 42) runs in the Ziren guest in **66,101
      instructions**; a non-ELF is rejected. `utils-lean-zk` `c8b682b`; 5 unit
      tests + the real-ELF test. This removes the rv64-toolchain blocker.
- [x] L-0.2 **Measured** (Linux aarch64, canonical toolchain 4.35.0, valgrind
      lackey; `theorem two_plus_two : 2 + 2 = 4 := rfl`):
      - `leanchecker Test` (module / `.olean` replay): **565,191,298** rv64 instrs
      - `leanchecker --from-export Test.ndjson` (345 MB): **28,663,460,674**
      - emulator overhead: **119.3×** (30,000,005 rv64 loop instrs → 3,580,066,626
        Ziren instrs, measured in the Ziren guest)
      - Ziren proving rate on this machine: **~12.56M instr/s** (3.58B → 4m45s,
        incl. proof + native verify)
      - ⇒ module path ≈ **67.4B** Ziren instrs ≈ **1.5 h**; export path ≈
        **3.42T** ≈ **76 h**. The module path is the one to build on.
      - The cost is almost all the fixed Lean prelude replay: `def x : Nat := 1`
        is 564,832,315 (the theorem adds ~0.36M); three `True := trivial`
        theorems are 564,912,523 (~1% over one). So a prelude-pinned / persistent
        design is where the 50× sits.
      - **Gate passed**: it runs, and the number is bounded. `rv64-emu`'s
        README records the table.
- [ ] L-0.3 Outer framing: the inner proof is the guest's, the outer proof is
      the existing batching (`attest`'s aggregator) where the backends match;
      Ziren stays the *aggregation* backend for Ziren-shaped inner proofs.
      A new `IAttestationVerifier` adapter for the chosen rv64 backend is the
      only new `attest` code. The leanVM stage-3 adapter already exists and is
      the PQ long-term target.

### 4.5 Backends, and why `revold` is not a dependency

`revold` is a WIP framework proven in Lean with per-shape FMIR→Clean lowering;
it is not used here and nothing in this plan waits on it. The `attest` hub's
verifier is a config slot, so swapping the backend (SP1 → ZisK → leanVM →
revold) is a `setVerifier` call and a new statement `programId`, not a consumer
change. That is the same "pluggable seam" as PR-1, one layer up.

### 4.6 Milestones

- [ ] L-1 the rv64 guest crate (`eth-utils/attest/rust/attest-lean-guest`):
      reads an export, runs the checker, commits `(statementDigest,
      exportDigest, ok)`.
- [x] L-2 the host (build/run/prove) and a recorded measurement on the reference
      export. `attest/rust/lean-host/check-lean.sh` runs the **real** pipeline on
      the host: `lean -o` → `leanexport` (6,452,988 NDJSON lines for
      `theorem two_plus_two : 2 + 2 = 4 := rfl`) → `leanchecker` kernel replay →
      `ACCEPTED`. Export sha256 `c49637b4…256f1`. The zkVM proof of this run is
      L-1/L-4, gated on an rv64 toolchain (§4.4).
- [x] L-3 `LeanProofRegistry` + `LeanTask` (pinned row of §4.2; escrow release
      on a verified attestation) with forge tests against a mock verifier.
      `utils-lean-zk` `ddb019c`; 14 tests. (Fixed before landing: `refund` sent
      to `msg.sender`, so anyone could steal the funder's escrow — now pays the
      recorded funder.)
- [ ] L-4 `attest`'s backend adapter for the chosen rv64 zkVM + a forge test
      that a real proof verifies through the hub end-to-end.
- [ ] L-5 the "compiler" half: for *small* tasks, run the elaborator (not only
      the kernel) in the guest and prove `lake build` succeeded — gated on L-0.2
      numbers; otherwise declared out of scope for v1.
- [ ] L-6 `attest/README.md` slice + the boundary doc (what is proven: the
      kernel accepted the export; what is not: elaboration, the C++ runtime's
      correctness beyond the kernel, the zkVM's own soundness).

**Definition of done (PR-3):** a real export checked in a real guest, its proof
verified on-chain through `AttestationHub`, and a `LeanTask` paid on that
verification — with the boundary doc stating exactly what is and is not proven.

---

## 5. How the three compose

```
   proposal + evidence (freeform, large)
        │  PR-1: blob + commitment + availability record
        ▼
   DataRegistry  ── commitmentId, availabilityStatement
        │
        ├── PR-2: FutarchyDecision (two conditional Events, odds compare)
        │        └─ pass ⇒ execute(pay / merge / setOwner)
        │
        └── PR-3: AttestationHub ← proof (canonical Lean kernel in a zkVM)
                 └─ LeanTask: statement pinned, artifact in a blob, payout
```

- An external contribution = a blob-committed artifact + a proof that the pinned
  statement holds; the futarchy decision decides whether to accept and pay.
- "Simple optimization tasks entirely on-chain" = the pinned row + a verified
  attestation + escrow release; nothing else is stored.
- "Data availability for agents building off" = the blob + optional archive
  recorded by PR-1; the next agent knows the artifact's commitment and where it
  should still be retrievable.

---

## 6. Sequencing

1. **PR-1 first** (no deps, and PR-3 consumes it): B-1…B-5.
2. **PR-2 in parallel** (consumes PR-1 only for the proposal payload; the core
   futarchy decision does not need it): F-1, F-2, then B-4 lands the link.
3. **PR-3**: L-0.1/0.2 immediately (a decision, not code), then L-1…L-6.
4. Each PR lands its own plan slice in its own repo; this file stays the index.

**Cross-PR risks**

| Risk | Mitigation |
| --- | --- |
| PR-1 and PR-3 both edit `eth-utils/README.md` + package lists | land PR-1 first; PR-3 rebases (one-line conflicts) |
| `eth-utils` pins are by commit SHA (`1c3f5a4…` across consumers) | PR-1 adds a *new* path, so existing pins keep working; bump in a follow-up |
| Ziren 32-bit blocks the Lean guest | §4.4 Milestone 0; fail-closed; named fallbacks |
| Blob DA expires (~18 days) | §2.4 `availableUntil` + `archiveURI` in every record |
| Futarchy thin-market manipulation | §3.1 `minPool` + exact integer odds + manipulation test |

---

## 7. Open questions

- **OQ-1** Guest host for the Lean checker: SP1 vs ZisK vs leanVM — decided by
  L-0.1/L-0.2, with the numbers recorded in the change log.
- **OQ-2** PQ commitment scheme for PR-1's second implementation: sha256 binary
  Merkle (planned, cheap on-chain) vs a WHIR/FRI-style commitment (matches
  `attest`'s hash-based proofs, heavier on-chain). v1 = Merkle; the WHIR-style
  scheme is a second `IDataCommitment`, no registry change.
- **OQ-3** Futarchy threshold/metric: whose oracle resolves "metric ≥ threshold"?
  v1 = `markets`' existing `Resolver` (stake-weighted, slashing, appeals);
  an external oracle is a separate scheme behind the same `Event`, not a change
  to the decision.
- **OQ-4** `LeanTask` escrow custody: a plain escrow contract (v1) vs the
  futarchy treasury (PR-2). v1 = plain; the futarchy variant is a config.
- **OQ-5** Does the `markets` dApp need a futarchy page in v1, or is a view
  function enough? (F-3 is optional.)

---

## 8. References (verified this session)

- EIP-4844 (blob transactions): parameters, `blobhash`, versioned hash
  `0x01 ‖ sha256(commitment)[1:]`, point-evaluation precompile `0x0a` at 50 000
  gas, blob = 131 072 B, ~4096 epochs of availability.
- EIP-7691 (Pectra) 6 target / 9 max blobs per block; EIP-7594 (PeerDAS,
  Fusaka) — networking change, same opcode surface.
- Lean export format v3.2.0 (NDJSON), `leanprover/lean4export` (merged into core
  as of v4.35.0); `leanchecker --from-export` / `lake check --from-export`.
- `digama0/lean4lean` (Lean kernel in Lean; derived from the C++ kernel — not an
  independent implementation); `keithadler/tenet-jvm` (independent Java kernel);
  `ammkrn/nanoda_lib` (Rust checker).
- Ziren: MIPS32r2, 32-bit registers (`docs/src/mips-vm/linux-abi.md`), Linux ABI
  chip `SysLinux`, guest = MIPS32r2 LE ELF.
- SP1 (`sp1-lean`: RV-64 chips formally verified in Lean), ZisK (RV64IMA, EF
  zkVM standards), leanVM (`riscv-exploration`: rv64im, BLAKE2s; continuations
  planned).
- In-tree: `eth-utils/attest` (AttestationHub, IAttestationVerifier,
  AttestationGate, Ziren + leanVM stage-3 adapters, canonical `batchDigest`);
  `markets` PLAN.md §2 (Event/OutcomeToken/Resolver/CreditsRegistry semantics);
  `forge-std` `vm.blobhashes`.

---

## 9. Change log

| Date | Change |
| --- | --- |
| 2026-12-25 | v1: three PRs, four worktrees; PR-1 commitment core with the transport/commitment split; PR-2 futarchy on the existing markets core; PR-3 canonical Lean kernel in an rv64 zkVM (Ziren 32-bit constraint recorded as Milestone 0). |
| 2026-12-25 | v1.5: L-0.2 measured — real `leanchecker` = 565,191,298 rv64 instrs (module) / 28,663,460,674 (--from-export); 119.3× emulator overhead; Ziren ~12.56M instr/s → ~1.5 h module path, ~76 h export path. Preclude-pinned is where the 50× is. Also: `@mythdao/blobs` availability now expires at the DA horizon (prawna invariant pinned). |
| 2026-12-25 | v1.4: F-3 futarchy readout landed (tests included); PR-3's guest unblocked by in-VM emulation — `rv64-emu` runs a real rv64 ELF inside the Ziren guest (66,101 instructions, exit 42), so no rv64 zkVM toolchain is needed. |
| 2026-12-25 | v1.3: PR-1 (`utils-blobs` 7e78c72), PR-2 (`markets-futarchy` bcb8787), PR-3 registry+host (`utils-lean-zk` ddb019c) implemented; the Lean export→check pipeline is measured on the host (6,452,988 lines, ACCEPTED); the rv64 guest proof is gated on the Milestone 0 toolchain. |
| 2026-12-25 | v1.2: undici-types bumped to 6.19.2 (attested); the 3 railgun pins are not bumpable within their parents' ranges — vendored-upgrade task queued in `utils/LINK-OUTBOX.md` and relayed over pi-link. |
| 2026-12-25 | v1.1: B-0 added — `minimumReleaseAge: 10080` + `trustPolicy: no-downgrade` in `eth-utils/pnpm-workspace.yaml` and the `eth` superproject, with 4 excluded pins; `blockExoticSubdeps` stays `false` (git-hosted `@mythdao/*` subdeps). |
