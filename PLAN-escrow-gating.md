# PLAN: common escrow, a PPOI list condition, and escrow wrappers

Status: **IMPLEMENTED — E-0/E-1/E-2/E-3 and P-1/P-2 landed; all adopters green** · 2026-12-28 · scope: new package `eth/escrow`
(`mythdao-gh/escrow`) + a full `mythos` migration (gas **and** liquidity) +
every adapter migrated

v8 (this revision) drops the term derivation:

**Terms are passed to the destination as a parameter** — the destination contract
does not decode them out of a payload. `migrate` takes `(target, terms,
beneficiary, data, …)` and hands `terms` straight to `target.open(dstId, terms,
beneficiary, amount)`; `data` is only the destination's opaque payload (what the
destination commits to), and `dstId = keccak256(data)`.

v7's decisions still hold: a migration's **source** id is
`keccak256(target, dstId, terms, beneficiary, amount)`; a **wrapper is an escrow
itself** (no kind switch, PPOI not enshrined). v6: the destination escrow id is
`keccak256(data)` and the move supplies `data`. v5: **escrow is the method for
the liquidity pool's moves**; `migrate` targets any `IEscrow`. v4: **each
contract holds its own escrow**. v2: PPOI is a **list non-inclusion proof over
public data**; a **stale list root fails closed**; gating is escrow conditions +
**optional sender allowlists**.

---

## 0. What exists today (measured 2026-12-28)

### 0.1 Escrow / custody surfaces in the link (all migrate — §5)

| where | what | keying | operations |
| --- | --- | --- | --- |
| `mythos/src/MythosCore.sol` §7.1 | **gas escrow** (wrapped-ETH `MythGas`) | `msg.sender` = the peripheral | `escrowBudget(amount, payer)` pulls `transferFrom(payer→core)`; `chargeGas(amount)` = partial draw (`spentOf += amount`); `settleGas()` pays `spent → gasRecipient`, `escrow − spent → payer`; views `escrowOf/spentOf/payerOf/gasRecipient/gasToken` |
| `mythos/src/liquidity/LiquidityPeripheral.sol` | **liquidity pool custody** (ERC-20 reserves) | `token` per pool; `(token, user)` per share balance | `deposit` pulls `transferFrom(user, peripheral, amount)` and mints shares; `withdraw` pays `transfer(user, amount)`; `migrate` moves `transfer(target, amount)` to another instance. Custody is `balanceOf(peripheral)`, accounted by a **virtual ledger** (transparent tree: `reserve[token]`, `totalShares[token]`, `shareBalance[token,user]`) — today the moves are inline, not escrow transitions |
| `eth/attest/src/LeanProofRegistry.sol` | task escrow (native ETH) | `taskId` | `openTask{value}`, `claim` pays `author` when the hub attests + export available, `refund` after `deadline` |
| `eth/markets/src/Resolver.sol` | stake escrow | `(roundId, voter)` | `vote` pulls `transferFrom`, `claim` pays out (escrow + reward) |
| `eth/governance` | escrow-adjacent: `AuthVote` + `AuthToken` EIP-3009 | — | signed, relayed, replay-windowed |

Five shapes, no shared seam: two hold native ETH, three are ERC-20; one is a
*meter* (mythos gas: draw-as-you-go), one is a *pool* (mythos liquidity: custody
+ shares), three are *holds* (all-or-nothing at settlement).

**The liquidity one is a pool, and v5 makes escrow its method** (was: custody
left inline in v4). The depositor's tokens are *custodied by the peripheral* and
their claim is a **share balance** in the virtual ledger (withdraw computes
`shares * reserve / totalShares`; the reserve is the pool's accounting of what
it holds). v5 says: the same `EscrowCore` seam the gas escrow uses also carries
the pool's moves — `deposit` **opens** an escrow, `withdraw` **settles** it,
`migrate` **settles the source escrow and opens a destination escrow in any
`IEscrow` contract** (not only another liquidity instance). The share ledger is
the *amount* derivation (a redemption), the escrow is the *transition*. §2.4 and
§5 spell it out.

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
warning" branch. Funds are not stuck: `withdraw`/`refund` is not list-gated.

### 0.3 The condition precedent (`AttestationGate`, `eth/governance`)

- `AttestationGate` is the *opt-in base* pattern: a contract inherits it and calls
  `_requireAttested`, with the hub address as configuration and `hub == 0` as
  pass-through. v7 goes further: the *logic* is an **`IEscrowCondition`** attached
  to the escrow's terms; the wrapped contract is not given a check hook at all —
  the escrow's own `settle` consults its condition.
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

- **R-1 — one escrow interface, each contract its own escrow.** A Solidity seam
  covers *fund → hold → (draw) → settle-or-refund* for native ETH and ERC-20,
  for the *meter* case (mythos gas), the *pool* case (mythos liquidity — v5
  makes escrow the method for its deposit/withdraw/migrate), and the *hold* case
  (attest, markets). **No shared vault**: the interface is embedded
  (`EscrowCore`), so each contract's escrow state sits in its own ERC-7201 slot
  and its balances are its own. `migrate` may target **any** `IEscrow`.
- **R-2 — a PPOI list condition on an escrow.** `PpoiListCondition` is an
  `IEscrowCondition`: an ordinary escrow whose terms carry it settles only if the
  payer passes a **list non-inclusion proof**; otherwise the funds are returned
  (refund). A wrapper is **an escrow itself** (no kind switch, PPOI not enshrined
  in the protocol), shared across contracts, its ids the same commitment as any
  other escrow's.
- **R-3 — gating by escrow conditions, not a registry.** No gate registry, no
  in-protocol hook. Gating is composition: an **escrow condition** attached to the
  escrow's terms; a wrapped system can require a specific escrow (allowlist its
  address as the sender), or use the optional **sender allowlist** (who may fund
  an escrow). When an escrow is the only legal entry, that escrow is what gets
  allowlisted.
- **R-4 — fail closed, and no EOA authority over anything authorization-critical.**
  A stale list root is `false`; a missing list is `false`; a reverting condition
  is `false`; an allowlist that is unset admits nobody. Config authorities follow
  the governance rule (never a bootstrap EOA).
- **R-5 — coordinated over the pi-link.** The interface and the conformance suite
  are published first; mythos (t-7e8e) migrates and reports its conformance
  commit; adopters migrate one at a time.

---

## 2. The common escrow interface (R-1)

### 2.1 The seam (a mixin, not a vault)

New package `eth/escrow` (`mythdao-gh/escrow`). The interface is what a contract
*embeds*; there is no deployment that holds anyone else's funds.

```solidity
/// One escrow's immutable terms.
struct EscrowTerms {
    address token;       // address(0) = native ETH
    address payee;       // paid on settle (the meter's gas recipient, the hold's author, …)
    address condition;   // IEscrowCondition; address(0) = unconditional release
    uint64  deadline;    // after this, refund is allowed (0 = no deadline)
    bool    partial;     // may the spender draw down in parts (the meter case)
    address spender;     // who may `draw` (address(0) = nobody; the meter's engine)
}

/// Opaque to the escrow — the condition interprets it.
interface IEscrowCondition {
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

/// Embedded by the contract that holds the funds (its own slot, its own balance).
abstract contract EscrowCore {
    /// ERC-7201 slot — the embedder supplies its namespace, so two escrows in
    /// one contract do not collide and a core's slot is pinned by a test.
    // function _escrowSlot() internal pure virtual returns (bytes32);

    function open(bytes32 id, EscrowTerms calldata terms, address payer, uint256 amount)
        external payable returns (bytes32);
    function draw(bytes32 id, uint256 amount) external;          // only terms.spender
    function settle(bytes32 id, bytes calldata proof) external;   // payee if condition, else refund
    function refund(bytes32 id) external;                         // after deadline / nothing drawn
    function escrowState(bytes32 id) external view returns (EscrowState memory);

    /// Optional sender admission (who may fund) — §4.
    function setSenderPolicy(bytes32 id, SenderPolicy calldata policy) external;
}
```

Embedder-supplied slots (ERC-7201, computed and pinned per contract):

| embedder | namespace | slot |
| --- | --- | --- |
| `mythos` gas (in `MythosCore`) | `mythdao.escrow.mythos.core.v1` | `0xdbd607018d85f21522e07290a82efb456e80baa9df3924f6422b68316fe4d000` |
| `mythos` liquidity (in `LiquidityPeripheral`) | `mythdao.escrow.mythos.liquidity.v1` | `0x428f6d7f028f05d47b5cc2db3471f8b1b6fda98e5272f1b377ffa732746c6900` |
| `attest` `LeanProofRegistry` | `mythdao.escrow.attest.leanProofRegistry.v1` | `0x10d8a5a76e5afd162a5c0cc6e298d60cfa200810bd3b4ab9b1f738f9b649c800` |
| `markets` `Resolver` | `mythdao.escrow.markets.resolver.v1` | `0x1f1473ddf4bc47f9c83263f4368f13fb4f8ccd767dfb35c6fbfda2672a168000` |

(`cast index-erc7201 "<namespace>"`, which is
`keccak256(abi.encode(uint256(keccak256(ns)) - 1)) & ~0xff`.)

Design points:

- **id is `bytes32`** — the same convention as `MultiBeacon` ids
  (`keccak256(utf8("<repo>.<Contract>"))`) and `attest` statement ids. A mythos
  peripheral's gas escrow id is `bytes32(uint256(uint160(peripheral)))`; a task's
  is the `taskId`; a stake's is `keccak256(abi.encode(roundId, voter))`. **Where
  a move carries a payload for the destination, the destination id is
  `keccak256(data)` and the move supplies `data` as well as the id** (v6), and a
  migration's **source** id is `keccak256(target, dstId, terms, beneficiary,
  amount)` (v7). `data` is **opaque** — the terms are passed as an explicit
  `EscrowTerms` parameter, not derived from `data` (v8) — so a destination escrow
  cannot be named by an id that does not match the payload that opened it, and
  the source id commits to the whole destination.
- **`spender` + `partial` are a separate role from `payee`** — the *meter* case
  (engine draws per block; settlement sends drawn → `gasRecipient`, remainder →
  payer) shares the seam with a *hold* (all-or-nothing at a deadline).
- **`condition` is an address, not a bool** — the pluggable seam: `address(0)` =
  unconditional; `PpoiListCondition` = list non-inclusion; any other condition
  (stake, role, attestation, time lock) is the same shape.
- **`settle` takes a proof and does both branches** — matches `settleGas()`'s
  one-shot "spent → recipient, remainder → payer" and `claim`/`refund`.
- **Native ETH and ERC-20 are one shape** (`token == address(0)`).
- **Fail-closed**: unknown id → revert `UnknownEscrow`; wrong status →
  `AlreadySettled`; a condition that reverts is `false`, not a bubbled failure.

### 2.2 The escrow is the contract's own

Each embedder keeps its own balances and its own accounting, in its own storage:

- `LeanProofRegistry` holds its task ETH at its own address (as today) and its
  escrow records in its own slot. `openTask{value}` is `open`; `claim` is
  `settle` with the attestation condition; `refund` is `refund`.
- `Resolver` holds the stake token at its own address (as today) and records per
  `(roundId, voter)` in its own slot.
- `mythos` gas: the `MythGas` balance the browser sees as `escrowOf` stays at
  `MythosCore`'s address (it is the core's own escrow); the *state* (amount,
  drawn, payer) moves into the core's own escrow slot.
- `mythos` liquidity: the peripheral holds the tokens (as today) and the escrow
  slot carries the moves — `deposit` opens, `withdraw` settles, `migrate`
  settles the source and opens a destination in **any** `IEscrow` — §2.4.

Nothing is pooled across contracts: `IEscrow` is a **shape** plus an embeddable
`EscrowCore`, not a destination address. An escrow (including a PPOI-conditioned
one) holds its own funds in its own balance and its own slot — there is no
"wrapper holds nothing" carve-out (§3.3).

### 2.3 Why no vault (the v4 decision)

v1–v3 put all escrow state in one `EscrowVault` core. That is removed:

- **A vault is a honey pot.** One address holding every contract's escrow is a
  single contract to audit, a single upgrade (a `GovernedProxy` core) that moves
  everyone's funds, and a single failure that spreads. The governance plan's own
  rule — *one contract on one beacon, the core is a storage rewrite* — points at
  the opposite: each contract improves its own escrow in place.
- **The state is not shared anyway.** Each consumer keys its escrow by its own
  ids (taskId, roundId/voter, peripheral) and its own token. Pooling the *state*
  bought nothing; pooling the *balances* bought a cross-contract risk.
- **The reusable pieces are the interface, the condition contracts, and the
  conformance suite** — those are what `eth/escrow` ships. `EscrowCore` is a
  library-like base (embedded bytecode, per-embedder slot), so a consumer's
  escrow is *its* code and *its* slot.

The conformance suite is therefore a suite over an **interface**, run against
each embedder, not against a reference deployment.

### 2.4 The liquidity pool — escrow is the method (v5)

`LiquidityPeripheral` is a *pool*, and v5 makes **escrow the method for its
moves**: deposits, withdrawals and migrations are `EscrowCore` transitions, the
same seam the gas escrow and the holds use.

| move | escrow transition | amount |
| --- | --- | --- |
| `deposit(token, amount, witness, budget)` | **open** an escrow (`payer` = depositor, `payee` = the pool's reserve, `spender` = 0, `partial` = false, `deadline` = 0) — the funds the depositor put in are an escrow the pool holds | `amount` |
| `withdraw(token, shares, witness, budget)` | **settle** the depositor's escrow to the depositor — the redemption | `shares * reserve / totalShares` |
| `migrate(token, shares, target, dstAccount, …)` | **settle** the source escrow and **open** a destination escrow in `target` | the redeemed amount (source) / the migrated amount (destination) |

So the pool is *its own escrow holder* (v4's "each contract holds its own
escrow"): the peripheral holds the tokens in its own balance and its own escrow
slot (`mythdao.escrow.mythos.liquidity.v1`), and the transparent ledger supplies
the **amount** (share math) while the escrow supplies the **transition** —
`reserve[token]`, `totalShares[token]`, `shareBalance[token,user]` stay the
ledger of *who is owed what*, and the escrow's `amount`/`drawn`/`status` is the
*transition* record.

**`migrate` targets any escrow contract.** In v4 it was implicitly another
`LiquidityPeripheral` instance (`transfer(target, amount)` where `target` was
"another instance of the same contract"). In v5 the destination is **any
`IEscrow`**: a liquidity pool, a hold (an escrow a downstream system owns), a
PPOI-conditioned escrow. `migrate` settles the source escrow for the redeeming
amount and then **opens a destination escrow in `target`**; the single
requirement on the destination is that it answers `IEscrow`; nothing about it
needs to be a liquidity instance.

**The source id is a commitment over the destination (v7).** A migration's
*source* escrow id (the one the VM / ledger records) is
`keccak256(target, dstId, terms, beneficiary, amount)` — **not** `dstId`. The
destination escrow id is `dstId = keccak256(data)` (§2.1 rule). So the source id
commits to the whole destination description (which contract, which destination
escrow, what terms, who benefits, how much), while the destination id commits to
the destination's own payload (the opaque `data`).

**Terms are passed to the destination as a parameter (v8).** The destination
contract does **not** decode the terms out of anything: `terms` is an explicit
`EscrowTerms` argument handed straight to `target.open`. `data` is the
destination's opaque payload and *only* that — it is what `dstId` commits to.

```solidity
// liquidity: migrate a position into ANY escrow contract
// (sketch — the existing entry point keeps its args and gains the destination params)
function migrate(
    address token, uint256 shares,
    IEscrow target,
    EscrowTerms calldata terms,   // passed through as-is (v8)
    address beneficiary,          // passed through as-is (v8)
    bytes calldata data,          // opaque; only dstId = keccak256(data) commits to it
    ...
) external
//  amount  = shares * reserve / totalShares              (the ledger's redemption)
//  dstId   = keccak256(data)                              (the destination escrow id)
//  srcId   = keccak256(target, dstId, terms, beneficiary, amount)   (the VM/ledger source id)
//  target.open(dstId, terms, beneficiary, amount)         (a plain escrow; terms as given)
```

`data` is opaque to the escrow protocol: it is the destination's own payload and
nothing derives terms from it. `terms` and `beneficiary` are passed as parameters
and handed to the destination unchanged, so a foreign destination's own
conventions (what a term means for it) never need to be modelled by the source.
Neither id is chosen by the caller: `dstId` is the commitment to `data`, and
`srcId` commits to `(target, dstId, terms, beneficiary, amount)`, so the same
destination description always names the same escrows and two different
descriptions can never collide onto one. `migrate` computes both, passes
`dstId`/`terms`/`beneficiary` to the destination, and records `srcId` (the VM's
source of truth) on the source side.

**Unchanged for the depositor**: the entry points (`deposit`, `withdraw`,
`migrate`, the `Resume` forms) keep their names and signatures; the DSL blocks
stay the computation; the budget/gas path is the gas escrow (§2.3 of v1, now
`EscrowCore`). **What changes**: the move is an escrow transition (escrowed
state + a `settle`/`open` pair) rather than inline `transferFrom`/`transfer`,
and the liquidity slot carries it.

**Sender admission**: the pool's `deposit` uses the same optional allowlist
(§4), so a PPOI-conditioned escrow can be the only legal depositor.

---

## 3. The PPOI list condition (R-2)

### 3.1 Lists are data, not a circuit

A PPOI observation for us is a **list**, keyed by a `listKey`:

- **`PpoiListRegistry`** (namespace `mythdao.ppoi.v1`, slot
  `keccak256(abi.encode(uint256(keccak256("mythdao.ppoi.v1")) - 1)) & ~0xff`
  = `0x28b16008deca2c6158160f1cddb2a154e16ac832146c454abbd272a49b4ad900`):
  `listKey → ListState { bytes32 root; uint64 epoch; address provider; uint64
  updatedAt; bool exists; }`.
- **Who may update a list**: a **provider signature** (EIP-712 over `(listKey,
  root, epoch, chainId)` by a declared provider address, `SignatureChecker`-
  uniform so a provider can be an EOA or a smart account). Config behind the
  `IGovernanceAuthority` seam (R-4).
- **The commitment** is a `sha256` balanced Merkle tree — the *same* construction
  as `blobs/src/MerkleCommitment.sol` (leaf `sha256(0x00‖leaf)`, node
  `sha256(0x01‖l‖r)`, split `2^⌊log2(n−1)⌋`, no promotion). Implemented in
  `escrow` (`Sha256ListCommitment`), pinned against blobs' test vectors.
- **Non-inclusion is the only check**: `verifyOpening(root, index, leaf,
  opening)` proves the subject's leaf is **not** in the root.

### 3.2 The verifier (`PpoiListCondition`, an `IEscrowCondition`)

`PpoiListCondition.isSatisfied(escrowId, proof)` decodes
`abi.encode(address subject, bytes32 listKey, uint256 index, bytes32 leaf, bytes
opening)`; it reads the registry for `listKey`, and:

1. **fails closed** if the list is absent or the root is **stale**
   (`block.timestamp − updatedAt > maxAge`) → `false`;
2. verifies `leaf == sha256(0x00‖subject)` is **not** in `root` → pass;
3. a proof that names a different `subject` → `false`.

`maxAge` is per-list config; a stale root blocks (v2 decision). `refund` /
`withdraw` are not list-gated, so funds are never stuck.

### 3.3 The wrapper is an escrow itself (v7)

A wrapper is **not a special kind of contract with a switch on what it does**. A
wrapper **is an escrow** (`EscrowCore` + the same `IEscrow` interface as every
other escrow), with a **condition** attached; its IDs use the same rule as every
other escrow: `keccak256(target, dstId, terms, beneficiary, ...)`.

That is the v7 correction to v5/v6: the earlier wording spoke of a "wrapper that
only accepts a funded action" with its own `send`/`approve`/`escrow` verbs,
which would enshrine PPOI (and the wrapper shape) as a second protocol level.
Instead:

- **An escrow IS the gate.** `PpoiListCondition` (or any other
  `IEscrowCondition`) is a contract attached to an ordinary escrow's `terms`.
  There is no `escrowOnBehalf` verb and no "switch on kind": the escrow protocol
  has one shape — `open` / `draw` / `settle` / `refund` — and a wrapper is just a
  concrete escrow whose condition is a PPOI list check.
- **A wrapper's own IDs are the same commitment.** A PPOI escrow (the "wrapper"
  contract a caller points at) is opened at an id `keccak256(target, dstId,
  terms, beneficiary, ...)` — the same commitment as a `migrate` source id — so a
  migration into it and a direct `open` on it name the same escrow.
- **PPOI is not enshrined in the wrapper system.** `PpoiListCondition` and
  `PpoiListRegistry` are one condition implementation in the package; the escrow
  system has no PPOI type, no PPOI branch, and no knowledge that a list exists.
  Any other condition (a stake, a role, an attestation, a time lock) is the same
  kind of object.
- **Shared across contracts.** One `PpoiListCondition` deployment (list keys,
  `maxAge`) can be attached to any escrow's terms by any contract, and the escrow
  itself can be shared: a single `PpoiEscrow` contract (an escrow whose
  condition is the PPOI check) holds its own funds in its own slot, and any
  number of downstream contracts can require "this escrow's condition passed"
  by allowlisting that escrow's address as the sender (or by accepting the id
  the escrow returns).

What a caller does, in the one escrow shape:

```text
payer ──► escrow.open(id, terms{…, condition: PpoiListCondition}, payer, amount)
          escrow.settle(id, proof)      // the condition is consulted here
              ├─ pass ─► payee is paid (the "send"/"approve" outcome)
              └─ fail ─► payer is refunded (the "return them" outcome)
```

| what a caller wants | how it is expressed in the one escrow shape |
| --- | --- |
| "send to X only if PPOI passes, else return" | `terms = {token, payee: X, condition: PpoiListCondition, deadline, partial: false, spender: 0}`; `settle(id, proof)` pays `X` on a pass and refunds the payer on a fail |
| "approve X only if PPOI passes, else return" | the same escrow with the approval as the settle effect (the payee/spender is the approval target) |
| "escrow into another contract only if PPOI passes" | the destination's escrow carries the condition in its own terms — the migration passes `terms` to the destination as a parameter (v8) and its `srcId` commits to the destination (`keccak256(target, dstId, terms, beneficiary, amount)`); the destination escrow settles by the same condition |
| "shared across contracts" | one `PpoiListCondition` (or one `PpoiEscrow`) deployment attached by many; the downstream contract's only knowledge is the allowlist entry (its address) or the escrow id |

Properties:

- **It encapsulates the check logic.** Which lists apply, their `maxAge`, and the
  proof decoding are the condition's; a wrapped contract that has never heard of
  PPOI gets a PPOI policy by attaching the condition (or allowlisting the escrow
  that carries it).
- **It is shared.** One condition deployment serves any number of escrows; one
  escrow contract can hold funds for any number of contracts.
- **Signature-pulled funds**: when the token is an `AuthToken` (e.g.
  `fakeable`/`ResolverStake`), the escrow accepts the EIP-3009
  `transferWithAuthorization`/`approveWithAuthorization` form.
- **The escrow holds the funds**, in its own balance and its own slot — no
  vault, and no "wrapper holds nothing" carve-out.

---

## 4. Sender allowlists (the admission mechanism)

The only sender-admission mechanism is an **optional allowlist on the escrow**:

```solidity
struct SenderPolicy {
    bool   enforce;      // false = anybody may fund; true = only listed senders
    bytes32 root;        // committed root of the allowed senders (0 = none)
}
```

- **Who may fund an escrow** is checked in `EscrowCore.open`: when
  `SenderPolicy.enforce` is true, the funding sender must be in the allowlist (a
  plain `address[]` for small sets or a `verifyOpening` membership for a
  committed root). `enforce` on + unset allowlist = **nobody** may fund (fail
  closed, R-4).
- **An escrow is what gets allowlisted.** When a PPOI-conditioned escrow is the
  only legal entry, the wrapped contract puts **that escrow's address** on the
  allowlist; the wrapped contract then only sees "sender must be allowlisted" and
  never learns a list. That is how a permissioned escrow system gets guarded by a
  PPOI list without the list entering the protocol.
- **The liquidity pool uses the same field**: `deposit` checks the peripheral's
  allowlist when `enforce` is on, so the only way to deposit can be through the
  PPOI-conditioned escrow. (This is the liquidity migration — §2.4, §5.)
- **No separate gate objects**: a stake or role policy is another
  `IEscrowCondition` or another allowlist; an un-gated escrow is
  `enforce = false`.

---

## 5. Migration: everything, with no adapter left behind

Every escrow/custody adapter moves to the shared seam. Each keeps its own
*identity keying* (a task id, a round id, a peripheral address) and its **own
balances and own slot** (v4: no vault); the shared part is the interface shape,
the conditions, and the conformance suite.

| consumer | escrow id | how it migrates |
| --- | --- | --- |
| `mythos` (`MythosCore` gas escrow) | `bytes32(uint256(uint160(peripheral)))` | **full migration**: escrow state leaves `MythosCore`'s `Layout` for the core's own escrow slot (§2.1 table); `escrowBudget`/`chargeGas`/`settleGas`/views become forwarders to `EscrowCore.open`/`draw`/`settle`/`escrowState`; `MythosLibrary` and peripherals unchanged; `escrowStateOf` added |
| `mythos` (liquidity pool) | per-pool (`token`), per-user share claim; migration source id `keccak256(target, dstId, terms, beneficiary, amount)`, destination id `keccak256(data)` (terms passed as a parameter, not derived) | **escrow is the method** (§2.4): `deposit` = **open**, `withdraw` = **settle**, `migrate` = **settle the source escrow and open a destination escrow in any `IEscrow`** (not only another liquidity instance); the transparent ledger supplies the amount, the escrow the transition; the peripheral's own slot (`mythdao.escrow.mythos.liquidity.v1`); sender allowlist on `deposit` (a PPOI-conditioned escrow can be the only legal depositor) |
| `attest` (`LeanProofRegistry`) | the `taskId` | `openTask` → `EscrowCore.open(taskId, {token: 0, payee: author, condition: the existing attestation condition, deadline, partial: false, spender: 0}, msg.sender, msg.value)`; `claim` → `settle(taskId, proof)`; `refund` → `refund(taskId)`; `taskOf` reads `escrowState` |
| `markets` (`Resolver` stake escrow) | `keccak256(abi.encode(roundId, voter))` | `vote` → `open(id, {token: stakeToken, payee: voter, condition: 0, deadline: roundEnd, partial: false, spender: 0}, voter, stake)`; `claimTo` → `settle(id, "")`; `escrowOf` reads the state |
| `escrow` itself | — | ships `IEscrow`, `EscrowCore`, `IEscrowCondition`, `SenderPolicy`, the conformance suite, and the PPOI pieces — **no vault** |

**What does not change**: the callers' ABI names (`escrowBudget`, `chargeGas`,
`settleGas`, `openTask`/`claim`/`refund`, `vote`/`claimTo`, `deposit`/`withdraw`/
`migrate`) stay as forwarders/unchanged entry points, so the engine, peripherals,
dApp and tests keep calling what they call today. `MythosCore` and the other
cores are `GovernedProxy` cores, so the layout change is the sanctioned storage
rewrite; `out/`/`cache/` stays untracked.

**Conformance.** The shared suite (`eth/escrow/test/Conformance.t.sol`, an
abstract contract) runs against every embedder over the same scenarios: open/
refund, open/settle-with-condition, partial draws (`drawn ≤ amount`, `settle`
pays only the remainder), deadline ordering, unknown/duplicate ids, native vs
ERC-20 parity, a reverting condition → refund not block, the meter's
`charge`-then-`settle` sequence, an allowlisted sender only, and (for the pool)
the custody invariants. It is a suite over an interface, run against each
embedder — there is no reference deployment to point it at.

---

## 6. Per-repo dispositions

| repo | change | note |
| --- | --- | --- |
| `eth/escrow` (new, `mythdao-gh/escrow`) | the package: `IEscrow`, `EscrowCore` (embeddable, per-embedder slot), `IEscrowCondition`, `EscrowTerms`, `EscrowState`, `SenderPolicy`, `PpoiListRegistry`/`PpoiListCondition`/`Sha256ListCommitment`, `PpoiEscrow` (an ordinary escrow whose condition is `PpoiListCondition`), conformance suite, `spec/SPEC-escrow-gating.md`, `lib/governance` submodule pin | **no vault**; `governance` reused, not copied; `out/`/`cache/` untracked from day one |
| `mythos` (t-7e8e) | **both surfaces migrate**: gas escrow state → the core's own escrow slot (gas surface as forwarders, `escrowStateOf`); liquidity pool: **escrow is the method** — `deposit` opens, `withdraw` settles, `migrate` settles the source and opens a destination in **any `IEscrow`**; sender allowlist on `deposit` | two namespaces (`mythdao.escrow.mythos.core.v1`, `mythdao.escrow.mythos.liquidity.v1`); `MythosLibrary` and peripherals unchanged; conformance green for both |
| `eth/attest` | `LeanProofRegistry` **migrates** (taskId-keyed, own slot; the existing attestation check becomes the escrow condition) | `claim`/`refund` become `settle`/`refund` forwarders |
| `eth/markets` | `Resolver` stake escrow **migrates** (`keccak256(roundId, voter)`, own slot); `ResolverStake` already `AuthToken` | `vote`/`claimTo` become forwarders |
| `corelay` (t-b371) | `PaymentGate` is *not* an escrow — a session grant, not a hold; unaffected | no escrow to migrate |
| `eth/blobvernance` | `DataRegistry` stays the *data* registry; no change | the list registry is new, in `escrow` |
| others (prawna, steel-restole, mpmq, refuje, autolift, sphinc-wallet, sc, wallitify) | no change in this plan | listed for a future pass |

---

## 7. Non-goals

- **Not a shared vault.** No `EscrowVault` holding several contracts' funds. Each
  contract holds its own escrow in its own slot (§2.3).
- **Not a shielded pool, not a private list check.** No note commitments, no
  nullifiers, no hidden subject. The PPOI pass is a **non-inclusion proof over
  public data**; PPOI is carried as a list concept, not RAILGUN's circuits.
- **Not a gate registry.** No `MultiGate`, no `IFundsGate`, no `GatedFunds`
  base, no gate ids. Gating is escrow conditions + optional sender allowlists.
- **Not a PPOI node.** No `ppoi_*` JSON-RPC server, no list-provider scraping.
- **Not an in-protocol list.** No core learns a list key; lists live in the
  condition config.
- **No fail-open.** Stale root, missing list, reverting condition, unset enforced
  allowlist — all `false`.
- **Not a wrapper kind system.** A wrapper is an escrow; there is no
  `send`/`approve`/`escrow` switch, no `escrowOnBehalf`, and PPOI is not part of
  the escrow protocol (v7).

---

## 8. Link coordination

- **t-7e8e (`mythos`)** — the migration covers **both** surfaces: the gas escrow
  (state → the core's own escrow slot; gas surface as forwarders;
  `escrowStateOf`) and the liquidity pool (**escrow is the method**: `deposit`
  opens, `withdraw` settles, `migrate` settles the source and opens a
  destination in **any `IEscrow`**, not just another liquidity instance; the
  transparent ledger supplies the amount; sender allowlist on `deposit`).
  `MythosLibrary` and peripherals unchanged; the two escrow slots are in §2.1.
- **t-596f (`prawna`), t-0d1d (`steel-restole`), t-b371 (`corelay`), t-02d3
  (`blobvernance`)** — a notice that a new `eth/escrow` repo is coming with the
  `IEscrow` seam (embeddable, per-contract slot — no vault), the
  `PpoiListCondition` / shared `PpoiEscrow`, and the sender allowlist; the eth/* consumers (`attest`,
  `markets`) migrate in this plan; corelay's `PaymentGate` is not an escrow so
  it is unaffected.
- **Coordination order**: publish the interface + conformance suite (E-0), then
  mythos body of work (E-1 gas, E-2 liquidity), then attest + markets (E-3), then
  the PPOI registry and the shared `PpoiEscrow` (P-1, P-2). `IEscrow`'s interface has
  to be final at E-0 because a liquidity `migrate` may target *any* `IEscrow`
  contract (a foreign one), so the destination shape is a cross-repo contract.

---

## 9. Milestones

| id | milestone | done when |
| --- | --- | --- |
| E-0 | **`eth/escrow` package skeleton** — `IEscrow`, `EscrowCore` (embeddable, per-embedder slot), `IEscrowCondition`, `EscrowTerms`, `EscrowState`, `SenderPolicy`, native+ERC-20, partial draw/settle/refund, sender allowlist enforcement, authority seam, `SPEC-escrow-gating.md` | forge tests: open/refund; open/settle-with-condition; partial-draw accounting; deadline; native vs ERC-20 parity; unknown/duplicate ids; reverting condition → refund not block; enforced allowlist admits only listed senders, unset enforced allowlist admits nobody; per-embedder slot pin; the conformance suite green against a mock embedder |
| E-1 | **mythos gas migration** — escrow state leaves `MythosCore` for the core's own escrow slot; `escrowBudget`/`chargeGas`/`settleGas`/views become forwarders; `escrowStateOf`; `MythosLibrary` and peripherals unchanged | mythos commit; no escrow fields in `MythosCore`'s layout; conformance suite + mythos's existing 68 forge tests green against the wired core; no second escrow remains |
| E-2 | **mythos liquidity migration** — escrow is the method for the pool: `deposit` opens, `withdraw` settles, `migrate` settles the source and opens a destination in **any `IEscrow`**; terms and beneficiary passed as parameters, `data` opaque, destination id `keccak256(data)`, **source id `keccak256(target, dstId, terms, beneficiary, amount)`**; the ledger supplies the amount; sender allowlist enforced in `deposit` | mythos commit; `deposit` refuses a non-allowlisted sender when enforced; a migration into a *non-liquidity* `IEscrow` lands and its shares/amount are right; both ids are the commitment and a mismatched id is impossible; custody ≥ reserve, shares sum, release ≤ reserve asserted; existing liquidity tests green |
| E-3 | **attest + markets migration** — `LeanProofRegistry` task escrow and `Resolver` stake escrow each to their own slot (their checks become escrow conditions; `claim`/`refund`/`vote`/`claimTo` become forwarders) | both repos' suites green; conformance suite green for both; `taskOf`/`escrowOf` read their own state |
| P-1 | **`PpoiListRegistry`** — listKey → root/epoch/provider/updatedAt; provider-signed updates; governance-seam config; `Sha256ListCommitment` (identical construction to blobs', pinned cross-repo vectors); **stale root → fail closed** | forge tests: register/rotate; forged update refused; root verifies against the blobs vector; epoch rules; root older than `maxAge` → check `false` |
| P-2 | **the condition and the shared PpoiEscrow** — `PpoiListCondition` (non-inclusion only) + `PpoiEscrow` (an ordinary escrow — `open`/`draw`/`settle`/`refund`, no kind switch, PPOI not in the protocol), **one deployment shared across contracts**, check logic in the condition, ids `keccak256(target, dstId, terms, beneficiary, …)`, `AuthToken` signature path | forge tests: pass on a clear subject; refuse on a denied one and leave funds untouched; settle-to-payee on a pass and refund on a fail; the same commitment names the same escrow and a different payload does not; two different contracts routed through the *same* PpoiEscrow share one policy; missing/stale list → fail closed; forged non-inclusion witness refused |

---

## 10. Decisions taken in v2/v3/v4/v5/v6 and remaining risks

**Decided (review, 2026-12-28):**

- *PPOI pass for public transfers = a list non-inclusion proof* — public data, no
  hidden mode, no attestation route.
- *A stale list root fails closed* — a `maxAge`; over it the check is `false`;
  `refund`/`withdraw` is not list-gated so funds are not stuck.
- *`mythos` migrates to the escrow protocol entirely* — both surfaces: the gas
  escrow (state → its own escrow slot) and the liquidity pool (its own escrow by
  nature; gains the sender allowlist).
- *PPOI is an escrow condition* — `PpoiListCondition` is one `IEscrowCondition`;
  the "wrapper" is an ordinary escrow (`PpoiEscrow`) whose terms carry it, shared
  across contracts, holding its own funds. No kind switch, no PPOI in the escrow
  system itself (v7).
- *The gate system is removed* — no registry, no hook, no gate ids. Gating is
  **escrow conditions** (composition) + **optional sender allowlists**; an escrow
  is the allowlisted entry when it is the only legal path.
- *Everything migrates* — mythos gas, mythos liquidity, `attest`'s
  `LeanProofRegistry`, `markets`' `Resolver` stake escrow.
- *Each contract holds its own escrow* (v4) — no shared vault; `IEscrow` is an
  embeddable seam with a per-contract ERC-7201 slot; the reusable part is the
  interface, the condition contracts, and the conformance suite.
- *Escrow is the method for the liquidity pool's moves* (v5) — `deposit` opens,
  `withdraw` settles, `migrate` settles the source and opens a destination in
  **any `IEscrow`** (not only another liquidity instance); the transparent ledger
  supplies the amount, the escrow the transition.
- *A destination is named by its data* (v6) — the destination escrow id is
  `keccak256(data)` and the move supplies `data` as well as the id.
- *A migration source id commits to the destination* (v7) —
  `keccak256(target, dstId, terms, beneficiary, amount)`; the destination id stays
  `keccak256(data)`.
- *A wrapper is an escrow itself* (v7) — no kind switch; `PpoiListCondition` on an
  ordinary escrow; ids use the same commitment; it holds its own funds.
- *Terms are passed, not derived* (v8) — the destination contract takes `terms`
  (and `beneficiary`) as parameters; `data` is opaque and only `dstId =
  keccak256(data)` commits to it.

**Still open:**

- **Which list keys are required, and `any` vs `all`.** A `PpoiListCondition` configures
  `(listKey[], any|all)`; the default should be **all** required lists must pass,
  and an empty list set must be an explicit no-check condition, never an accidental
  pass.
- **`maxAge` default.** Per-list `maxAge` vs one global value.
- **Allowlist representation.** `address[]` (small) vs a committed root
  (`verifyOpening` membership, large) — the plan allows both; the default for a
  PPOI-conditioned-escrow entry is a one-entry list.
- **Migrate's destination terms.** v6 answers *who names the destination id*
  (`keccak256(data)`), v7 *what the source id commits to*
  (`keccak256(target, dstId, terms, beneficiary, amount)`), and v8 *where the
  terms come from* (passed as a parameter — the destination derives nothing).
  Still open: that a `condition` the destination attaches (e.g. a PPOI condition)
  must not break the migration's settle.
- **Pool ledger vs escrow record.** v5 keeps the transparent ledger as the
  *amount* derivation (`shares * reserve / totalShares`) and the escrow as the
  *transition*. Confirm the share claim itself stays a ledger entry (with the
  escrow recording the deposit) rather than one escrow record per share
  redemption.
- **Resolver's per-voter keying** — `keccak256(roundId, voter)` is 2-D; the id is
  `bytes32`, so the migration composes the two (fine), but the `escrowOf` view
  must keep its ABI.
- **Cost of non-inclusion.** A Merkle non-inclusion opening is `O(log n)` sha256
  hashes (~12–15 for a sanctions list). Fine per action; a batched path is
  additive.

---

## 11. Implementation log

- **E-0 ✅ landed** — `mythdao-gh/escrow` created, `eth/escrow`:
  `src/escrow/IEscrow.sol` (`IEscrow`, `IEscrowCondition`, `EscrowTerms`,
  `EscrowState`, `SenderPolicy`), `src/escrow/EscrowCore.sol` (embeddable,
  per-embedder ERC-7201 namespace, native+ERC-20, partial draw, sender allowlist,
  the shared sha256 balanced verifier), `src/escrow/PpoiEscrow.sol` (an ordinary
  escrow whose condition is PPOI), `src/ppoi/PpoiListRegistry.sol` (provider-signed
  lists, governance-seam config), `src/ppoi/Sha256ListCommitment.sol` (identical
  to blobs' `MerkleCommitment`; membership + sorted non-inclusion),
  `src/ppoi/PpoiListCondition.sol` (non-inclusion only, stale/missing → fail
  closed), `test/Conformance.sol` + `test/EscrowCore.t.sol` (14), `test/Ppoi.t.sol`
  (10), `test/Sha256ListCommitment.t.sol` (5); `spec/SPEC-escrow-gating.md`,
  `README.md`; `lib/governance` pinned `1410593`, `lib/forge-std` pinned
  `bd8c870`. **29 forge tests green.** NOTE: `EscrowCore` settled details found
  during adoption: no broad `receive()` (so a contract embedding it keeps its
  own plain-address type), `_open`/`_settle`/`_refund`/`_escrowState` are
  `internal` for embedders, settling to the contract itself is a no-op, and
  `_open` takes `memory` terms.
- **E-3 (attest) ✅ landed** — `attest` @ `be9a10c`: `LeanProofRegistry` is an
  `EscrowCore` in its own slot (`mythdao.escrow.attest.leanProofRegistry.v1`,
  pinned); `openTask` opens (id = taskId, payee = author, condition = the
  contract's own `isSatisfied` attestation check); `claim` → `_settle`;
  `refundTask` → `_refund` (renamed from `refund` — the base owns `refund`);
  `taskOf` keeps the pinned data, `escrowState(taskId)` the funds/lifecycle.
  **34 forge tests green** (15 LeanProofRegistry + 19 others). `lib/escrow`
  pinned at the then-HEAD.
- **E-3 (markets) ✅ landed** — `markets` @ `fcf5801`: `Resolver` is an
  `EscrowCore` in its own slot (`mythdao.escrow.markets.resolver.v1`, pinned);
  `vote`/`voteBySig` open a stake escrow (id = `keccak256(abi.encode(rid, voter,
  seq))`, token = stakeToken, payee = the resolver); re-vote settles the old
  escrow and opens a fresh one; `_claim` settles the stake escrow then pays the
  computed `stake ± slash ± reward` to `to`. **56 forge tests green** (55 +
  the slot pin). `lib/escrow` pinned at `714d34e`.
- **E-1 (mythos gas) ✅ landed** — `mythos` @ `71a6ee1` (`9804e42` E-1, `987d82c`
  E-2, `71a6ee1` foundry.lock pin). `MythosCore` is an `EscrowCore` in its slot
  `mythdao.escrow.mythos.core.v1` (`0xdbd60701…d000`, pinned + recomputed in
  test); escrow state leaves `CoreLayout`; `escrowBudget` → `_open` (token =
  gasToken, payee = gasRecipient, partialDraw = true, spender = this, condition
  = this — the meter's settle refunds the undrawn remainder), `chargeGas` →
  `this.draw`, `settleGas` → `_settle` (idempotent), `escrowStateOf` added,
  `escrowOf/spentOf/payerOf` read `EscrowState`. **One-shot escrow vs repeated
  runs**: ids `gasEscrowId(peripheral, seq)` (seq 0 = `bytes32(uint160(peripheral))`
  per §2.1; seq > 0 = `keccak256(peripheral, seq)`), `currentGasEscrowOf` added.
  **Squatting guard** (a real find: a public `open` with a predictable id means a
  stranger could pre-open the id and capture the budget) — `escrowBudget` refuses
  an id whose terms are not the canonical gas terms and skips to the next seq
  (a top-up keeps existing terms). `MythosLibrary` and peripherals untouched.
  The shared conformance list (14) runs against the core's slot in
  `test/GasEscrowConformance.t.sol`; **96 forge tests** (was 68; +20 gas, +8 liquidity).
- **E-2 (mythos liquidity) ✅ landed** — same commit: `LiquidityPeripheral` is an
  `EscrowCore` in `mythdao.escrow.mythos.liquidity.v1` (`0x428f6d7f…6900`,
  pinned). **deposit = open** (id `keccak256("mythos.liquidity.deposit", this,
  token, user, seq)`, payee = this, partialDraw + spender = this; the sender
  allowlist is enforced in `_open`, tested enforced+unset rejects and an
  allowlisted user passes). **withdraw = the redemption draw** from the deposit
  escrow (the ledger supplies `shares*reserve/totalShares`, the escrow the
  transition; the push is a no-op since payee = this, then the depositor is
  paid). **migrate(token, shares, target, terms, beneficiary, data, …)** → **any
  `IEscrow`**: `dstId = keccak256(data)`, terms + beneficiary passed through
  unchanged, `srcId = keccak256(abi.encode(target, dstId, terms, beneficiary,
  amount))` recorded in `lastMigrationSourceId[token][user]` + the event,
  `target.open(dstId, terms, beneficiary, amount)`; liquidity destination →
  block 2 (both ledgers), foreign `IEscrow` → block 1 (withdraw body). Inline
  transfers removed from B0/B1/B2. 8 liquidity-escrow tests incl. a **foreign**
  `IEscrow` migration and the custody invariants (custody ≥ reserve, release ≤
  reserve, and — closed in `mythos` @ `32c78ad` — **sum(shares) == totalShares**,
  pinned through the exact ledger roots after the deposit and after a
  redemption; test-only change, 96 forge still green).
- **P-1 / P-2 ✅ landed** (in E-0): the registry, the commitment, the condition
  and `PpoiEscrow` are in the package and tested (10 tests: list publish,
  provider signature, forged update refused, pass for a clear subject, refuse a
  flagged subject, stale root fail closed, missing list fail closed, escrow
  settles on pass, refunds on fail, sender allowlist).

## 12. Review notes on the mythos landing (t-7e8e)

Verified: `mythos` @ `71a6ee1`, `lib/escrow` pinned `714d34e`, **96 forge tests
green**, both slots pinned by tests, the shared conformance list running against
the gas-escrow slot, `migrate` into a **foreign** `IEscrow` landing with the
caller's terms/beneficiary, and the migration ids matching v6/v7 exactly
(`dstId = keccak256(data)`, `srcId = keccak256(abi.encode(target, dstId, terms,
beneficiary, amount))`).

**Accepted as-is** (their open question about the deposit/withdraw shape): the
v8 plan's table says `withdraw` = *settle*, and their implementation instead
**draws** the redemption out of the deposit escrow (payee = the peripheral, so
the push is a no-op) and then pays the depositor. That is equivalent in effect
and keeps the meter primitive (`draw` + `spender`) as the redemption mechanism;
the alternative (one escrow per redemption whose payee is the depositor and whose
settle is the redemption) would need a fresh escrow per withdraw and no ledger
amount anyway. **No change requested** — noted here so the plan's wording and the
implementation are not read as a discrepancy later.

Two things worth carrying forward:

- **The squatting guard is the general lesson for a public `open`.** `open` is
  public (the payer is an argument, not a gate) and escrow ids are predictable
  (`bytes32(uint160(peripheral))`, `keccak256(roundId, voter)`). Any embedder
  whose id derivation is reusable must refuse an id whose terms are not its own
  and skip past it — mythos does this in `escrowBudget`. The escrow package
  could carry the helper (`_openOwnTerms`) if a third embedder needs it.
- **The `condition = the core itself` for the meter** (the always-false settle
  branch refunds the undrawn remainder) is `MythosCore` implementing
  `IEscrowCondition.isSatisfied` (pure false) rather than a separate contract —
  fine, and the same shape `attest`'s `LeanProofRegistry` uses for its own
  attestation condition.
