# PLAN: common escrow, a PPOI list verifier wrapper, and modular funds gating

Status: **DRAFT v1 for review** · 2026-12-28 · scope: new package `eth/escrow`
(`mythdao-gh/escrow`) + `mythos` coordination + opt-in adopters in the link

Three asks, one system:

1. **A common escrow interface**, coordinated with `mythos`, so a fund hold can
   be opened, drawn, settled and refunded through one seam regardless of which
   repo's escrow backend is used.
2. **A PPOI list verifier wrapper** — it *sends*, *approves*, or *escrows* funds
   when the payer passes a proof-of-innocence list check, and returns them
   otherwise, through the same escrow system. This is the piece that furthers
   the Railgun replacement: a list-gated transfer path instead of a shielded pool.
3. **A modular funds gating system**, modelled on `eth/governance`: whether a
   gate applies to a contract is **independent of the wrapped contract**, so a
   permissioned escrow-based system can be guarded by PPOI lists without the list
   ever entering the protocol.

The interface/registry split is deliberately the same shape as the governance
plan: a small shared seam (`IGovernanceStructure` there, `IFundsGate` here), a
registry (`MultiBeacon` there, `MultiGate` here), and an opt-in base
(`AttestationGate` there, `GatedFunds` here).

---

## 0. What exists today (measured 2026-12-28)

### 0.1 Escrow surfaces already in the link

| where | what | keying | operations |
| --- | --- | --- | --- |
| `mythos/src/MythosCore.sol` §7.1 | **gas escrow** (wrapped-ETH `MythGas`) | `msg.sender` = the peripheral | `escrowBudget(amount, payer)` pulls `transferFrom(payer→core)`; `chargeGas(amount)` = partial draw (`spentOf += amount`); `settleGas()` pays `spent → gasRecipient` and `escrow − spent → payer`; views `escrowOf/spentOf/payerOf/gasRecipient/gasToken`; `IMythos.sol` declares the same five |
| `eth/attest/src/LeanProofRegistry.sol` | task escrow (native ETH) | `taskId` | `openTask{value}` (payer = `msg.sender`), `claim` pays `author` when the hub attests + export available, `refund` after `deadline` |
| `eth/markets/src/Resolver.sol` | stake escrow | `(roundId, voter)` | `vote` pulls `transferFrom`, `claim` pays out (escrow + reward) |
| `eth/governance` | escrow-adjacent: `AuthVote` signatures + `AuthToken` EIP-3009 (`transferWithAuthorization` / `approveWithAuthorization`), `GovernanceExecutor` batch | — | signed, relayed, replay-windowed |

So there are **four** escrow shapes and no shared seam: two hold native ETH,
two are ERC-20; one is a *meter* (draw-as-you-go), three are *holds*
(all-or-nothing at settlement). A common interface has to cover both.

### 0.2 The compliance/list layer (what "PPOI" means here)

Research (docs.railgun.org, "Private Proofs of Innocence", fetched 2026-12-28):

- PPOI is **optional and separate** from RAILGUN's core contracts; it does not
  change how funds move. A **List Provider** publishes a dataset of bad-actor
  (transactions, addresses) — the live providers cited are Elliptic, ScamSniffer,
  PureFi, SlowMist, Chainalysis Sanctions Oracle — and a wallet generates a
  **proof of non-inclusion** against that dataset. Anyone may publish a list.
- **Lists are keyed** (`listKey`); a user/wallet picks which lists apply (e.g.
  EU vs US). The ZK proof is per provider, verified and then carried forward on
  subsequent interactions. PPOI nodes serve the proof data
  (`ppoi_*` JSON-RPC: `ppoi_poi_events`, `ppoi_transact_proofs`,
  `ppoi_blocked_shields`, `ppoi_submit_poi_events`, …).
- The **only** user-facing effect is a delay (an "Unshield-Only Standby Period",
  1 hour in current wallets) before a fresh shield can be spent forward; funds
  can always be returned. It never gates the privacy system itself.

**The consequence for us.** A ZK proof of non-inclusion is needed to **hide who
is being checked** (a shielded commitment). For a *public* transfer, the check
is a list lookup: the contract can see the address. So a list verifier has three
modes, and the wrapper should accept any:

1. **lookup** — public: is this address (or tx) on the list? (a signed list
   snapshot / on-chain set; no proof, no privacy)
2. **non-membership proof** — the payer stays hidden: the list is a committed
   Merkle root, the payer proves non-inclusion (this is the PPOI shape)
3. **attestation** — an off-chain PPOI node verified a proof and the verdict is
   recorded in `AttestationHub` (`isAttested(ppoiProgramId, digest)`)

We already have the pieces for (2) and (3): `blobs/src/MerkleCommitment.sol` is
a **proof-bound, post-quantum sha256 balanced Merkle tree** (`verifyOpening(root,
index, leaf, opening)`, leaf `sha256(0x00‖leaf)`, node `sha256(0x01‖l‖r)`, split
`2^⌊log2(n−1)⌋`), and `eth/attest`'s `AttestationHub` is the generic statement
registry. (2) is the *same tree* as a list commitment; (3) is a hub program id.

### 0.3 The gating precedent (`eth/governance`)

- `MultiBeacon` holds `bytes32 id → impl` + a per-id **structure** (with a
  default); every mutation is gated by `IGovernanceStructure.isAuthorized(id,
  caller, next, proof)` — no owner in the beacon. `registerCore` is one-time and
  gated by the *default* structure; `setStructure` is gated by the *current*
  structure (so `NullStructure` is permanently frozen).
- `GovernedProxy` (beacon slot + id slot) makes the **contract** independent of
  the **implementation**, and `readGovernedProxy` (function-first, slot fallback)
  is the shared read path; `deploy check` fails closed on governance-identity
  drift; `BeaconRegistry` is a convenience index only.
- The rules that made that work: *one contract on one beacon*, *the core is a
  storage rewrite not a wrapper*, *an authorization-critical core never gets an
  EOA authority*, and *the gate object is a small contract the beacon consults*.

The gating plan (§4) is this exact pattern applied to **funds** instead of
**code**.

### 0.4 Railgun removal context

`PLAN-deploy.md` §2.7/R-4 removed RAILGUN from the deployment tooling (not
post-quantum; `grep -i railgun` gate). `private-rail`, `railgun-vendor/*`, and
`contract-api/src/railgun/*` are the remaining surfaces. PPOI — as a *list*
concept, not RAILGUN's circuit — is what the replacement keeps: a portable
proof-of-innocence check over a list anyone can publish.

---

## 1. Requirements

- **R-1 — one escrow interface, shared with `mythos`.** A single Solidity seam
  covers *fund → hold → (draw) → settle-or-refund* for native ETH and ERC-20,
  for both the *meter* case (mythos: partial draws) and the *hold* case
  (attest/markets: all-or-nothing). `mythos` implements or exposes the same
  semantics without losing its gas-meter behaviour; a shared conformance test
  suite is the arbiter.
- **R-2 — a PPOI list verifier wrapper.** It offers three funded actions —
  `send`, `approve`, `escrow` — and executes the action only if the payer passes
  the PPOI list check; otherwise the funds are returned. The escrow action uses
  the R-1 system.
- **R-3 — a modular funds gating system.** Whether a gate is active, and which
  gate, is configurable **independently of the wrapped contract** (the contract
  only opts into an authority seam, as with `AttestationGate`). A permissioned
  escrow-based system can therefore be guarded by PPOI lists with no in-protocol
  knowledge of the list.
- **R-4 — fail closed, and no EOA authority over anything authorization-critical.**
  The governance rule `.authority = never a bootstrap EOA` carries over: a
  `MultiGate`'s structure, and any gate that decides fund movement, is a
  governance object.
- **R-5 — coordinated over the pi-link.** The shared interface and the
  conformance suite are published first; `mythos` (t-7e8e) replies with its
  conformance commit; adopters opt in one at a time.

---

## 2. The common escrow interface (R-1)

### 2.1 The seam

New package `eth/escrow` (`mythdao-gh/escrow`), `src/escrow/`:

```solidity
/// One escrow's immutable terms.
struct EscrowTerms {
    address token;       // address(0) = native ETH
    address payee;       // paid on settle when the condition holds
    address condition;   // IEscrowCondition; address(0) = unconditional release
    uint64  deadline;    // after this, refund is allowed (0 = no deadline)
    bool    partial;     // may the spender draw down in parts (the meter case)
    address spender;     // who may `draw` (address(0) = nobody; the meter's engine)
}

/// Opaque to the escrow — the gate interprets it.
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

    /// Partial release (the meter case). Only `terms.spender`.
    function draw(bytes32 id, uint256 amount) external;

    /// Resolve: pay the payee if the condition holds, else refund the payer.
    function settle(bytes32 id, bytes calldata proof) external;

    /// Refund in full to the payer (after `deadline`, or when unsettled + 0 drawn).
    function refund(bytes32 id) external;

    function escrowState(bytes32 id) external view returns (EscrowState memory);
}
```

Design points, each tied to something that already exists:

- **id is `bytes32`, chosen by the opener** — the same convention as `MultiBeacon`
  ids (`keccak256(utf8("<repo>.<Contract>"))`) and the `attest` statement ids.
  Makes a mythos peripheral's escrow id `bytes32(uint256(uint160(peripheral)))`.
- **`spender` + `partial` are a separate role from `payee`** — that is what
  lets the *meter* case (mythos: engine draws per block, settlement sends spent →
  `gasRecipient` and the remainder → payer) share the interface with a *hold*
  (all-or-nothing at a deadline).
- **`condition` is an address, not a bool** — the pluggable seam for R-2/R-3
  (`address(0)` = unconditional; `PpoiListCondition` = list-gated).
- **`settle` takes a proof and does both branches** — matches `settleGas()`'s
  one-shot "spent → recipient, remainder → payer" and the `claim`/`refund` pair.
- **Native ETH and ERC-20 are one shape** (`token == address(0)`), so a caller
  treats both identically. Use `SafeERC20`-style checks or the repo's no-lib
  convention; the reference `EscrowVault` does the ERC-20 leg with a
  `transferFrom`/`transfer` return check.
- **Fail-closed**: unknown id → revert `UnknownEscrow`; wrong status →
  `AlreadySettled`; a condition that reverts is `false` (non-satisfaction), not a
  bubbled failure — a gate bug must not block a refund.

### 2.2 The reference `EscrowVault` (a core, not a new owner)

`EscrowVault` is the shared backend: an `Initializable7201` core behind a
`GovernedProxy` over a `MultiBeacon` id `escrow.EscrowVault`, exactly like the
G-6/G-7 cores. Its storage lives under the ERC-7201 namespace
`mythdao.escrow.v1`:

```
keccak256(abi.encode(uint256(keccak256("mythdao.escrow.v1")) - 1)) & ~0xff
= 0x284965b43acdf69bc1ca477144fc3b92de4ff9d55e82b60ccf284e7d69b69e00
```

There is **no owner**; config (which conditions are trusted for which escrow
family, a fee recipient if any) is behind the `IGovernanceAuthority` seam, so a
`GovernanceExecutor`/`Committee` — never a bootstrap EOA — can change it (R-4).
A contract that wants an escrow does not become a vault: it calls the one vault,
so escrow state and balances are shared and there is a single place that answers
"who holds these funds?".

### 2.3 Coordination with `mythos`

`mythos`'s gas escrow is a **meter keyed by the peripheral** (§0.1). It maps
onto the interface as follows; the plan's ask is that mythos *either* exposes
these aliases directly (3 thin functions + 1 view, no behaviour change) *or*
implements the view in an adapter, whichever is less intrusive in
`MythosCore.sol`:

| `IEscrow` | mythos today | mapping |
| --- | --- | --- |
| `open(id, terms, payer, amount)` | `escrowBudget(amount, payer)` | `id = bytes32(uint160(msg.sender))`; `token = gasToken()`; `spender = the engine`; `partial = true`; `payee = gasRecipient()` |
| `draw(id, amount)` | `chargeGas(amount)` | the engine is the `spender`; `to` is fixed to `gasRecipient()` |
| `settle(id, proof)` | `settleGas()` | one-shot: `spent → gasRecipient`, `escrow − spent → payer` |
| `refund(id)` | `settleGas()` with `spent == 0` | after deadline, full refund to `payerOf` |
| `escrowState(id)` | `escrowOf` + `spentOf` + `payerOf` | **the one addition**: a view returning the `EscrowState` shape |

The **shared conformance suite** (in `eth/escrow/test/Conformance.t.sol`, an
abstract contract) runs against any `IEscrow`: open/refund, open/settle-with-
condition, partial-draw accounting (`drawn ≤ amount`, `settle` pays only the
remainder), deadline ordering, unknown/duplicate ids, native vs ERC-20 parity,
a reverting condition → refund not block. Mythos runs it against a mock
peripheral wired to its core, so both sides are checked against one document.

Deliberately **not** asked of mythos: no storage rewrite, no new proxy, no change
to `escrowBudget`/`chargeGas`/`settleGas`, no dependency from mythos on the
escrow package (the interface is a pure Solidity `interface`, vendored or
submodule-pinned per the dependency rule).

---

## 3. The PPOI list verifier and the wrapper (R-2)

### 3.1 Lists are data, not a circuit

A PPOI observation for us is a **list**, keyed by a `listKey`:

- **`PpoiListRegistry`** (namespace `mythdao.ppoi.v1`, slot
  `keccak256(abi.encode(uint256(keccak256("mythdao.ppoi.v1")) - 1)) & ~0xff`
  = `0x28b16008deca2c6158160f1cddb2a154e16ac832146c454abbd272a49b4ad900`):
  `listKey → ListState { bytes32 root; uint64 epoch; address provider; uint64
  updatedAt; bool exists; }`, plus the list's *kind* (`denylist` = non-inclusion
  is a pass, `allowlist` = inclusion is a pass).
- **Who may update a list** is the K-4 pattern: a **provider signature**
  (EIP-712 over `(listKey, root, epoch, chainId)` by a declared provider
  address, `SignatureChecker`-uniform so a provider can be an EOA or a smart
  account) or an **attestation** in `AttestationHub` (`isAttested(ppoiProgramId,
  digest)`). The registry's own config is behind the `IGovernanceAuthority` seam
  (R-4).
- **The commitment** is a `sha256` balanced Merkle tree — the *same* construction
  as `blobs/src/MerkleCommitment.sol` (leaf `sha256(0x00‖leaf)`, node
  `sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion). We implement it in
  `escrow` (`Sha256ListCommitment`) rather than depending on `blobs` (blobs is a
  link repo, not an org repo), and pin **cross-repo test vectors** so a root
  computed by either side verifies in the other.

### 3.2 The verifier (`PpoiListCondition`, an `IEscrowCondition`)

`PpoiListCondition.isSatisfied(escrowId, proof)` where the proof is
`abi.encode(address subject, bytes32[listKey…] lists, …)`: it decodes the
configured required lists (each with its root from the registry), and passes
when, for every required list,

- **denylist**: `subject`'s list leaf is **not** in the root (a lookup when the
  leaf is public; a `verifyOpening` non-inclusion path when hidden), and
- **allowlist**: the leaf **is** in the root,

or, in the hub-compatibility mode, `hub.isAttested(ppoiProgramId, digest)` holds
for the `(subject, listKey, epoch)` tuple. A list that is required and missing
from the registry (or a root at the wrong epoch) → `false`; the check never
falls open (R-4).

The condition is **lookup-first**: for a public transfer the leaf is the payer
address and the check is a plain read, no proof — the ZK proof is only needed
when the payer must stay hidden (§0.2), which is exactly the Railgun-replacement
requirement (furthering it, not re-creating a shielded pool).

### 3.3 The wrapper (`PpoiFundsWrapper`)

One entry point per funded action, all on the same escrow system:

| action | on pass | on fail |
| --- | --- | --- |
| `send(token, to, amount, ppoi)` | transfer `from → to` (ERC-20 `transferFrom`, or ETH `call`) | **return**: the funds never leave the payer (or are refunded from the wrapper if a path pulled them first) |
| `approve(token, spender, amount, ppoi)` | `approve(spender, amount)` (or the `AuthToken.approveWithAuthorization` path) | return (no approval written) |
| `escrow(terms, amount, ppoi)` | `IEscrow.open(...)` on the shared vault with a `PpoiListCondition` attached, so the hold itself is list-gated | return (no escrow opened) |

Rules the wrapper keeps:

- **Check before moving.** Nothing is pulled and then returned on the happy
  path; the "return" branch is a no-op for `send`/`approve` (the payer signed
  nothing yet) and an explicit refund only for a pre-funded path. A wrapper that
  pulls first and refunds on failure is allowed but must say so, because it needs
  an allowance and adds a reentrancy surface.
- **Signature-pulled funds**: when the token is an `AuthToken` (e.g.
  `fakeable`/`ResolverStake`), the wrapper accepts the EIP-3009
  `transferWithAuthorization`/`approveWithAuthorization` form so a relayer can
  submit a list-gated transfer from a signer who never pre-approves (§0.1).
- **The wrapper holds no funds** and has no owner; its config (which
  condition/list keys, which hub) is behind the governance seam.
- **It is a `GatedFunds` consumer** (§4), so *whether* the wrapper requires PPOI
  at all is a gate setting, not a property of its bytecode — the same wrapper can
  run ungated in one deployment and PPOI-gated in another.

---

## 4. The modular funds gating system (R-3)

### 4.1 Mirror of governance, applied to funds

```solidity
struct GateContext {
    address subject;   // the contract whose funds are being gated
    bytes4  selector;  // the action
    address caller;
    address token;
    uint256 amount;
}

interface IFundsGate {
    /// May `caller` move `amount` of `token` through `subject.selector`?
    function isAuthorized(bytes32 gateId, GateContext calldata ctx, bytes calldata proof)
        external view returns (bool);
}
```

- **`MultiGate`** — the `MultiBeacon` analogue: `bytes32 gateId → IFundsGate`
  plus a default gate, with **no owner**. Every mutation is gated by an
  `IGovernanceStructure` (reuse `eth/governance` directly):
  `setGate(gateId, gate, proof)` consults the *current* gate's structure (so a
  `NullGate` id is frozen), `registerGate` is one-time and gated by the default
  structure, exactly as `MultiBeacon` does for implementations and structures.
  Its storage is the ERC-7201 namespace `mythdao.gate.v1`
  (`0x5cc0b38441425b57d4125e8c2d9cb085150ecab73aae6c4e04fc76d751fa9a00`).
- **`GatedFunds`** — the opt-in base (like `AttestationGate`): a wrapped contract
  inherits it and calls `_requireGate(gateId, ctx, proof)`. It holds *one*
  `IMultiGate` pointer; with `address(0)` the base is a pass-through (the
  "not gated" deployment). Nothing else about the contract changes, and the set
  of active gates lives in the `MultiGate`, **not in the contract** — so
  enabling, disabling or swapping a gate never touches the wrapped contract's
  code or storage.
- **Gates shipped**: `NullGate` (always allow — the default), `PpoiListGate`
  (the §3.2 condition as a gate, so a permissioned escrow system can require a
  PPOI list without knowing the list exists), `OwnedGate` (one owner, for
  bootstrap), `StakeGate` (a stake threshold — the `sc` `GovernanceAuthority`
  shape), and `RoleGate`. Each is a small contract; the diverse-
  implementation rule from the guard compartment is the pattern for anyone who
  wants several.

### 4.2 How an existing permissioned system opts in (no in-protocol change)

A permissioned escrow system (candidates, measured in §0.1) keeps its own auth
and adds exactly one thing: a `_requireGate` call at the fund-moving entry, and
an `IMultiGate` pointer set at initialize. Examples, all **opt-in**:

- `LeanProofRegistry.claim()`/`refund()` — gate the payout by a PPOI list, so a
  task can pay only attested-and-innocent authors without the registry learning
  what a list is. Its own `Task`/escrow shape is untouched.
- `markets/Resolver` — a stake-gate or PPOI-gate per round, decided by the
  existing governance structure rather than the resolver's code.
- `corelay/PaymentGate` — gate a session purchase by a list; it already has the
  authority seam and a price in storage.
- `EscrowVault` itself — the R-1 `EscrowVault` reads `MultiGate` when its
  `EscrowTerms.condition` is a gate-backed condition, which unifies R-2's
  `escrow` branch and R-3: both consult the **same** gate registry.

Opt-in means: a repo that does not call `_requireGate` is unaffected, and a repo
that does can still run with `gate == 0` (the pre-gating behaviour). That is the
"independent of the wrapped contract" requirement (R-3).

### 4.3 Non-negotiables carried from the governance plan

1. `MultiGate` has no owner; the structure is the only authority, and the
   structure may never be a bootstrap EOA for an authorization-critical gate
   (a PPOI gate over fund movement is authorization-critical).
2. One gate registry per project, like one beacon per project; gates are per
   `(gateId)` not per contract, so one `PpoiListGate` serves many systems.
3. A gate that reverts is a **no** (fail closed), never a pass.
4. The read path is function-first with a slot fallback (`readGate` in
   `escrow/js`, mirroring `readGovernedProxy`), and `deploy check` fails closed
   on a gate-identity change if the deploy spec names one.

---

## 5. Per-repo dispositions

| repo | change | note |
| --- | --- | --- |
| `eth/escrow` (new, `mythdao-gh/escrow`) | the package: `IEscrow`/`EscrowVault`/`IEscrowCondition`, `PpoiListRegistry`/`PpoiListCondition`/`Sha256ListCommitment`, `PpoiFundsWrapper`, `IFundsGate`/`MultiGate`/`GatedFunds`/`NullGate`/`PpoiListGate`, conformance suite, `spec/SPEC-escrow-gating.md`, `lib/governance` submodule pin | `governance` reused, not copied; `out/`/`cache/` untracked from day one |
| `mythos` (t-7e8e) | `IEscrow` conformance: `escrowState` view (+ 3 aliases or an adapter), shared conformance test against a mock peripheral | no behaviour change; no dependency on the escrow package |
| `eth/attest` | `LeanProofRegistry` opts in to `GatedFunds` (gate on `claim`/`refund`) | its escrow stays in the contract for now; a later repin to `IEscrow` is a separate change |
| `eth/markets` | `Resolver` opts in (gate per round); `ResolverStake` already `AuthToken` | opt-in only |
| `corelay` (t-b371) | `PaymentGate` opts in (gate on `payForGrant`) | its authority seam already exists |
| `eth/blobvernance` | `DataRegistry` stays the *data* registry; no change | the list registry is new, in `escrow` |
| others (prawna, steel-restole, mpmq, refuje, autolift, sphinc-wallet, sc, wallitify) | no change in this plan | listed for a future opt-in pass |

---

## 6. Non-goals

- **Not a shielded pool.** No note commitments, no nullifiers, no shielded
  transfer. The Railgun replacement is a list-gated *public* transfer/escrow, not
  a privacy pool; PPOI is carried as a list concept, not RAILGUN's circuits.
- **Not a PPOI node.** No `ppoi_*` JSON-RPC server, no list-provider scraping;
  the registry takes signed/attested roots (and the hub-compat path takes a
  verdict).
- **Not an in-protocol list.** No core learns a list key; lists live in
  `MultiGate`/`PpoiListCondition` config.
- **Not a rewrite of mythos's gas escrow.** Its behaviour, state layout and ABI
  are unchanged; only a `stateOf`-shaped view and thin aliases are asked.
- **No new authority over fund movement.** A gate never replaces the wrapped
  system's own authorization; it *adds* a check (`_requireGate`), and a `NullGate`
  is the pre-gating behaviour.

---

## 7. Link coordination

- **t-7e8e (`mythos`)** — the interface is in §2.1/§2.3. Ask: (a) confirm the
  mapping table, (b) add the `escrowState` view (or an adapter) exposing
  `(token, payer, amount, drawn, status)`, (c) run the shared conformance suite
  against a mock peripheral. No other change to `MythosCore`.
- **t-596f (`prawna`), t-0d1d (`steel-restole`), t-b371 (`corelay`), t-02d3
  (`blobvernance`)** — a notice that a new `eth/escrow` repo is coming with the
  `IEscrow` seam and the `MultiGate` registry; corelay is the first opt-in
  candidate (`PaymentGate`), the others are unaffected unless they opt in.
- **Coordination order**: publish the interface + conformance suite first (E-1),
  then mythos confirms (E-2), then the PPOI pieces (P-1..P-3), then the gate and
  the first adopter (M-1..M-2).

---

## 8. Milestones

| id | milestone | done when |
| --- | --- | --- |
| E-1 | **`eth/escrow` package skeleton** — `IEscrow`, `IEscrowCondition`, `EscrowState`, `EscrowVault` core (ERC-7201 `mythdao.escrow.v1`, slot pinned by a derivation test), native+ERC-20, partial draw/settle/refund, authority seam, `SPEC-escrow-gating.md` | forge tests: open/refund; open/settle-with-condition; partial-draw accounting; deadline; native vs ERC-20 parity; unknown/duplicate ids; reverting condition → refund not block; slot pin; the abstract conformance suite runs green against `EscrowVault` |
| E-2 | **mythos conformance** — the mapping table agreed and landed: `escrowState` view (+ aliases or adapter), conformance suite green against a mythos mock peripheral | mythos commit with the view + test; the shared suite passes for both backends |
| P-1 | **`PpoiListRegistry`** — listKey → root/epoch/provider/kind; provider-signed or hub-attested updates; governance-seam config; `Sha256ListCommitment` (identical construction to blobs', pinned cross-repo vectors) | forge tests: register/rotate a list; a forged update refused; root verifies against the blobs vector; epoch/kind rules |
| P-2 | **the verifier and the wrapper** — `PpoiListCondition` (`IEscrowCondition`) + `PpoiFundsWrapper` (`send`/`approve`/`escrow`), pass → action, fail → return, check-before-move, `AuthToken` signature path | forge tests: pass on a clear address; refuse on a denied one and leave funds untouched; escrow branch opens a list-gated escrow; approve branch writes nothing on fail; auth-token path; missing list → fail closed |
| P-3 | **hub compatibility** — `hub.isAttested(ppoiProgramId, …)` route so an off-chain PPOI node verdict gates a transfer | forge test with the `AttestationHub` fixture (`HubSet`); a non-attested verdict refused |
| M-1 | **the gating system** — `IFundsGate`, `MultiGate` (structure-gated, mirror `MultiBeacon`), `GatedFunds` base, `NullGate`, `PpoiListGate`, `OwnedGate`, `StakeGate`; ERC-7201 `mythdao.gate.v1` slot pinned; `readGate` js helper | forge tests: gate set/register structure-gating incl. frozen after `NullGate`; gate active/inactive independent of the wrapped contract (same bytecode, two deployments); a reverting gate = deny; failing gate leaves funds untouched |
| M-2 | **first adopters** — `corelay` `PaymentGate` (gate on `payForGrant`), `markets` `Resolver` gate per round, `attest` `LeanProofRegistry` gate on `claim`/`refund` | each repo's suite green with the gate off (behaviour unchanged) and with a PPOI gate on; `deploy check` fails closed on a named gate-identity change |

---

## 9. Risks and open questions

- **What "passes PPOI" means for a public transfer.** The ZK proof is only
  needed to hide the payer; for a public transfer the check is a lookup (§0.2).
  The plan treats the proof as one of three modes (lookup / non-membership /
  attestation) and leaves the choice to the gate config — confirm this is the
  intended reading of "a PPOI list verifier wrapper".
- **List freshness.** A list root is a snapshot; a denylist check against a stale
  root lets a newly-flagged address through. Mitigation: `epoch` in the
  registry + an optional per-gate `maxAge`, and the hub-compat path carries the
  verdict's own timestamp. Open: should a stale root **fail closed** (blocking
  transfers until the provider updates) or **fail open** (with a warning)?
- **Cost of non-membership.** A Merkle non-inclusion proof in a balanced tree is
  `O(log n)` hashes (`sha256`), cheap in Solidity for a public `subject`; the
  hidden-subject case needs a commitment the list itself contains (a `setRoot`
  of blinded commitments, RAILGUN-style) which is a larger design — the plan's
  v1 is the public lookup + hub-attestation path, with the hidden path additive.
- **Adapter vs aliases on mythos.** The aliases are 3 functions + 1 view; the
  adapter is a separate contract. Either satisfies E-2; the choice belongs to
  t-7e8e to avoid touching `MythosCore` if they prefer not to.
- **Which list keys are "required".** A gate configures `(listKey[], any|all)`;
  the default should be **all** required lists must pass, and an empty list set
  must be an explicit `NullGate`, never an accidental pass (fail closed).
- **Do the adopters keep their own escrow?** v1 keeps them and adds the gate;
  a later, separate repin to `IEscrow`/`EscrowVault` would unify balances — out
  of scope here (avoids a storage rewrite on three live systems).
