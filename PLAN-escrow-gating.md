# PLAN: common escrow, a PPOI list verifier wrapper, and modular funds gating

Status: **DRAFT v2 for review** · 2026-12-28 · scope: new package `eth/escrow`
(`mythdao-gh/escrow`) + a full `mythos` migration + opt-in adopters in the link

v2 (this revision) folds in the four review decisions:

1. **A PPOI pass for a public transfer is just a list non-inclusion proof** —
   submitted over public data, so nothing is hidden and no privacy mode exists.
   One check, one proof shape.
2. **A stale list root fails closed** — a root older than the configured
   `maxAge` is a `false`, never an open gate, never a warning-only.
3. **`mythos` migrates to the escrow protocol entirely** — the gas escrow state
   moves out of `MythosCore` into the shared vault; no aliases, no adapter, no
   second escrow left behind.
4. **PPOI is a wrapper as well.** The PPOI wrapper *encapsulates the gate
   logic* and *delegates the escrow* after the checks; the wrapped contract can
   use the gate system to decide which senders are allowed; one wrapper
   deployment can be shared across many contracts.

The shape is deliberately the `eth/governance` shape: a small shared seam
(`IGovernanceStructure` there, `IEscrow`/`IFundsGate` here), a registry
(`MultiBeacon` there, `MultiGate` here), and an opt-in base (`AttestationGate`
there, `GatedFunds` here).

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
  EU vs US). PPOI nodes serve the proof data (`ppoi_*` JSON-RPC:
  `ppoi_poi_events`, `ppoi_transact_proofs`, `ppoi_blocked_shields`,
  `ppoi_submit_poi_events`, …).
- The **only** user-facing effect is a delay (an "Unshield-Only Standby Period",
  1 hour in current wallets) before a fresh shield can be spent forward; funds
  can always be returned. It never gates the privacy system itself.

**The consequence for us (decision, v2).** A list check is a **non-inclusion
proof** against a committed list root, and that is the whole check. The proof is
submitted over public data (the subject and the list are public), so it is not a
privacy mechanism here and we add no shielded/hidden mode and no attestation
route: one commitment (a sha256 balanced Merkle tree of the list), one proof
shape (`verifyOpening` non-inclusion), one failure rule.

We already have the tree: `blobs/src/MerkleCommitment.sol` is a **proof-bound,
post-quantum sha256 balanced Merkle tree** — leaf `sha256(0x00‖leaf)`, node
`sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion,
`verifyOpening(root, index, leaf, opening)`. The PPOI list commitment is that
same construction (`Sha256ListCommitment` in `escrow`, pinned against blobs' test
vectors so a root computed on either side verifies on the other).

**Stale roots fail closed (decision, v2).** Every list state carries an `epoch`
and an `updatedAt`; a gate configures `maxAge`. If `block.timestamp − updatedAt
> maxAge` the check returns `false` — a stale list blocks the action, and the
wrapped system's pre-existing refund path is what returns the funds (the money is
never stuck: `refund` is not list-gated). There is no "fail open with a warning"
branch.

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
**code**; and the PPOI wrapper (§3) is the same pattern applied to **who may
move funds at all**.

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
  (attest/markets: all-or-nothing). **`mythos` migrates to this protocol
  entirely** (decision, v2): its gas escrow state and transitions move to the
  shared vault; `MythosCore` keeps only forwarders so the engine and peripherals
  are unchanged.
- **R-2 — a PPOI wrapper.** It offers funded actions — `send`, `approve`,
  `escrow` — and executes one only if the payer passes a **list non-inclusion
  proof**; otherwise the funds are returned. It **encapsulates the gate logic**
  and **delegates the escrow** after the check, and one deployment can be
  **shared across contracts**.
- **R-3 — a modular funds gating system.** Whether a gate is active, and which
  gate, is configurable **independently of the wrapped contract** (the contract
  only opts into an authority seam, as with `AttestationGate`), and the wrapped
  contract uses it to decide **which senders are allowed**. A permissioned
  escrow-based system can therefore be guarded by PPOI lists with no in-protocol
  knowledge of the list.
- **R-4 — fail closed, and no EOA authority over anything authorization-critical.**
  A stale list root is a `false`; a missing list is a `false`; a reverting gate
  is a `false`. The governance rule `.authority = never a bootstrap EOA` carries
  over: `MultiGate`'s structure, and any gate deciding fund movement, is a
  governance object.
- **R-5 — coordinated over the pi-link.** The shared interface and the
  conformance suite are published first; `mythos` (t-7e8e) migrates and reports
  its conformance commit; adopters opt in one at a time.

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
- **`condition` is an address, not a bool** — the pluggable seam for R-2 (`address(0)`
  = unconditional; `PpoiListCondition` = list non-inclusion).
- **`settle` takes a proof and does both branches** — matches `settleGas()`'s
  one-shot "spent → recipient, remainder → payer" and the `claim`/`refund` pair.
- **Native ETH and ERC-20 are one shape** (`token == address(0)`), so a caller
  treats both identically.
- **Fail-closed**: unknown id → revert `UnknownEscrow`; wrong status →
  `AlreadySettled`; a condition that reverts is `false` (non-satisfaction), not a
  bubbled failure — a gate bug must not block a refund.

### 2.2 The reference `EscrowVault` (a core, not a new owner)

`EscrowVault` is the shared backend: an `Initializable7201` core behind a
`GovernedProxy` over a `MultiBeacon` id `escrow.EscrowVault`, exactly like the
G-6/G-7 cores. Its storage lives under the ERC-7201 namespace
`mythdao.escrow.v1`:

```text
keccak256(abi.encode(uint256(keccak256("mythdao.escrow.v1")) - 1)) & ~0xff
= 0x284965b43acdf69bc1ca477144fc3b92de4ff9d55e82b60ccf284e7d69b69e00
```

There is **no owner**; config (which conditions are trusted for which escrow
family, a fee recipient if any) is behind the `IGovernanceAuthority` seam, so a
`GovernanceExecutor`/`Committee` — never a bootstrap EOA — can change it (R-4).
A contract that wants an escrow does not become a vault: it calls the one vault,
so escrow state and balances are shared and there is a single place that answers
"who holds these funds?".

### 2.3 Full `mythos` migration (decision, v2)

`mythos`'s gas escrow is lifted out of `MythosCore` into the escrow protocol.
Because `MythosCore` is already a `GovernedProxy` core over a `MultiBeacon`
(`mythdao.core.mythosCore.v1`, G-8), a storage rewrite is the sanctioned move
(the governance plan's rule: *the core is a storage rewrite, not a wrapper*).

**What moves.** The escrow state leaves `MythosCore`'s `Layout` and lives in the
vault, keyed by `id = bytes32(uint256(uint160(peripheral)))`:

| `MythosCore` today | after migration |
| --- | --- |
| `Layout.escrowOf[peripheral]`, `spentOf[peripheral]`, `payerOf[peripheral]` | removed from `Layout` (the vault's `EscrowState` holds `amount`/`drawn`/`payer`) |
| `Layout.gasToken`, `Layout.gasRecipient` | become the escrow's `terms.token` and `terms.payee`; the core keeps only the *defaults* it passes to `open` |
| `escrowBudget(amount, payer)` | forwarder: `IEscrow(vault).open(id, terms, payer, amount)` where `terms = {token: gasToken, payee: gasRecipient, condition: 0, deadline: 0, partial: true, spender: engineOf(peripheral)}` |
| `chargeGas(amount)` | forwarder: `IEscrow(vault).draw(id, amount)` (the engine is the escrow's `spender`) |
| `settleGas()` | forwarder: `IEscrow(vault).settle(id, "")` (unconditional: drawn → `gasRecipient`, remainder → payer) |
| `escrowOf/spentOf/payerOf/gasRecipient/gasToken` views | forwarders reading `IEscrow.escrowState` (ABI preserved, one storage read each) |

**What does not change.** `MythosLibrary` (the inheritable engine), the
peripheral contracts, the `epilogue`/`settleGas` call sites, the engine's gas
accounting rules, and the `IMythos` gas surface names — the library keeps calling
`_mythos().chargeGas(...)` / `_mythos().settleGas()`, and those now forward. The
only behavioural difference is *where* the funds sit (the shared vault instead
of the core) and that the vault enforces the same accounting (`drawn ≤ amount`,
one-shot settle, no partial settle).

**Conformance.** The shared suite (`eth/escrow/test/Conformance.t.sol`, an
abstract contract) runs against `EscrowVault` and against a `MythosCore` wired to
it, over the same scenarios: open/refund, open/settle-with-condition, partial
draws (`drawn ≤ amount`, `settle` pays only the remainder), deadline ordering,
unknown/duplicate ids, native vs ERC-20 parity, a reverting condition → refund
not block, and the meter's `charge`-then-`settle` sequence.

**One addition to `MythosCore`'s ABI:** `escrowStateOf(address peripheral)`
returning the `EscrowState` shape (the three old views stay, reading through
it), so an external reader has one call for the whole escrow.

---

## 3. The PPOI list verifier and the wrapper (R-2)

### 3.1 Lists are data, not a circuit

A PPOI observation for us is a **list**, keyed by a `listKey`:

- **`PpoiListRegistry`** (namespace `mythdao.ppoi.v1`, slot
  `keccak256(abi.encode(uint256(keccak256("mythdao.ppoi.v1")) - 1)) & ~0xff`
  = `0x28b16008deca2c6158160f1cddb2a154e16ac832146c454abbd272a49b4ad900`):
  `listKey → ListState { bytes32 root; uint64 epoch; address provider; uint64
  updatedAt; bool exists; }`, plus the list's kind (`denylist` = non-inclusion is
  a pass; `allowlist` is the same check inverted, handled by the gate config, not
  by a second proof shape).
- **Who may update a list** is the K-4 pattern: a **provider signature**
  (EIP-712 over `(listKey, root, epoch, chainId)` by a declared provider
  address, `SignatureChecker`-uniform so a provider can be an EOA or a smart
  account). The registry's own config (provider set, authority) is behind the
  `IGovernanceAuthority` seam (R-4).
- **The commitment** is a `sha256` balanced Merkle tree — the *same* construction
  as `blobs/src/MerkleCommitment.sol` (leaf `sha256(0x00‖leaf)`, node
  `sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion). We implement it in
  `escrow` (`Sha256ListCommitment`) rather than depending on `blobs` (blobs is a
  link repo, not an org repo), and pin **cross-repo test vectors** so a root
  computed by either side verifies in the other.
- **Non-inclusion** is the only check: `isSatisfied` verifies that `subject`'s
  leaf is **not** in the list root via `verifyOpening(root, index, leaf,
  opening)` — a membership proof is the *negative* of the check, so the same
  primitive answers both. There is no hidden-subject mode (decision, v2): the
  subject is public, the proof is public data.

### 3.2 The verifier (`PpoiListCondition`, an `IEscrowCondition`)

`PpoiListCondition.isSatisfied(escrowId, proof)` decodes the proof:
`abi.encode(address subject, bytes32 listKey, uint256 index, bytes32 leaf, bytes
opening)`; it reads the registry for `listKey`, and:

1. **fails closed** if the list is absent, `kind` is not a denylist, or the root
   is **stale** (`block.timestamp − updatedAt > maxAge`) → `false`;
2. verifies `leaf == sha256(0x00‖subject)` is **not** in `root` (a non-inclusion
   opening: the `index`/`opening` witness proves the neighbouring leaves, so a
   forged witness cannot claim absence) → pass;
3. a proof that names a different `subject` (or a leaf that is not the subject's
   hash) → `false`.

`maxAge` is per-gate config (default a conservative value set at deploy); a
stale root blocks (decision, v2) — the refund path in the escrow is *not*
list-gated, so funds are never stuck.

### 3.3 The PPOI wrapper — shared, encapsulates the gate logic, delegates escrow (decision, v2)

`PpoiFundsWrapper` is the single entry point for a **list-gated** funded action,
and it is one deployment that **many contracts share**:

```text
caller ──► PpoiFundsWrapper.<action>(...)
              │  1. gate logic lives HERE (list keys, roots, staleness, sender policy)
              │  2. PPOI non-inclusion check (§3.2) — fail closed
              ├─ pass ─► delegate: send / approve / IEscrow.open (the escrow protocol)
              └─ fail ─► return (funds never move)
```

| action | on pass | on fail |
| --- | --- | --- |
| `send(token, to, amount, proof)` | transfer `from → to` (ERC-20 `transferFrom`, or ETH `call`) | return: nothing moved |
| `approve(token, spender, amount, proof)` | `approve(spender, amount)` (or the `AuthToken.approveWithAuthorization` path) | return: no approval written |
| `escrow(terms, amount, proof)` | `IEscrow(vault).open(id, terms, payer, amount)` with a `PpoiListCondition` attached, so the hold is list-gated | return: no escrow opened |

The three properties the wrapper carries:

- **It encapsulates the gate logic.** Which lists apply, their `maxAge`, and the
  sender admission rule are read out of the gate registry (`MultiGate`, §4) — not
  out of the wrapped contract. A wrapped contract that has never heard of PPOI
  gets a PPOI policy by pointing at the wrapper.
- **It delegates the escrow.** The `escrow` branch does not hold funds itself: it
  calls `IEscrow.open` on `EscrowVault` with the PPOI condition as the escrow's
  `condition`, so the listing and the settlement are the same protocol object.
- **It is shared across contracts.** One `PpoiFundsWrapper` deployment serves any
  number of callers: it is stateless per call and its configuration is
  `(vault, multiGate, gateIds[])` — so every contract that routes through it
  shares one PPOI policy, and a repoint of the gate is one transaction for all of
  them. (A contract with a *different* policy uses a second wrapper or a
  different `gateId`; the wrapper is a configuration, not a singleton.)

Rules the wrapper keeps:

- **Check before moving.** Nothing is pulled and then returned on the happy
  path; the "return" branch is a no-op for `send`/`approve` (the payer signed
  nothing yet) and an explicit refund only for the pre-funded `escrow` path.
- **Signature-pulled funds**: when the token is an `AuthToken` (e.g.
  `fakeable`/`ResolverStake`), the wrapper accepts the EIP-3009
  `transferWithAuthorization`/`approveWithAuthorization` form so a relayer can
  submit a list-gated transfer from a signer who never pre-approves.
- **The wrapper holds no funds** and has no owner; its config is the gate seam.

---

## 4. The modular funds gating system (R-3)

### 4.1 Mirror of governance, applied to funds

```solidity
struct GateContext {
    address subject;   // the wrapped contract whose funds are being gated
    bytes4  selector;  // the action
    address caller;
    address sender;    // who is asking to be admitted (the admission case)
    address token;
    uint256 amount;
    bytes32 listKey;   // the PPOI list this action is checked against (or 0)
}

interface IFundsGate {
    /// May `caller` move `amount` of `token` through `subject.selector`, and is
    /// `sender` admissible? `proof` is gate-specific (a PPOI non-inclusion
    /// opening, a stake record, a role signature).
    function isAuthorized(bytes32 gateId, GateContext calldata ctx, bytes calldata proof)
        external view returns (bool);
}
```

- **`MultiGate`** — the `MultiBeacon` analogue: `bytes32 gateId → IFundsGate`
  plus a default gate, with **no owner**. Every mutation is gated by an
  `IGovernanceStructure` (reuse `eth/governance` directly): `setGate(gateId,
  gate, proof)` consults the *current* gate's structure (so a `NullGate` id is
  frozen), `registerGate` is one-time and gated by the default structure, exactly
  as `MultiBeacon` does for implementations and structures. Its storage is the
  ERC-7201 namespace `mythdao.gate.v1`
  (`0x5cc0b38441425b57d4125e8c2d9cb085150ecab73aae6c4e04fc76d751fa9a00`).
- **`GatedFunds`** — the opt-in base (like `AttestationGate`): a wrapped contract
  inherits it and calls `_requireGate(gateId, ctx, proof)`. It holds *one*
  `IMultiGate` pointer; with `address(0)` the base is a pass-through (the
  "not gated" deployment). Nothing else about the contract changes, and the set
  of active gates lives in the `MultiGate`, **not in the contract** — so enabling,
  disabling or swapping a gate never touches the wrapped contract's code or
  storage.
- **Two questions, one registry**: `isAuthorized` answers both *"may this action
  move funds"* (the wrapped contract's own gate, e.g. an escrow payout) and
  *"is this sender admissible"* (the admission gate the wrapped contract applies
  to its callers). `ctx.sender` carries the subject of the admission check, so a
  `RoleGate`/`StakeGate`/`PpoiListGate` can answer either.
- **Gates shipped**: `NullGate` (always allow — the pre-gating default),
  `PpoiListGate` (the §3.2 condition as a gate), `OwnedGate` (one owner, for
  bootstrap), `StakeGate` (a stake threshold — the `sc` `GovernanceAuthority`
  shape), `RoleGate`, and `AllowlistGate` (plain membership — the *sender
  admission* default). Each is a small contract; the diverse-implementation rule
  from the guard compartment is the pattern for anyone who wants several.

### 4.2 How an existing permissioned system opts in (no in-protocol change)

A permissioned escrow system keeps its own auth and adds exactly one thing: a
`_requireGate` call at the fund-moving entry (and/or the sender-admission entry),
and an `IMultiGate` pointer set at initialize. Examples, all **opt-in**:

- `LeanProofRegistry.claim()`/`refund()` — gate the payout by a PPOI list, so a
  task can pay only attested-and-innocent authors without the registry learning
  what a list is. Its own `Task`/escrow shape is untouched.
- `markets/Resolver` — a stake-gate or PPOI-gate per round, decided by the
  existing governance structure rather than the resolver's code.
- `corelay/PaymentGate` — gate a session purchase by a list; it already has the
  authority seam and a price in storage.
- `EscrowVault` itself — its `EscrowTerms.condition` can be a gate-backed
  condition, which unifies the R-2 `escrow` branch and R-3: both consult the
  **same** gate registry.

Opt-in means: a repo that does not call `_requireGate` is unaffected, and a repo
that does can still run with `gate == 0` (the pre-gating behaviour). That is the
"independent of the wrapped contract" requirement (R-3).

### 4.3 Non-negotiables carried from the governance plan

1. `MultiGate` has no owner; the structure is the only authority, and the
   structure may never be a bootstrap EOA for an authorization-critical gate
   (a PPOI gate over fund movement is authorization-critical).
2. One gate registry per project, like one beacon per project; gates are per
   `(gateId)` not per contract, so one `PpoiListGate` serves many systems.
3. A gate that reverts is a **no** (fail closed), never a pass; a stale list root
   is a **no**; a missing list is a **no**.
4. The read path is function-first with a slot fallback (`readGate` in
   `escrow/js`, mirroring `readGovernedProxy`), and `deploy check` fails closed
   on a gate-identity change if the deploy spec names one.

---

## 5. Per-repo dispositions

| repo | change | note |
| --- | --- | --- |
| `eth/escrow` (new, `mythdao-gh/escrow`) | the package: `IEscrow`/`EscrowVault`/`IEscrowCondition`, `PpoiListRegistry`/`PpoiListCondition`/`Sha256ListCommitment`, `PpoiFundsWrapper`, `IFundsGate`/`MultiGate`/`GatedFunds`/`NullGate`/`PpoiListGate`/`OwnedGate`/`StakeGate`/`RoleGate`/`AllowlistGate`, conformance suite, `spec/SPEC-escrow-gating.md`, `lib/governance` submodule pin | `governance` reused, not copied; `out/`/`cache/` untracked from day one |
| `mythos` (t-7e8e) | **full migration** to the escrow protocol: escrow state leaves `MythosCore`'s layout for `EscrowVault`; the gas surface becomes forwarders; `escrowStateOf` added; conformance suite green against a wired core | one storage rewrite (sanctioned: it is a `GovernedProxy` core); `MythosLibrary` and peripherals unchanged |
| `eth/attest` | `LeanProofRegistry` opts in to `GatedFunds` (gate on `claim`/`refund`) | its escrow stays in the contract for now; a later repin to `IEscrow` is a separate change |
| `eth/markets` | `Resolver` opts in (gate per round); `ResolverStake` already `AuthToken` | opt-in only |
| `corelay` (t-b371) | `PaymentGate` opts in (gate on `payForGrant`) | its authority seam already exists |
| `eth/blobvernance` | `DataRegistry` stays the *data* registry; no change | the list registry is new, in `escrow` |
| others (prawna, steel-restole, mpmq, refuje, autolift, sphinc-wallet, sc, wallitify) | no change in this plan | listed for a future opt-in pass |

---

## 6. Non-goals

- **Not a shielded pool, not a private list check.** No note commitments, no
  nullifiers, no hidden subject. The PPOI pass is a **non-inclusion proof over
  public data** (decision, v2); PPOI is carried as a list concept, not RAILGUN's
  circuits.
- **Not a PPOI node.** No `ppoi_*` JSON-RPC server, no list-provider scraping;
  the registry takes provider-signed roots.
- **Not an in-protocol list.** No core learns a list key; lists live in
  `MultiGate`/`PpoiListCondition` config.
- **No new authority over fund movement.** A gate never replaces the wrapped
  system's own authorization; it *adds* a check (`_requireGate`), and a `NullGate`
  is the pre-gating behaviour.
- **No fail-open.** A stale root, a missing list, a reverting gate — all `false`.

---

## 7. Link coordination

- **t-7e8e (`mythos`)** — the full migration is §2.3: escrow state moves to the
  shared vault (id = `bytes32(uint256(uint160(peripheral)))`), the gas surface
  becomes forwarders, `escrowStateOf` is added, and the shared conformance suite
  must be green against the wired core. `MythosLibrary` and peripherals are
  unchanged; the layout change is a rewrite of `MythosCore`'s ERC-7201 struct
  (which the governance plan already allows for a `GovernedProxy` core).
- **t-596f (`prawna`), t-0d1d (`steel-restole`), t-b371 (`corelay`), t-02d3
  (`blobvernance`)** — a notice that a new `eth/escrow` repo is coming with the
  `IEscrow` seam, the shared `PpoiFundsWrapper`, and the `MultiGate` registry;
  corelay is the first opt-in candidate (`PaymentGate`), the others are
  unaffected unless they opt in.
- **Coordination order**: publish the interface + conformance suite first (E-1),
  then mythos migrates and confirms (E-2), then the PPOI registry + wrapper
  (P-1, P-2), then the gate and the first adopter (M-1, M-2).

---

## 8. Milestones

| id | milestone | done when |
| --- | --- | --- |
| E-1 | **`eth/escrow` package skeleton** — `IEscrow`, `IEscrowCondition`, `EscrowState`, `EscrowVault` core (ERC-7201 `mythdao.escrow.v1`, slot pinned by a derivation test), native+ERC-20, partial draw/settle/refund, authority seam, `SPEC-escrow-gating.md` | forge tests: open/refund; open/settle-with-condition; partial-draw accounting; deadline; native vs ERC-20 parity; unknown/duplicate ids; reverting condition → refund not block; slot pin; the abstract conformance suite runs green against `EscrowVault` |
| E-2 | **mythos full migration** — escrow state leaves `MythosCore` for the vault; `escrowBudget`/`chargeGas`/`settleGas`/views become forwarders; `escrowStateOf` added; `MythosLibrary` and peripherals unchanged | mythos commit; `MythosCore`'s layout has no escrow fields; the shared conformance suite + mythos's existing 68 forge tests are green against the wired core; no second escrow remains |
| P-1 | **`PpoiListRegistry`** — listKey → root/epoch/provider/updatedAt; provider-signed updates; governance-seam config; `Sha256ListCommitment` (identical construction to blobs', pinned cross-repo vectors); **stale root → fail closed** | forge tests: register/rotate a list; a forged update refused; root verifies against the blobs vector; epoch rules; a root older than `maxAge` makes the check `false` |
| P-2 | **the condition and the shared wrapper** — `PpoiListCondition` (`IEscrowCondition`, non-inclusion only) + `PpoiFundsWrapper` (`send`/`approve`/`escrow`), **one deployment shared across contracts**, gate logic encapsulated in the wrapper, escrow delegated after the check, check-before-move, `AuthToken` signature path | forge tests: pass on a clear subject; refuse on a denied one and leave funds untouched; escrow branch opens a list-gated escrow on the vault; approve branch writes nothing on fail; two different contracts routed through the *same* wrapper share one policy; missing/stale list → fail closed; a forged non-inclusion witness refused |
| M-1 | **the gating system** — `IFundsGate`, `MultiGate` (structure-gated, mirror `MultiBeacon`), `GatedFunds` base, `NullGate`, `PpoiListGate`, `OwnedGate`, `StakeGate`, `RoleGate`, `AllowlistGate`; ERC-7201 `mythdao.gate.v1` slot pinned; `readGate` js helper | forge tests: gate set/register structure-gating incl. frozen after `NullGate`; gate active/inactive independent of the wrapped contract (same bytecode, two deployments); a reverting gate = deny; failing gate leaves funds untouched; `sender` admission answered through the same registry |
| M-2 | **first adopters** — `corelay` `PaymentGate` (gate on `payForGrant`), `markets` `Resolver` gate per round, `attest` `LeanProofRegistry` gate on `claim`/`refund` | each repo's suite green with the gate off (behaviour unchanged) and with a PPOI gate on; `deploy check` fails closed on a named gate-identity change |

---

## 9. Decisions taken in v2 and remaining risks

**Decided (review, 2026-12-28):**

- *PPOI pass for public transfers = a list non-inclusion proof* — the subject and
  the proof are public data, so there is no hidden mode and no attestation route.
  One commitment, one proof shape.
- *A stale list root fails closed* — a `maxAge` per gate; over it the check is
  `false`; the escrow `refund` path is not list-gated so funds are not stuck.
- *`mythos` migrates to the escrow protocol entirely* — the escrow state moves to
  the shared vault; no aliases, no adapter, no second escrow.
- *PPOI is a wrapper too* — a shared `PpoiFundsWrapper` that encapsulates the gate
  logic and delegates the escrow after the check; the wrapped contract uses the
  gate system to decide which senders are admitted; one wrapper serves many
  contracts.

**Still open:**

- **Which list keys are required, and `any` vs `all`.** A gate configures
  `(listKey[], any|all)`; the default should be **all** required lists must pass,
  and an empty list set must be an explicit `NullGate`, never an accidental pass.
- **`maxAge` default.** The registry carries `updatedAt`; the plan leaves the
  default to deploy config. Open: a per-list `maxAge` (a sanctions list wants
  hours; a slow provider's list wants days) vs one global value.
- **Do the adopters keep their own escrow?** v1 keeps them and adds the gate;
  a later, separate repin to `IEscrow`/`EscrowVault` would unify balances — out
  of scope here (avoids a storage rewrite on three live systems). Mythos is the
  exception: it migrates now (E-2).
- **Cost of non-inclusion.** A Merkle non-inclusion opening is `O(log n)` sha256
  hashes; the list size is bounded by the provider's dataset (a sanctions list is
  thousands of entries → ~12–15 hashes). Fine for a per-action check; a batched
  path is additive if a list grows large.
