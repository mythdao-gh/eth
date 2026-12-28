# PLAN: common escrow, PPOI list wrapper, and wrapped escrows

Status: **DRAFT v3 for review** · 2026-12-28 · scope: new package `eth/escrow`
(`mythdao-gh/escrow`) + a full `mythos` migration + every adapter migrated

v3 (this revision) makes two structural changes from v2:

1. **The gate system is removed.** There is no `MultiGate`/`IFundsGate`/`GatedFunds`
   registry. Gating is **composed wrappers**: a wrapper is an escrow that *is*
   the gate — PPOI escrows verify and, on pass, either open the escrow in
   another contract (passing an escrow id forward) or just send/approve the
   funds. Sender admission is an **optional sender allowlist** on the escrow
   (who may fund it), and the wrappers are what gets allowlisted when a wrapper
   is the only legal entry.
2. **Everything migrates.** All escrow adapters move to the protocol, not just
   mythos: `attest`'s `LeanProofRegistry`, `markets`' `Resolver` stake escrow,
   and the mythos gas escrow. Each keeps its own storage keying only where its
   identity is load-bearing; otherwise it opens a vault escrow.

The carried-over decisions from v2 still hold: a PPOI pass is a **list
non-inclusion proof over public data** (no hidden mode, no attestation route); a
**stale list root fails closed**; mythos migrates **entirely**; the PPOI wrapper
is **shared** and **encapsulates the check logic**.

---

## 0. What exists today (measured 2026-12-28)

### 0.1 Escrow surfaces already in the link (all migrate — §5)

| where | what | keying | operations |
| --- | --- | --- | --- |
| `mythos/src/MythosCore.sol` §7.1 | **gas escrow** (wrapped-ETH `MythGas`) | `msg.sender` = the peripheral | `escrowBudget(amount, payer)` pulls `transferFrom(payer→core)`; `chargeGas(amount)` = partial draw (`spentOf += amount`); `settleGas()` pays `spent → gasRecipient` and `escrow − spent → payer`; views `escrowOf/spentOf/payerOf/gasRecipient/gasToken` |
| `eth/attest/src/LeanProofRegistry.sol` | task escrow (native ETH) | `taskId` | `openTask{value}` (payer = `msg.sender`), `claim` pays `author` when the hub attests + export available, `refund` after `deadline` |
| `eth/markets/src/Resolver.sol` | stake escrow | `(roundId, voter)` | `vote` pulls `transferFrom`, `claim` pays out (escrow + reward) |
| `eth/governance` | escrow-adjacent: `AuthVote` signatures + `AuthToken` EIP-3009 (`transferWithAuthorization` / `approveWithAuthorization`) | — | signed, relayed, replay-windowed |

Four escrow shapes, no shared seam: two hold native ETH, two are ERC-20; one is
a *meter* (draw-as-you-go), three are *holds* (all-or-nothing at settlement). A
common interface has to cover both, and v3 makes **all four** consumers.

### 0.2 The compliance/list layer (what "PPOI" means here)

Research (docs.railgun.org, "Private Proofs of Innocence", fetched 2026-12-28):

- PPOI is **optional and separate** from RAILGUN's core contracts; it does not
  change how funds move. A **List Provider** publishes a dataset of bad-actor
  (transactions, addresses) — the live providers cited are Elliptic, ScamSniffer,
  PureFi, SlowMist, Chainalysis Sanctions Oracle — and a wallet generates a
  **proof of non-inclusion** against that dataset. Anyone may publish a list.
- **Lists are keyed** (`listKey`); a user/wallet picks which lists apply (e.g.
  EU vs US). PPOI nodes serve the proof data (`ppoi_*` JSON-RPC).
- The **only** user-facing effect is a delay (an "Unshield-Only Standby Period")
  before a fresh shield can be spent forward; funds can always be returned.

**Decision (v2, kept).** A list check is a **non-inclusion proof** against a
committed list root and nothing else. The proof is submitted over public data
(the subject and the list are public), so there is no hidden mode and no
attestation route: one commitment (a sha256 balanced Merkle tree of the list),
one proof shape (`verifyOpening` non-inclusion), one failure rule.

We already have the tree: `blobs/src/MerkleCommitment.sol` is a **proof-bound,
post-quantum sha256 balanced Merkle tree** — leaf `sha256(0x00‖leaf)`, node
`sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion,
`verifyOpening(root, index, leaf, opening)`. The PPOI list commitment is that
same construction (`Sha256ListCommitment` in `escrow`, pinned against blobs' test
vectors so a root computed on either side verifies on the other).

**Decision (v2, kept). Stale roots fail closed.** Every list state carries an
`epoch` and `updatedAt`; the list config sets `maxAge`. If `block.timestamp −
updatedAt > maxAge` the check returns `false`. There is no "fail open with a
warning" branch. Funds are not stuck: the escrow's `refund` is not list-gated.

### 0.3 The wrapper precedent (`AttestationGate`, `eth/governance`)

- `AttestationGate` is the *opt-in base* pattern: a contract inherits it and calls
  `_requireAttested`, with the hub address as configuration and `hub == 0` as
  pass-through. v3 keeps this "opt-in base" idea but moves the *logic* into the
  wrapper: the wrapped contract is not given a gate hook; the **escrow wrapper**
  is the thing that checks.
- `eth/governance`'s `MultiBeacon`/`GovernedProxy` give the storage-rewrite and
  per-id governance pattern the escrow cores reuse (one `MultiBeacon`, a
  `GovernedProxy` per core, `IGovernanceAuthority` for config).
- The rules carried over: *one contract on one beacon*, *a core is a storage
  rewrite not a wrapper*, *an authorization-critical core never gets an EOA
  authority*.

### 0.4 Railgun removal context

`PLAN-deploy.md` §2.7/R-4 removed RAILGUN from the deployment tooling (not
post-quantum; `grep -i railgun` gate). `private-rail`, `railgun-vendor/*`, and
`contract-api/src/railgun/*` are the remaining surfaces. PPOI — as a *list*
concept, not RAILGUN's circuit — is what the replacement keeps: a portable
proof-of-innocence check over a list anyone can publish.

---

## 1. Requirements

- **R-1 — one escrow interface.** A single Solidity seam covers *fund → hold →
  (draw) → settle-or-refund* for native ETH and ERC-20, for both the *meter*
  case (mythos: partial draws) and the *hold* case (attest/markets:
  all-or-nothing). **Every escrow adapter migrates to it** (v3): mythos gas
  escrow, `LeanProofRegistry`, `Resolver` stake escrow.
- **R-2 — a PPOI list wrapper.** It offers funded actions — `send`, `approve`,
  `escrow` — and executes one only if the payer passes a **list non-inclusion
  proof**; otherwise the funds are returned. On pass it either **sends/approves**
  the funds or **opens an escrow id in another contract and passes it forward**.
  One deployment is **shared across contracts**.
- **R-3 — gating by wrapped escrows, not a registry.** There is no gate registry
  and no in-protocol hook. Gating is composition: a wrapper *is* an escrow whose
  condition is a check; a wrapped escrow can require a specific wrapper, or an
  optional **sender allowlist** (who may fund the escrow), and the wrappers are
  what get allowlisted when a wrapper is the only legal entry.
- **R-4 — fail closed, and no EOA authority over anything authorization-critical.**
  A stale list root is `false`; a missing list is `false`; a reverting condition
  is `false`; an allowlist that is unset admits nobody. Config authorities follow
  the governance rule (never a bootstrap EOA).
- **R-5 — coordinated over the pi-link.** The interface and the conformance suite
  are published first; mythos (t-7e8e) migrates and reports its conformance
  commit; adopters migrate one at a time.

---

## 2. The common escrow interface (R-1)

### 2.1 The seam

New package `eth/escrow` (`mythdao-gh/escrow`), `src/escrow/`:

```solidity
/// One escrow's immutable terms.
struct EscrowTerms {
    address token;       // address(0) = native ETH
    address payee;       // paid on settle (the meter's gas recipient, or the hold's author)
    address condition;   // IEscrowCondition; address(0) = unconditional release
    uint64  deadline;    // after this, refund is allowed (0 = no deadline)
    bool    partial;     // may the spender draw down in parts (the meter case)
    address spender;     // who may `draw` (address(0) = nobody; the meter's engine)
}

/// Opaque to the escrow — the wrapper/condition interprets it.
interface IEscrowCondition {
    /// May `escrowId` settle to its payee right now (with `proof`)?
    function isSatisfied(bytes32 escrowId, bytes calldata proof) external view returns (bool);
}

struct EscrowState {
    EscrowTerms terms;
    address payer;
    uint256 amount;      // funded
    uint256 drawn;       // released via `draw` so far
    uint64  openedAt;
    uint8   status;      // 0 none, 1 open, 2 settled, 3 refunded
}

interface IEscrow {
    /// Open (or top up) an escrow. Pulls from `payer` (ERC-20: `transferFrom`;
    /// native: msg.value) or uses msg.value when token == address(0).
    function open(bytes32 id, EscrowTerms calldata terms, address payer, uint256 amount)
        external payable returns (bytes32);

    /// Partial release (the meter case). Only `terms.spender`. Moves `amount`
    /// to `terms.payee` and increases `drawn`.
    function draw(bytes32 id, uint256 amount) external;

    /// Resolve: pays `drawn` to the payee and — when the condition holds —
    /// the remainder to the payee too; otherwise refunds the remainder to the
    /// payer. One-shot; marks the escrow settled.
    function settle(bytes32 id, bytes calldata proof) external;

    /// Refund the full remaining balance to the payer (after `deadline`, or
    /// when nothing was drawn). One-shot; marks the escrow refunded.
    function refund(bytes32 id) external;

    function escrowState(bytes32 id) external view returns (EscrowState memory);
}
```

Design points, each tied to something that already exists:

- **id is `bytes32`, chosen by the opener** — the same convention as `MultiBeacon`
  ids (`keccak256(utf8("<repo>.<Contract>"))`) and the `attest` statement ids.
  Makes a mythos peripheral's escrow id `bytes32(uint256(uint160(peripheral)))`.
- **`spender` + `partial` are a separate role from `payee`** — that is what lets
  the *meter* case (mythos: engine draws per block, settlement sends drawn →
  `gasRecipient` and the remainder → payer) share the interface with a *hold*
  (all-or-nothing at a deadline).
- **`condition` is an address, not a bool** — the pluggable seam: `address(0)` =
  unconditional; `PpoiListCondition` = list non-inclusion; any other wrapper's
  condition is the same shape.
- **`settle` takes a proof and does both branches** — matches `settleGas()`'s
  one-shot "spent → recipient, remainder → payer" and the `claim`/`refund` pair.
- **Native ETH and ERC-20 are one shape** (`token == address(0)`).
- **Fail-closed**: unknown id → revert `UnknownEscrow`; wrong status →
  `AlreadySettled`; a condition that reverts is `false` (non-satisfaction), not a
  bubbled failure — a wrapper bug must not block a refund.

### 2.2 The reference `EscrowVault` (a core, not a new owner)

`EscrowVault` is the shared backend: an `Initializable7201` core behind a
`GovernedProxy` over a `MultiBeacon` id `escrow.EscrowVault`, exactly like the
G-6/G-7 cores. Its storage lives under the ERC-7201 namespace
`mythdao.escrow.v1`:

```text
keccak256(abi.encode(uint256(keccak256("mythdao.escrow.v1")) - 1)) & ~0xff
= 0x284965b43acdf69bc1ca477144fc3b92de4ff9d55e82b60ccf284e7d69b69e00
```

There is **no owner**; config (a fee recipient if any, which condition contracts
are trusted) is behind the `IGovernanceAuthority` seam, so a
`GovernanceExecutor`/`Committee` — never a bootstrap EOA — can change it (R-4).
A contract that wants an escrow does not become a vault: it calls the one vault,
so escrow state and balances are shared and there is a single place that answers
"who holds these funds?".

### 2.3 Escrow composition (replaces the gate registry)

v3's replacement for `MultiGate` is **composition on the escrow itself**:

- **A wrapper is an escrow that is the gate.** `PpoiFundsWrapper` (and any other
  wrapper) holds no funds and is not a registry: it checks, then either
  `send`/`approve`s the funds or calls `IEscrow.open` on the vault **with the
  condition attached** — or opens the escrow **in the wrapped contract** and
  passes its escrow id forward (`openAndForward`).
- **`openAndForward(target, id, terms, amount, proof)`** — the pass branch can
  open an escrow *in another contract's* escrow space and hand the `id` to that
  contract (returning it, and emitting it), so a PPOI pass can "escrow on behalf
  of" a downstream system without that system knowing PPOI exists.
- **Optional sender allowlist** (the sender-admission mechanism): an escrow can
  carry an allowlist of **who may fund it** — either `address[]` (small) or a
  committed root (`verifyOpening` membership), plus the `enforce` flag. When
  `enforce` is on and the allowlist is unset, **nobody** may fund (fail closed);
  when a wrapper is the only legal entry, **the wrapper address is the
  allowlisted sender**. The wrapped contract never learns a list; it only sees
  "sender must be allowlisted".
- **Composition, not registration.** A downstream contract that wants "only a
  PPOI-passing sender may fund my escrow" allowlists the wrapper's address; a
  contract that wants a different policy allowlists a different wrapper. No
  central registry, no owner, no gate ids — the policy is the set of contracts
  whose addresses are on the allowlist (or whose conditions are attached).

---

## 3. The PPOI list verifier and the wrapper (R-2)

### 3.1 Lists are data, not a circuit

A PPOI observation for us is a **list**, keyed by a `listKey`:

- **`PpoiListRegistry`** (namespace `mythdao.ppoi.v1`, slot
  `keccak256(abi.encode(uint256(keccak256("mythdao.ppoi.v1")) - 1)) & ~0xff`
  = `0x28b16008deca2c6158160f1cddb2a154e16ac832146c454abbd272a49b4ad900`):
  `listKey → ListState { bytes32 root; uint64 epoch; address provider; uint64
  updatedAt; bool exists; }`.
- **Who may update a list**: a **provider signature** (EIP-712 over `(listKey,
  root, epoch, chainId)` by a declared provider address, `SignatureChecker`-
  uniform so a provider can be an EOA or a smart account). The registry's own
  config is behind the `IGovernanceAuthority` seam (R-4).
- **The commitment** is a `sha256` balanced Merkle tree — the *same* construction
  as `blobs/src/MerkleCommitment.sol` (leaf `sha256(0x00‖leaf)`, node
  `sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion). We implement it in
  `escrow` (`Sha256ListCommitment`) rather than depending on `blobs` (blobs is a
  link repo, not an org repo), and pin **cross-repo test vectors**.
- **Non-inclusion is the only check**: `verifyOpening(root, index, leaf,
  opening)` proves the subject's leaf is **not** in the root (a membership proof
  is the negative, so one primitive answers both).

### 3.2 The verifier (`PpoiListCondition`, an `IEscrowCondition`)

`PpoiListCondition.isSatisfied(escrowId, proof)` decodes the proof:
`abi.encode(address subject, bytes32 listKey, uint256 index, bytes32 leaf, bytes
opening)`; it reads the registry for `listKey`, and:

1. **fails closed** if the list is absent or the root is **stale**
   (`block.timestamp − updatedAt > maxAge`) → `false`;
2. verifies `leaf == sha256(0x00‖subject)` is **not** in `root` → pass;
3. a proof that names a different `subject` (or a leaf that is not the subject's
   hash) → `false`.

`maxAge` is per-list config (default a conservative value set at deploy); a stale
root blocks (v2 decision). `refund` is not list-gated, so funds are never stuck.

### 3.3 The PPOI wrapper — shared, encapsulates the check, delegates escrow

`PpoiFundsWrapper` is the single entry point for a **list-gated** funded action,
and one deployment is **shared across contracts**:

```text
caller ──► PpoiFundsWrapper.<action>(...)
              │  1. the check logic lives HERE (list keys, roots, staleness)
              │  2. PPOI non-inclusion check (§3.2) — fail closed
              ├─ pass ─► send / approve the funds
              │           or IEscrow.open(vault) with a PpoiListCondition attached
              │           or openAndForward(target, id, …) — escrow id passed forward
              └─ fail ─► return (funds never move)
```

| action | on pass | on fail |
| --- | --- | --- |
| `send(token, to, amount, proof)` | transfer `from → to` (ERC-20 `transferFrom`, or ETH `call`) | return: nothing moved |
| `approve(token, spender, amount, proof)` | `approve(spender, amount)` (or the `AuthToken.approveWithAuthorization` path) | return: no approval written |
| `escrow(terms, amount, proof)` | `IEscrow.open(vault, id, terms with PpoiListCondition, payer, amount)` | return: no escrow opened |
| `escrowOnBehalf(target, id, terms, amount, proof)` | open the escrow in `target`'s escrow space with the condition attached and **return the escrow id** | return: no escrow opened |

Properties:

- **It encapsulates the check logic.** Which lists apply, their `maxAge`, and the
  proof decoding are the wrapper's; a wrapped contract that has never heard of
  PPOI gets a PPOI policy by allowlisting the wrapper (or by receiving an escrow
  the wrapper opened).
- **It delegates the escrow.** The `escrow` branch holds no funds itself: it
  calls `IEscrow.open` on `EscrowVault` with the PPOI condition as the escrow's
  `condition`, so the check and the settlement are the same protocol object.
- **It is shared.** One deployment serves any number of contracts; it is
  stateless per call and its configuration is `(vault, listKeys[], maxAge)` — so
  every contract that routes through it shares one PPOI policy, and repointing a
  list is one transaction for all of them. A contract with a different policy
  uses a second wrapper.
- **Signature-pulled funds**: when the token is an `AuthToken` (e.g.
  `fakeable`/`ResolverStake`), the wrapper accepts the EIP-3009
  `transferWithAuthorization`/`approveWithAuthorization` form so a relayer can
  submit a list-gated transfer from a signer who never pre-approves.
- **The wrapper holds no funds** and has no owner.

---

## 4. Sender allowlists (the admission mechanism)

The only sender-admission mechanism is an **optional allowlist on the escrow**
(not a registry, not a hook):

```solidity
struct SenderPolicy {
    bool   enforce;      // false = anybody may fund; true = only listed senders
    bytes32 root;        // committed root of the allowed senders (0 = none)
}
```

- **Who may fund an escrow** is checked in `IEscrow.open`: when the escrow's
  `SenderPolicy.enforce` is true, the caller (`payer`'s relayer / the funding
  sender) must be in the allowlist (a plain `address[]` for small sets or a
  `verifyOpening` membership for a committed root). With `enforce` on and an
  unset allowlist, **nobody** may fund (fail closed, R-4).
- **Wrappers are what get allowlisted.** When a wrapper is the only legal entry,
  the wrapped contract puts **the wrapper's address** on the allowlist; the
  wrapped contract then only sees "sender must be allowlisted" and never learns
  a list. That is how "some permissioned escrow-based systems can be guarded by
  PPOI lists (without requiring them in-protocol)" is expressed in v3.
- **No separate gate objects**: a stake or role policy is just another
  `IEscrowCondition` or another allowlist; an un-gated escrow is `enforce = false`.

---

## 5. Migration: everything, with no adapter left behind (v3)

Every escrow adapter moves to `IEscrow`. The v2 "opt-in only, keep their own
escrow" is replaced: there is one escrow protocol and all four consumers are on
it. Each keeps its own *identity keying* (a task id, a round id, a peripheral
address) because that keying is load-bearing for its callers; the *state and
transitions* are the vault's.

| consumer | escrow id | how it migrates |
| --- | --- | --- |
| `mythos` (`MythosCore` gas escrow) | `bytes32(uint256(uint160(peripheral)))` | **full migration (§2.3 of v2, kept)**: escrow state leaves `MythosCore`'s ERC-7201 `Layout` for `EscrowVault`; `escrowBudget`/`chargeGas`/`settleGas`/views become forwarders to `IEscrow.open`/`draw`/`settle`/`escrowState`; `MythosLibrary` and peripherals unchanged; `escrowStateOf` added |
| `attest` (`LeanProofRegistry`) | the `taskId` | `openTask` → `IEscrow.open(vault, taskId, {token: 0, payee: author, condition: the existing attestation condition, deadline, partial: false, spender: 0}, msg.sender, msg.value)`; `claim` → `IEscrow.settle(taskId, proof)` (the condition checks the hub attestation + export availability); `refund` → `IEscrow.refund(taskId)`; `taskOf` reads `escrowState` |
| `markets` (`Resolver` stake escrow) | `keccak256(abi.encode(roundId, voter))` | `vote` → `IEscrow.open(vault, id, {token: stakeToken, payee: voter, condition: 0, deadline: roundEnd, partial: false, spender: 0}, voter, stake)`; `claimTo` → `IEscrow.settle(id, "")`; the round's `escrowOf` reads the vault |
| `escrow` itself (`EscrowVault`) | — | the reference backend for all three |

**What does not change**: the callers' ABI names (`escrowBudget`, `chargeGas`,
`settleGas`, `openTask`/`claim`/`refund`, `vote`/`claimTo`) stay as forwarders,
so the engine, peripherals, dApp and tests keep calling what they call today; only
the storage location and the transition rules move to one implementation. A
`GovernedProxy` core storage rewrite is the sanctioned move for each (the
governance plan's rule), and each repo's `out/`/`cache/` stays untracked.

**Conformance.** The shared suite (`eth/escrow/test/Conformance.t.sol`, an
abstract contract) runs against `EscrowVault` and against every migrated
consumer over the same scenarios: open/refund, open/settle-with-condition,
partial draws (`drawn ≤ amount`, `settle` pays only the remainder), deadline
ordering, unknown/duplicate ids, native vs ERC-20 parity, a reverting condition
→ refund not block, the meter's `charge`-then-`settle` sequence, and an
allowlisted sender only.

---

## 6. Per-repo dispositions

| repo | change | note |
| --- | --- | --- |
| `eth/escrow` (new, `mythdao-gh/escrow`) | the package: `IEscrow`/`EscrowVault`/`IEscrowCondition`/`EscrowTerms`/`SenderPolicy`, `PpoiListRegistry`/`PpoiListCondition`/`Sha256ListCommitment`, `PpoiFundsWrapper` (`send`/`approve`/`escrow`/`escrowOnBehalf`), conformance suite, `spec/SPEC-escrow-gating.md`, `lib/governance` submodule pin | `governance` reused, not copied; `out/`/`cache/` untracked from day one |
| `mythos` (t-7e8e) | **full migration** — escrow state leaves `MythosCore` for the vault; gas surface becomes forwarders; `escrowStateOf`; conformance green | one storage rewrite (sanctioned: it is a `GovernedProxy` core); `MythosLibrary` and peripherals unchanged |
| `eth/attest` | `LeanProofRegistry` **migrates** to the vault (taskId-keyed escrow, the existing attestation check becomes the escrow condition) | its `claim`/`refund` become `settle`/`refund` forwarders |
| `eth/markets` | `Resolver` stake escrow **migrates** to the vault (`keccak256(roundId, voter)`); `ResolverStake` already `AuthToken` | `vote`/`claimTo` become forwarders |
| `corelay` (t-b371) | `PaymentGate` is *not* an escrow — a session grant, not a hold; it may use a wrapper for its price leg or stay as-is | no escrow to migrate |
| `eth/blobvernance` | `DataRegistry` stays the *data* registry; no change | the list registry is new, in `escrow` |
| others (prawna, steel-restole, mpmq, refuje, autolift, sphinc-wallet, sc, wallitify) | no change in this plan | listed for a future pass |

---

## 7. Non-goals

- **Not a shielded pool, not a private list check.** No note commitments, no
  nullifiers, no hidden subject. The PPOI pass is a **non-inclusion proof over
  public data**; PPOI is carried as a list concept, not RAILGUN's circuits.
- **Not a gate registry.** No `MultiGate`, no `IFundsGate`, no `GatedFunds`
  base, no gate ids. Gating is wrappers + optional sender allowlists (§2.3, §4).
- **Not a PPOI node.** No `ppoi_*` JSON-RPC server, no list-provider scraping.
- **Not an in-protocol list.** No core learns a list key; lists live in the
  wrapper/condition config.
- **No fail-open.** Stale root, missing list, reverting condition, unset enforced
  allowlist — all `false`.

---

## 8. Link coordination

- **t-7e8e (`mythos`)** — the full migration: escrow state moves to the shared
  vault (id = `bytes32(uint256(uint160(peripheral)))`), the gas surface becomes
  forwarders, `escrowStateOf` is added, the shared conformance suite must be
  green against the wired core. `MythosLibrary` and peripherals unchanged.
- **t-596f (`prawna`), t-0d1d (`steel-restole`), t-b371 (`corelay`), t-02d3
  (`blobvernance`)** — a notice that a new `eth/escrow` repo is coming with the
  `IEscrow` seam, the shared `PpoiFundsWrapper`, and the sender allowlist; the
  eth/* consumers (`attest`, `markets`) migrate in this plan; corelay's
  `PaymentGate` is not an escrow so it is unaffected.
- **Coordination order**: publish the interface + conformance suite (E-1), then
  mythos migrates (E-2), then attest + markets (E-3), then the PPOI registry and
  the shared wrapper (P-1, P-2).

---

## 9. Milestones

| id | milestone | done when |
| --- | --- | --- |
| E-1 | **`eth/escrow` package skeleton** — `IEscrow`, `IEscrowCondition`, `EscrowTerms`, `EscrowState`, `SenderPolicy`, `EscrowVault` core (ERC-7201 `mythdao.escrow.v1`, slot pinned), native+ERC-20, partial draw/settle/refund, sender allowlist enforcement, authority seam, `SPEC-escrow-gating.md` | forge tests: open/refund; open/settle-with-condition; partial-draw accounting; deadline; native vs ERC-20 parity; unknown/duplicate ids; reverting condition → refund not block; enforced allowlist admits only listed senders, unset enforced allowlist admits nobody; slot pin; the conformance suite green against `EscrowVault` |
| E-2 | **mythos full migration** — escrow state leaves `MythosCore` for the vault; `escrowBudget`/`chargeGas`/`settleGas`/views become forwarders; `escrowStateOf`; `MythosLibrary` and peripherals unchanged | mythos commit; no escrow fields in `MythosCore`'s layout; conformance suite + mythos's existing 68 forge tests green against the wired core; no second escrow remains |
| E-3 | **attest + markets migration** — `LeanProofRegistry` task escrow and `Resolver` stake escrow both move to the vault (their existing checks become escrow conditions; `claim`/`refund`/`vote`/`claimTo` become forwarders) | both repos' suites green; conformance suite green for both; `taskOf`/`escrowOf` read the vault |
| P-1 | **`PpoiListRegistry`** — listKey → root/epoch/provider/updatedAt; provider-signed updates; governance-seam config; `Sha256ListCommitment` (identical construction to blobs', pinned cross-repo vectors); **stale root → fail closed** | forge tests: register/rotate; forged update refused; root verifies against the blobs vector; epoch rules; root older than `maxAge` → check `false` |
| P-2 | **the condition and the shared wrapper** — `PpoiListCondition` (non-inclusion only) + `PpoiFundsWrapper` (`send`/`approve`/`escrow`/`escrowOnBehalf`), **one deployment shared across contracts**, check logic in the wrapper, escrow delegated after the check, check-before-move, `AuthToken` signature path | forge tests: pass on a clear subject; refuse on a denied one and leave funds untouched; `escrow` opens a list-gated escrow on the vault; `escrowOnBehalf` returns the id opened in the target's escrow space; two different contracts routed through the *same* wrapper share one policy; missing/stale list → fail closed; forged non-inclusion witness refused |

---

## 10. Decisions taken in v2/v3 and remaining risks

**Decided (review, 2026-12-28):**

- *PPOI pass for public transfers = a list non-inclusion proof* — public data, no
  hidden mode, no attestation route.
- *A stale list root fails closed* — a `maxAge`; over it the check is `false`;
  `refund` is not list-gated so funds are not stuck.
- *`mythos` migrates to the escrow protocol entirely* — escrow state moves to the
  shared vault; no aliases, no adapter, no second escrow.
- *PPOI is a wrapper* — shared `PpoiFundsWrapper` that encapsulates the check
  logic and delegates the escrow after the check.
- *The gate system is removed* — no registry, no hook, no gate ids. Gating is
  **wrapped escrows** (composition) + **optional sender allowlists**; wrappers
  are the allowlisted entries when they are the only legal path.
- *Everything migrates* — mythos, `attest`'s `LeanProofRegistry`, `markets`'
  `Resolver` stake escrow; no adapter left on a private escrow.

**Still open:**

- **Which list keys are required, and `any` vs `all`.** A wrapper configures
  `(listKey[], any|all)`; the default should be **all** required lists must pass,
  and an empty list set must be an explicit no-check wrapper, never an accidental
  pass.
- **`maxAge` default.** Per-list `maxAge` vs one global value (a sanctions list
  wants hours; a slow provider's list wants days).
- **Allowlist representation.** `address[]` (small) vs a committed root
  (`verifyOpening` membership, large) — the plan allows both; the default for a
  wrapper-only entry is a one-entry list.
- **Resolver's per-voter keying** — `keccak256(roundId, voter)` is a 2-D key;
  the vault's id is `bytes32`, so the migration composes the two (fine), but the
  `escrowOf` view must keep its ABI.
- **Cost of non-inclusion.** A Merkle non-inclusion opening is `O(log n)` sha256
  hashes; bounded by the provider's dataset (a sanctions list is thousands of
  entries → ~12–15 hashes). Fine per action; a batched path is additive.
