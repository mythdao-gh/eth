# PLAN: governance — signed votes, elected committees, and beacon-proxy cores

Status: **plan, awaiting review** · 2026-12-27 · scope: `eth` superproject +
`eth-utils` (new package) + every repo in the pi-link

Three changes to the futarchy/governance system, one architecture:

1. **Voting is signed and sent.** A vote is an EIP-712 authorization verified
   with `SignatureChecker` and consumed by a `submit…` transaction — so any
   relayer, committee, or the voter's own wallet can send it, and EOAs, smart
   accounts (ERC-1271), WOTS+C accounts and floret accounts vote identically.
   A passed futarchy decision *sends transactions*: its payload is a batch of
   calls executed atomically through an executor.
2. **Futarchy elects committees that also sign and send transactions.** A
   `Committee` is a weighted signer set (members + weights + threshold) whose
   members sign a tx envelope and a relayer sends it. The futarchy decides the
   roster and the weights (a passed decision calls `setRoster`).
3. **A governance proxy system.** Every contract that is not a pure utility
   (like the `Batcher`) is a **beacon proxy** around a **permissionless core**:
   cores have no owner and no admin in code; the beacon is either
   **permissionless** (immutable — nobody can ever upgrade) or **permissioned**
   (owner-gated `upgradeTo`, where the owner is itself a governance object: a
   futarchy executor or a committee, never a bare key except during bootstrap).

The move is coordinated across the pi-link: §7 records the inventory replies
from the other terminals (steel-restole, prawna, corelay, mpmq, mythos,
gkgoat-worker, blobvernance) and the wave plan for each repo.

---

## 0. What exists today (measured 2026-12-27)

### 0.1 The futarchy system

`markets` (`~/Code/firestorm/eth/markets`, remote `mythdao-gh/markets`) +
`markets-futarchy` (branch `blobvernance/futarchy`, `~/Code/blobvernance/markets-futarchy`):

- `Event` / `OutcomeToken` — beacon proxies over two `UpgradeableBeacon`s
  (owner = deployer). `Event.deposit(k, amount)` is **sender-only**: it pulls
  underlying from `msg.sender`; `OutcomeToken` is a `FakeableERC20` (in
  `eth/fakeable` the base extends `AuthToken`; the `lib/fakeable` pin in
  `markets` is **older and has no AuthToken** — a repin is a prerequisite).
- `Resolver` (+ `ResolverStake`) — **ERC-1967 proxies**, own `owner`,
  `vote(rid, choice, stake)` is **sender-only** (`msg.sender` escrows, needs an
  `approve` first); `concludeRound` / `finalizeRound` / `appeal` are
  permissionless; `claim` is sender-only.
- `EventFactory` / `CreditsRegistry` — ERC-1967 proxies, own `owner`
  (`setResolverFor`, `setCreditsFor`, `grant`, `claimWelcome`).
- `FutarchyDecision` (blobvernance branch, **not on `myth/main`**; plan against
  main, treat it as an additive PR per t-02d3): two `Event`s, odds compared
  from frozen real supplies, `decide()` / `execute()` permissionless, one
  configured `(target, value, data)` call. `owner` is informational only.
  `FutarchyFactory` is a plain constructor contract.
- `sc` `GovernanceAuthority` — per-core `governor` (a single address) +
  stake-weighted fee payouts; `OwnedAuthority` / `RoleAuthority` /
  `NullAuthority` are the other `IAuthorityModule`s.
- There is **no vote-by-signature path, no committee, no batched proposal
  execution, and no shared proxy/beacon package** anywhere in the link.

### 0.2 The proxy landscape (from our reading + link replies, §7)

| repo | already a beacon proxy | ERC-1967 / UUPS / `owner` today | immutables or address binding that constrain a move |
|---|---|---|---|
| markets | `Event`, `OutcomeToken` (2 `UpgradeableBeacon`s) | `EventFactory`, `Resolver`, `ResolverStake`, `CreditsRegistry` (ERC-1967, `owner`) | none; dApp verifies beacon slot + pinned impl |
| fakeable | `FakeableFactory` → `BeaconProxy` over a shared `UpgradeableBeacon` | beacon owner = deployer | none |
| sphinc-wallet | `WalletProxy` (BeaconProxy) over `WalletProvider` (`UpgradeableBeacon` + salt factory) | beacon owner | `salt = keccak256(pubkey)` for proxy address |
| autolift | `CellProxy` (BeaconProxy; `Store` **is** the beacon for Cells via `implementation()`) | `Store`, `StoreProxy`, `FundingCore` (`owner`) | `Store` must keep the `implementation()` (IBeacon) surface — its address is the Cell beacon |
| sc | `PrimedForwarder` (forwarding facade, regular CALL — not delegatecall) + CREATE2 | `ModularTokenCore` + `IAuthorityModule` (`Owned`/`Role`/`GovernanceAuthority`/`Null`) | user-facing address = forwarder (chain-stable); impl is `CREATE(proxy, 1)` |
| refuje | — | `RefujeProxy` (ERC1967Proxy) + `Refuje.__OwnableUpgradeable`, `upgrade(newImpl,data)` | none |
| steel-restole | — | `BatchHard` UUPS (`owner`, `_authorizeUpgrade`) + inline `BatchHardProxy` + `BatchHardFactory` (`immutable implementation`) | 10 `immutable` fields total, but only **5 are per-instance config** that must become storage: imageId/receipts (CallProofVerifier, LightClientAnchor), policy/callProof (Direct/ZkVerifier), optimismPortal (OpSteel, abstract); `BatchHardFactory.implementation` stays an immutable deployer constant |
| prawna | — | `PrawnaGateway` hand-rolled UUPS (`PrawnaProxy`, owner slot 0, `version` bump on upgrade); `BlobGate` single `owner` | **gateway address** derives CREATE2 piece addresses + `BlobGit` EIP-712 domain; loader watches `version` |
| corelay | — | `PaymentGate` immutable `_owner`; `StreamRegistry` no owner | gate address is inside the Ed25519-signed binding + gate caches; proofs read views |
| mpmq | — | none — no proxy, no owner, no initializer | **all immutables** (verifier, keyHash, safe, entryPoint); a permissioned beacon over a verifier is a signature backdoor |
| mythos | — | `MythosCore.admin`, `MythosDecider.admin` (ctor = msg.sender, `setHandler`) | `gasRecipient`/`gasToken`/`core`/`verifier`/`vkeyHash` immutables; `code[]` carriers read by `extcodecopy` (address20‖selector4) |
| gkgoat-worker | — | `CreativeGate`, `ModelManager` UUPS + `AccessControl` `owners[]` | `ModelWallet` CREATE2 hash includes `creationCode ++ abi.encode(manager)` (counterfactual wallets can be pre-funded); browser/`Upgrades` scripts pin bytecode hashes |
| blobvernance | — | `DataRegistry` (ctor owner), `AttestationHub` (ctor owner), `LeanProofRegistry` (**dead** owner) | constructor-initialized, no initializers; `DataRegistry.publish` must stay directly callable by the blob tx sender |
| utils: account / wots | — | none (accounts: per-user `AccountProxy`; wots: permissionless factories) | account shell is the user's choice — out of scope (§6) |
| utils: auth / messaging | — | `KeyRegistry`, `GroupRegistry` — no owner | data layers; decision-as-data |
| utils: attest / flow / guard | — | `AttestationHub` owner (`setVerifier`); `SteelFlowExecutor` ctor args; `CompartmentGuard` immutable `admin` | constructor args |
| utils: deploy | — | none (`Batcher` is the utility) | exempt |

---

## 1. Requirements

- **R-1 — Sign and send transactions on vote.** A vote is an authorization:
  EIP-712 typed data, verified with `SignatureChecker` (EOA `ecrecover`,
  ERC-1271 smart accounts, WOTS+C, floret), replay-protected and time-windowed
  (the `AuthCore` pattern: random 32-byte nonce, `validAfter`/`validBefore`),
  consumed by a **relayer-submitted transaction** (`submitVote` / `voteBySig` /
  `depositBySig`). The futarchy decision's outcome *sends* the proposal's
  transactions: a passed decision executes an **atomic batch of calls**.
- **R-2 — Elected committees that also sign and send transactions.** A
  `Committee` is a weighted signer set (members, weights, threshold). Members
  sign a committee tx envelope; a relayer sends it; the committee executes
  arbitrary calls (including beacon upgrades and config/authority calls). The
  **futarchy elects** the committee: a passed futarchy decision calls
  `setRoster` (members + weights), and later decisions change membership or
  weights. Every committee action is a signed, sent transaction.
- **R-3 — A governance proxy system.** Every contract that is not a pure
  utility is a **beacon proxy** around a **permissionless core**:
  - **cores** carry no `owner`, no `admin`, no upgrade function: state that
    was a constructor/immutable becomes initialize-set storage (ERC-7201);
    config that was owner-gated goes through an injected `authority` (a
    governance object) or is immutable;
  - **beacons** are either **permissionless** (`implementation` immutable —
    nobody can upgrade) or **permissioned** (`upgradeTo` only-owner, where the
    owner is a futarchy executor, a committee, or an `IAuthorityModule`-shaped
    governance contract; a bare key only for bootstrap, transferable away);
  - a proxy's **address is the identity** (it holds the state, the EIP-712
    domain, the CREATE2-derived helper addresses, the signed bindings).
- **R-4 — Coordinated across the pi-link.** One shared package
  (`eth/utils/governance`) + a migration wave per repo; each repo owns its PR,
  its tests, and its deploy config; the pi-link is the transport for the
  answers, the inventory (§7) and the wave hand-offs.

---

## 2. Signed votes (R-1)

### 2.1 The vote authorization

New in `markets` + `eth/utils/governance`:

```solidity
// EIP-712 structs (domain: name "markets", version "1", chainId, verifyingContract)
struct VoteAuth {
    bytes32 proposalId;   // futarchy: keccak256(passEvent, failEvent, resolutionBlock)
    uint8 choice;         // 0 = GOOD/outcome 0, 1 = BAD/outcome 1, 255 = DEFER
    uint256 amount;       // stake/underlying units (or market deposit)
    uint256 validAfter;   // strictly after
    uint256 validBefore;  // strictly before
    bytes32 nonce;        // random 32 bytes (AuthCore), fixed by the voter
}
```

Verification = `AuthCore._authorize` (domain separator in storage, nonce state
0/1/2, `SignatureChecker.isValidSignatureNow`). The relayer calls:

| today (sender-only) | new signed path |
|---|---|
| `Event.deposit(k, amount)` + `approve` | `Event.depositBySig(outcome, amount, validAfter, validBefore, nonce, sig)` — consumes the `VoteAuth` and pulls underlying via the signed **EIP-3009** authorization on the underlying (the `AuthToken` path; `FakeableERC20` already extends `AuthToken` in `eth/fakeable`) |
| `Resolver.vote(rid, choice, stake)` + `approve` | `Resolver.voteBySig(rid, choice, stake, validAfter, validBefore, nonce, sig)` — signed `VoteAuth`; stake escrow via `approveWithAuthorization` on `ResolverStake` (same `AuthToken`) scoped to the resolver |
| `Resolver.claim(rid)` | `Resolver.claimTo(rid, to)` — permissionless pull that pays `to` (the signature already names the owner's escrow) |
| `FutarchyDecision.decide()` / `execute()` | unchanged (already permissionless); the executor's `execute(proposalId)` runs the batch |

Why the `AuthCore` pattern (not `permit`): it is signature-scheme-uniform
(`SignatureChecker`: EOAs, 1271 smart accounts, WOTS+C SLH-DSA/Sphinc, floret
host accounts), it uses random nonces (no sequencing pitfalls for one-shot
votes), and it is already the house standard (`eth/utils/auth`).

A signed vote can be handed to any relayer. Two properties:
- **anyone can submit, nobody can mutate**: the digest commits to the choice,
  the amount, the round/market and the window; the relayer supplies only gas;
- **expiry**: an unused signature dies at `validBefore`; a used nonce is 1 and a
  cancelled nonce is 2 (`cancelAuthorization`), so a leaked ballot is
  cancellable before it lands.

### 2.2 The vote sends transactions: a proposal batch

A futarchy **proposal** is a batch `(target, value, data)[]` plus the two
conditional markets that decide it:

```
struct Proposal {
    address passEvent;      // 2-outcome Event, GOOD/BAD
    address failEvent;
    uint64  resolutionBlock; // T
    uint256 minPool;
    Call[]  calls;          // the batch executed on pass
    bytes32 payloadHash;    // keccak256(abi.encode(calls)) — bound in the vote domain
}
```

- `GovernanceExecutor` holds the proposal registry and the call batch.
  `execute(proposalId)` is permissionless **after** `FutarchyDecision.decide()`
  says pass; it runs the batch atomically (revert-all), once, with a
  reentrancy guard and a per-proposal `executed` flag (the existing
  `FutarchyDecision` execute ordering, extended from one call to N).
- The executor's own address is the canonical **governance owner** used
  everywhere else: `OwnedBeacon.owner = executor`, `IAuthorityModule`'s governor
  = executor, the committee's `elector` = executor.
- A batched proposal is what "sign and send transactions on vote" lands on:
  the vote's signature is consumed on-chain; the decision is the market
  verdict; the pass *sends* `calls` (e.g. `beacon.upgradeTo(newCore)`,
  `committee.setRoster(...)`, a token transfer, a config call).

`FutarchyFactory.create(params)` gains the batch: it deploys both Events
through `EventFactory.createEvent` (unchanged) and the `FutarchyDecision` (now
a beacon-proxy instance — §4) wired to the `GovernanceExecutor`.

---

## 3. Elected committees (R-2)

### 3.1 `Committee` — a weighted signer set that sends transactions

```solidity
contract Committee {                       // a proxy instance (§4), core in eth/utils/governance
    struct Member { address who; uint16 weightBps; } // weights sum to 10_000 at set time
    // state (ERC-7201): members[], totalWeightBps, thresholdBps, elector, nonce
    function setRoster(Member[] calldata members, uint16 thresholdBps) external; // onlyElector
    function execute(address[] targets, uint256[] values, bytes[] datas,
                     bytes[] sigs) external returns (bytes[] memory);              // weighted envelope
    function isAuthorized(address core, address caller, bytes4 selector, bytes calldata)
        external view returns (bool);          // optional IAuthorityModule adapter
}
```

- **The signed envelope**: `keccak256(abi.encode(COMMITTEE_TX_TYPEHASH,
  chainId, address(this), nonce, keccak256(calls)))` under the committee's
  EIP-712 domain; each member signs it (`SignatureChecker`, so a member may be
  an EOA, a 1271 smart account, a WOTS+C account, or a floret account).
  `execute` verifies the signatures **once if and only if** their summed weight
  reaches `thresholdBps`, increments the nonce, then runs the calls.
- **Threshold and weights**: `thresholdBps` ≥ `5000` and ≤ `10_000`
  (configurable bounds); weights are per-member bps and always sum to 10_000.
  A removed member has weight 0; a new member is added by the elector.
- **Futarchy manages it**: `elector = GovernanceExecutor`. `setRoster` is
  callable only by the executor running a **passed futarchy decision**; that
  decision's `calls` contain `committee.setRoster([...], thresholdBps)`. So
  electing a committee, changing a weight, or removing a member are all
  decided by the two conditional markets and executed only on pass.
- **The committee is a governance owner.** Its address can be:
  - `OwnedBeacon.owner` (the committee's `execute` calls `beacon.upgradeTo`);
  - a `sc` `GovernanceAuthority` governor (an address);
  - a core's injected `authority` (it answers `isAuthorized` for the core's
    config calls, or the committee calls through).
  The plans `propose → vote → elect → committee acts` has no privileged key:
  the decision elects, the committee signs and sends.

### 3.2 Bootstrap and removal

- **Bootstrap**: the deployer address is a one-time `elector` until the first
  approved roster is set by a futarchy decision (or a `Timelock`-style single
  handover); a committee seat is never a key with unilateral upgrade rights
  once a beacon's owner is the executor/committee.
- **Removal**: `setRoster` with an empty roster freezes the committee (it can
  no longer reach threshold) — use "hand the beacon to a permissionless one"
  for a permanent freeze.
- **Liveness**: a committee is only as live as its members; the futarchy
  decision for a replacement roster needs a future `resolutionBlock` (§0.1), so
  the plans have an explicit `if no roster decision by block B, the executor
  may ...` fallback (OQ-2).

---

## 4. The governance proxy system (R-3)

### 4.1 The shared package — `eth/utils/governance` (`@mythdao/governance`, 0.0.1)

One package, one spec, used by every repo (the `Beacon`/`BeaconProxy` code path
is the same one every dApp verifies against):

```
utils/governance/
  SPEC.md                    normative: beacon modes, core rules, authority iface, envelopes
  src/PermissionlessBeacon.sol  IBeacon; implementation set once in the ctor; NO owner; never upgrades
  src/OwnedBeacon.sol           IBeacon; owner-gated upgradeTo(newImpl); transferOwnership
  src/BeaconProxy.sol           IBeacon-resolving proxy; ERC-1967 beacon slot + immutable beacon; ctor(beacon, initData)
  src/BeaconRegistry.sol        optional per-project registry: name => beacon (read-only log for dApps)
  src/IGovernanceAuthority.sol  isAuthorized(core, caller, selector, data) + feeRecipient (the sc IAuthorityModule shape)
  src/IGovernanceOwner.sol      owner-shaped: `execute(address to, bytes calldata data)` (a FutarchyDecision is one with no adapter) — plus `isAuthorized` for the core's authority seam
  src/OwnedAuthority.sol        multi-tenant: one owner per core (claim keyed by msg.sender), adapts an Owner
  src/GovernanceExecutor.sol    the futarchy executor: proposals, call batches, execute(proposalId) after a pass
  src/Committee.sol             the weighted signer set (§3)
  src/AuthVote.sol              the EIP-712 vote/committee envelope verification (AuthCore-compatible)
  test/                         beacons (both modes), proxy upgrade/init, executor batch, committee weights
```

### 4.2 The two beacon modes (normative)

| | **permissionless** | **permissioned** |
|---|---|---|
| contract | `PermissionlessBeacon(impl)` | `OwnedBeacon(impl, owner)` |
| upgrade | `upgradeTo` does not exist (or always reverts) | `upgradeTo(address newImpl)` `onlyOwner` |
| owner | none, forever | `owner()`; can be the executor (futarchic), a committee, an `IAuthorityModule`, or a bootstrap EOA |
| used when | the core's immutability is a security property (verifiers, stateless code, data layers) | the system has a governance surface (markets, factories, registries, wallets, gates) |

Owner rules: a beacon owner is a **governance object** — `GovernanceExecutor`
(a passed futarchy decision's batch calls `beacon.upgradeTo(newImpl)`),
`Committee` (weighted signed tx calls it), or an `IAuthorityModule` adapter —
and may be a plain account only during bootstrap, with the handover to a
governance object as its own deploy intent. An owned beacon with `owner ==
address(0)` reverts all upgrades (frozen by renounce — the same meaning as a
permissionless beacon, kept for migration convenience).

### 4.3 The core rules (normative for every repo)

1. **No owner/admin in the core.** No `owner`, `Ownable`, `admin`, `onlyOwner`,
   `upgradeTo`, `_authorizeUpgrade`, `Initializable.initializer` ownership.
   A core is a permissionless implementation shared by many proxies.
2. **Per-proxy config is initialize-set storage.** Constructor arguments that
   differ per proxy or per chain become `initialize(...)` writes into ERC-7201
   namespaced slots (with gaps), called atomically when the proxy is deployed.
   Truly universal constants stay `immutable` only if identical across every
   proxy of the beacon.
3. **Config that used to be owner-gated consults an authority.** The core
   stores an `authority` address (set at initialize, changeable only by the
   authority itself); `require(authority.isAuthorized(address(this), msg.sender,
   selector, data))`. `address(0)` means "no config — immutable".
4. **The proxy is the identity.** State, EIP-712 domain (`address(this)`),
   CREATE2-derived addresses, signed bindings, caches and proof inputs all use
   the proxy address. Anything that hashed the implementation or a core's
   `codeHash` now binds the **beacon's implementation** (a proof input, not a
   constant).
5. **Verification is trustless by beacon.** A dApp/reader verifies a contract
   by reading the ERC-1967 beacon slot, calling `beacon.implementation()`, and
   comparing against the pinned core for the deployment (the pattern the
   markets dApp already uses; one shared helper). Where a consumer attests or
   proves a view (`resolveOf`, `grantOf`, …), the **beacon + implementation are
   public inputs** of the statement — "valid under impl X" is reproducible and an
   upgrade is an explicit, visible input change, not a silent re-interpretation
   (corelay's cache binding is the read-side half; the package SPEC owns the
   proof-input half).
6. **A proxy is deployed once per instance**, via the deterministic deploy
   system: `deploy.config.json` gains a `beaconProxy` primitive (beacon
   address per chain, `initCall` atomically through the `Batcher`), and the
   project's `governance` config lists `{name, beacon, core, proxy, owner}`.

### 4.4 What stays plain (the utility exemption)

- The **`Batcher`** (deploy) and **libraries** (`WotsC`, `BlobKzg`, `ChunkLib`,
  `Steel`, `BatchCalls` executors, codegen) — no state, no address identity.
- **Stateless cores with no upgrade surface**: a plain immutable contract and a
  `BeaconProxy` over a `PermissionlessBeacon` have the same semantics; the plan
  prefers the beacon form wherever the contract has an address identity that a
  reader verifies or an EIP-712 domain, and allows plain where it is a library.
- **Per-user smart accounts** (`utils/account` shell + `AccountProxy`, WOTS+C
  accounts, `sphinc-wallet` wallets, `autolift` Cells): the account's upgrade
  choice is the *user's* (the backend slot / the account's own validation), not
  governance. Their **beacons** (e.g. `sphinc-wallet`'s `WalletProvider`, and
  the `Store`-as-Cell-beacon) follow §4.2 instead.
- **Data-only registries** (`GroupRegistry`, `KeyRegistry`, `StreamRegistry`):
  no owner today; they become beacon proxies over a permissionless beacon for
  uniformity, not because the address is signed — corelay's `stream-binding.v2`
  payload is `streamId ‖ endpointId ‖ mediaGate ‖ chatGate ‖ anchorApp ‖ expiry`
  (no registry address); a new registry address just starts an empty
  per-address announcement log (re-submit, cheap). The **gate** address is the
  one that is in the signed binding + caches.
- **`extcodecopy` data carriers and their `delegatecall` impls** (mythos
  `LiquidityCodeCarrier` / `LiquidityBranchCarrier` / `LiquidityImplB0/B1`):
  the engine reads the carrier's runtime as a 24-byte entry table and
  `delegatecall`s the impls; a `BeaconProxy` runtime is not a table and a proxy
  forwards a regular call (not the delegatecall storage context). A
  **documented exemption** in the shared package's SPEC (written, so nobody
  wraps them later).
- **Pure stateless contracts** (`MythosInterp`): a beacon around a pure function
  buys nothing and adds an impl-swap surface.
- **Admin-registered handler sets** (mythos `EvmHandler` / `WarpHandler` /
  `ZkHandler`): the existing upgrade path is `MythosCore.setHandler(new, true)`
  (admin-gated) — handlers stay plain, no second owner to keep in sync. A
  handler's authorization-critical dependency (the zk verifier) is a permissionless
  beacon if it moves at all.
- **Plain tokens with nothing to govern** (mythos `MythGas`): no admin, no
  upgrade surface — a beacon would add an owner who could rewrite balance logic
  with zero governance benefit.

---

## 5. Per-repo migration dispositions (the work)

Each row is a PR in that repo; the shared package lands first (§8, G-1).

| repo | contract | today | disposition |
|---|---|---|---|
| `eth/markets` | `Event`, `OutcomeToken` | beacon proxies over `UpgradeableBeacon` | swap beacons to `OwnedBeacon` (owner → executor/committee); `Event` core: add `depositBySig`, drop owner; `OutcomeToken` core unchanged |
| `eth/markets` | `EventFactory`, `Resolver`, `ResolverStake`, `CreditsRegistry` | ERC-1967 proxies, `owner` | `BeaconProxy` + `OwnedBeacon`; cores drop `owner` (authority for config); `Resolver.voteBySig` + `claimTo`; `ResolverStake` repin to `eth/fakeable` (`AuthToken`) |
| `eth/markets` (futarchy) | `FutarchyDecision`, `FutarchyFactory` | plain ctor (branch only) | core + `BeaconProxy`; batch execution via `GovernanceExecutor`; add the additive PR to `myth/main` |
| `eth/fakeable` | `FakeableERC20` impls, `UpgradeableBeacon` | beacon proxy | `OwnedBeacon`; core unchanged (already permissionless); `FakeableFactory` unchanged |
| `eth/sphinc-wallet` | `WalletProvider` (beacon) + `WalletProxy` | beacon proxy | `OwnedBeacon` (owner → executor/committee); keep `salt = keccak256(pubkey)`; `Wallet` core stays user-owned |
| `eth/autolift` | `Store` (beacon for Cells), `StoreProxy`, `FundingCore` | ERC-1967 + `ownable`, `Store` is an `IBeacon` | `Store` core + `OwnedBeacon`; **keep** `implementation()` (Cell beacon surface) on the core; `FundingCore` core; `CellProxy` unchanged |
| `eth/sc` | `ModularTokenCore` + modules | `PrimedForwarder` facade + `IAuthorityModule` | core + `OwnedBeacon`; `authority` stays the seam (`GovernanceAuthority`'s governor = executor/committee); keep the forwarder address stable; `ChainConfig` etc. cores |
| `eth/refuje` | `Refuje` + `RefujeProxy` | ERC-1967 UUPS-style, `OwnableUpgradeable` | core (no owner) + `OwnedBeacon`; config via authority |
| `eth/utils/auth`, `messaging` | `KeyRegistry`, `GroupRegistry` | plain, no owner | `BeaconProxy` over `PermissionlessBeacon`; core adds an initializer for its ERC-7201 slot |
| `eth/utils/attest` | `AttestationHub`, `AttestationGate`, verifiers | ctor owner (`setVerifier`) | hub core + `OwnedBeacon` (authority for verifier); verifier cores (`PermissionlessBeacon`) |
| `eth/utils/flow` | `FlowDeflator`, `SteelFlowExecutor` | ctor args | cores + `OwnedBeacon`; ctor args → initialize |
| `eth/utils/guard` | `CompartmentGuard` | ctor `admin` | core + `OwnedBeacon`; `admin` → authority (`repair`/`registerModule`) |
| `eth-utils` deploy | `Batcher` | plain | **exempt** (utility) |
| steel-restole | `BatchHard`, `BatchHardFactory`, verifiers, `LightClientAnchor` | UUPS + inline proxy + immutable factory | `BatchHard` core + `OwnedBeacon` (owner = executor/committee); factory `create` deploys `BeaconProxy`; **5 per-instance immutables → initialize storage** (imageId/receipts, policy/callProof, optimismPortal); verifier cores + `PermissionlessBeacon`; **exempt**: `Steel.sol` libraries, `BatchHardFactory` (stateless deployer constant — like the `Batcher`), abstract `OpSteel` (no instance of its own), `CallProofDirect` optional (no state/config, but has an address identity so a permissionless beacon is consistent) |
| prawna | `PrawnaGateway`, `BlobGate`, `BlobGit`, `BlobGitVerifier` | hand-rolled UUPS + owner; `owner` on `BlobGate`; no owner on BlobGit | **gateway address must be preserved** (CREATE2 pieces, BlobGit domain, loader `version`). The shim must be **a new implementation installed in the existing `IMPLEMENTATION_SLOT` via the current UUPS `upgradeTo`** (not new proxy bytecode): the old logic gates the transition, then the beacon owns upgrades and the old slot is cleared (never two upgrade authorities); the core must **bump `version` on beacon upgrade** (the loader's mid-session detection). `BlobGate` core + `OwnedBeacon` (**new address — it is a plain contract with no slot**; a re-point, not a preserved address: messaging `GroupRegistry.gateOf`, corelay's adapter config, and any JS/Rust caller's configured gate address — `@prawna/loader` preflight, `@prawna/repost`; nothing in prawna's contracts hardcodes the gate, the four selectors stay valid as long as the ABI does — a config/docs change on prawna's side); `BlobGit` → **`PermissionlessBeacon` or plain, never `OwnedBeacon`** (its per-repo owner is an auth domain; a beacon owner could swap who may push; a new address is a **new repo world** — repoIds `keccak256(owner, name)` survive at the old contract but no signer can authorise under the new EIP-712 domain, so "plain/permissionless" is also the cheapest: no address move, no reset); `BlobGitVerifier` → **plain** (stateless, per-chain immutables: a beacon just moves them to storage for nothing); ChunkLib pieces stay plain data |
| corelay | `StreamRegistry`, `PaymentGate` | no owner / immutable `_owner` + ctor-set `price = 0.001 ether` | `StreamRegistry` → `BeaconProxy` + `PermissionlessBeacon` (no ctor/immutables ⇒ no initializer; ERC-7201 slot for the mapping); `PaymentGate` core + `OwnedBeacon`: `_owner` immutable **must move to storage/authority** (an immutable in a core is the core's deployer, not governance) and the constructor-set `price = 0.001 ether` **must be an initializer call batched atomically** with the proxy (a missed init = price 0 = free grants); storage slots 0-2 → ERC-7201; **bind beacon implementation + version into gate cache keys and proof inputs** (a permissioned upgrade must invalidate live cached grants; `policyEpoch` only gates denials) — **landed early by corelay `0030af4`**: `Gate::version()` reads the EIP-1967 beacon slot → `implementation()` (plain gate ⇒ `None`), `GateCache::note_version` evicts every cached decision for the gate on a change, persisted in `StoredCache.gate_versions`, anvil fixture `BeaconGateFixture` + tests; the proof-input half is the package SPEC's (`SPEC.md` in G-1); `PaymentGate` address load-bearing (signed `corelay.stream-binding.v2` announcement + paid grants at the gate address) — preserve via UUPS-slot shim or explicit new world; `StreamRegistry` address is not signed (re-submit the record) |
| mpmq | verifiers, accounts/signers | plain, all immutables | **all mpmq contracts exempt**: wallets are per-user (§4 — `MayoAccount`, `Mayo4337Account`, `MayoSafeSigner`, `MayoAuthorization` stay plain, out of scope); verifiers stay plain — a `PermissionlessBeacon` gives **zero capability** (no owner, no upgrade) while moving the proven runtime bytes behind `beacon.implementation()` (the address→semantics link weakens) and turning compile-time parameter sets (`bool mayo5` ⇒ two verifier flavors) into storage; `MayoPrivateSigner`/`MayoNaysayer` excluded outright. If a stateful verifier ever moves, only `MayoStoredVerifier` / `MayoChunkedVerifier` with a permissionless beacon + ERC-7201 + atomic init + layout test |
| mythos | `MythosCore`, `MythosDecider`, peripherals | `admin` + immutables; `code[]` carriers | cores + `OwnedBeacon`; immutables → initialize; `admin` → authority (an `admin`-shaped gate or `isAuthorized`); **exempt**: `MythosInterp`, `MythosGas`, the `extcodecopy` carriers **and their delegatecall impls**, and the admin-registered handlers (`EvmHandler`/`WarpHandler`/`ZkHandler` — migration = `setHandler`, not a beacon); verifier → permissionless beacon only |
| gkgoat-worker | `CreativeGate`, `ModelManager`, `ModelWallet` | UUPS + `AccessControl` `owners[]`; custom CREATE2 | cores (roles stay for config) + `OwnedBeacon` (upgrade authority moves to the beacon); `ModelWallet` beacon-aware `predictWallet` + versioned salt (pre-funded counterfactuals keep their address); **CreativeGate's address must be preserved** (risc0 guest journals bind `gate`) — an in-place shim through the existing UUPS slot like prawna, or an explicit migrate+reconfig; **exempt**: `ShimSafeFactory`, `Shim` (dual-sig admins, no proxy), `DelegatedX402Payer` (one-shot per policy); `ModelWallet` may stay immutable (leaf) or become a `BeaconProxy`; browser artifacts resolve `beacon.implementation()` |
| blobvernance | `DataRegistry`, `AttestationHub`, `LeanProofRegistry` | ctor owner / dead owner; **no `transferOwnership` anywhere** | cores + `OwnedBeacon` (the bootstrap authority is an initialize param — the lack of a handoff function is moot once `owner` is gone); `publish` **must stay directly callable** (reads `blobhash(i)` from the publishing tx — a relayer/committee envelope would read 0); `setScheme` is a live semantic upgrade over all records of that scheme (freeze `isBlobAnchored` into the record at publish if wanted); drop the dead `LeanProofRegistry.owner`; **exempt**: `KzgBlobScheme`/`MerkleCommitment`/`BlobLib` (stateless), `FutarchyFactory` (plain ctor factory) |
| utils/account, utils/wots | shells, kernels, factories | permissionless, per-user | **out of scope for governance** (the user's choice, not governance) |

---

## 6. Non-goals

- **No change to the futarchy decision rule.** Odds comparison
  (`p_good(pass) > p_good(fail)`), `minPool`, and the terminal `Undecided` stay
  as they are; the futarchy branch is merged as-is plus the batch/signature
  additions.
- **No change to `Resolver`'s economics.** Stake/slash/appeal/DEFER math is
  untouched; only the *transport* of a vote gains the signed path.
- **No new governance token.** Weights are the configured member weights;
  market participation remains the futarchy's input.
- **No upgrade of already-deployed immutable contracts.** A new proxy address
  is a new deployment; only where an address is load-bearing does the plan
  provide the `BeaconResolver` shim (prawna) — everything else is new.
- **No governance over per-user accounts.** The user-mutable backend slot is
  the user's decision, not a governance surface.
- **No change to the deploy `Batcher`** (utility exemption).

---

## 7. Link coordination (replies received 2026-12-27)

Ten terminals in the group; inventory requests sent to the six others plus
blobvernance/pico-evm, replies received from six (pico-evm outstanding; revold
idle 27h). Summary of each reply and what it changes in the plan:

- **steel-restole (t-0d1d)**: only `BatchHard` is proxied/owned (UUPS +
  `owner` + `BatchHardFactory` + inline `BatchHardProxy`); everything else
  immutable, no vote/governance code. **Main blocker: 10 `immutable` fields**
  (imageId, receipts, policy, callProof, optimismPortal) are per-config — they
  must become initialize-set storage; `BatchHardProxy` replaced wholesale;
  `BatchHardFactory.createPermissionless` (`owner=0`) becomes a permissionless
  beacon; no CREATE2 so addresses aren't binding. Wants: beacon pair,
  storage-extensible initialize, governance-owner adapter, AuthCore reuse.
  Follow-up reply (same day): **exempt** `Steel.sol` (libraries),
  `BatchHardFactory` (stateless deployer, like the `Batcher`), abstract
  `OpSteel` (no instance of its own; its `optimismPortal` still becomes storage
  in a concrete subclass), and optionally `CallProofDirect` (no state/config —
  its address identity is why a permissionless beacon is consistent);
  **load-bearing**: `LightClientAnchor` (consumers pin `anchors[configID]`,
  seed-only-once ⇒ a re-deploy loses the seeded anchor — same class as
  prawna's gateway), while `CallProofVerifier`/`DirectVerifier`/`ZkVerifier`
  are only registered in a mutable `isVerifier` mapping (a re-deploy is a
  re-registration); no EIP-712 domain anywhere. Precision: of the 10
  immutables only **5 are per-instance config** (imageId/receipts,
  policy/callProof, optimismPortal); `BatchHardFactory.implementation` stays
  immutable.
- **prawna (t-596f)**: `PrawnaGateway` + `PrawnaProxy` hand-rolled UUPS (owner
  slot 0, `version` bump read by the loader); `BlobGate` `owner`; `BlobGit` /
  `BlobGitVerifier` no owner, immutables. **Main blocker: the gateway address
  is CREATE2-derived pieces' deployer and BlobGit's EIP-712 domain** — a new
  proxy address breaks published content. ⇒ the `BeaconResolver` shim keeps the
  address; a fresh deployment is a new content world. Wants the shared beacon,
  a governance-owner adapter with the `onlyOwner` call shape, AuthCore instead
  of its own `SigCheck`.
  Follow-up reply (same day): corrections — `BlobGit` is **permissionless-beacon
  or plain, never `OwnedBeacon`** (a beacon owner could swap the contract that
  decides who pushes to a repo — the mpmq backdoor); `BlobGitVerifier` is
  stateless with **per-chain immutable** config (plain preferred; a beacon would
  move them to storage for nothing); ChunkLib pieces are data carriers, stay
  plain. **The shim hazard**: the gateway's `PrawnaProxy` runtime is a fixed
  ERC-1967 stub, so a `BeaconResolver` cannot be new proxy bytecode — it must be
  a new implementation installed in `IMPLEMENTATION_SLOT` through the existing
  UUPS `upgradeTo`; the old logic gates the transition, then the beacon owns
  upgrades and the old slot is cleared (never two authorities), and the core
  must keep bumping `version` on a beacon upgrade or the loader's staleness
  detection silently dies. **Load-bearing**: the gateway address (CREATE2
  pieces, anchors, `pieceAddressOf`), `BlobGit`'s EIP-712 domain (new address =
  new repo world), **`BlobGate`** (messaging `GroupRegistry.gateOf`, corelay's
  adapter, frozen cross-repo selectors) — and `BlobGate` is plain with no proxy
  slot, so its address **cannot be preserved**: a fresh deployment + re-point.
  prawna has **no OZ dependency by design** — adopting the shared package is a
  deliberate first import. Open question back: live re-point vs fresh deployment
  for `BlobGate` ⇒ the plan answers **fresh deployment + re-point** (§9, new
  deployment decision), since no shim is possible. prawna recorded the
  disposition as **D-6** in its own `PLAN.md` (`a3aed48`) so it survives outside
  the eth plan; a second `BlobGate` consumer set is recorded (`@prawna/loader`
  preflight `checkBlobGate`/`readGatePolicy`, `@prawna/repost`, corelay's
  adapter pinning the four selectors — no prawna contract hardcodes the gate,
  so it is a config/docs re-point).
- **corelay (t-b371)**: `StreamRegistry` no owner; `PaymentGate` immutable
  `_owner` (only `setPrice`/`bumpEpoch`). **Gate address is in the signed
  Ed25519 binding + gate caches**, and decisions are data that proofs re-derive
  ⇒ the beacon's implementation becomes a proof input and cache key; upgrade
  must bump `policyEpoch` (or require re-announcement). Wants beacon +
  implementation addresses/flags, permissionless-vs-upgradable, and a stable
  `policyEpoch` view.
  Follow-up reply (same day, review): confirms the disposition, no exemption
  requested (`StreamRegistry` is one place a plain deployment is semantically
  identical). **Load-bearing: `PaymentGate`** — its address is inside every
  Ed25519-signed `corelay.stream-binding.v2` announcement (`chatGate`,
  `mediaGate`; `anchorApp` for the `BlobGate`) and paid grants live at the gate
  address (nothing migrates) ⇒ a new address means every broadcaster re-signs
  and users lose paid grants (preserve via UUPS-slot shim or explicit new
  world). `StreamRegistry`'s address is **not** in any signed payload (v2 =
  `streamId ‖ endpointId ‖ mediaGate ‖ chatGate ‖ anchorApp ‖ expiry`) — a new
  address just re-submits. **Corrections**: `_owner` is `immutable` — behind a
  proxy it is the **core's deployer**, not governance, so it must move to
  storage/authority; **the constructor sets `price = 0.001 ether`** (zero-price
  gates use the open adapter), and ctor logic doesn't run behind a proxy ⇒ the
  initializer must be batched atomically with the proxy deploy (a missed init =
  free grants); storage slots 0-2 → ERC-7201. **Precision**:
  `policyEpoch` gates only the *negative* (denial) cache entries; positive
  grants are expiry-bounded and don't consult it ⇒ the mitigation is binding
  implementation + version into the cache keys/proof inputs (plan's choice;
  add the epoch check to the positive path only if an upgrade changes policy
  semantics).
- **mpmq (t-64f0)**: **no proxies, no owner, no initializer anywhere**; all
  config immutable. **A permissioned beacon over a verifier voids the
  post-quantum guarantee** (the verifier is the authorization). ⇒ permissionless
  beacons only for verifiers; `keyHash`/`safe`/`entryPoint` are genuine
  immutables (moving them to storage is a regression); `MayoPrivateSigner` and
  `MayoNaysayer` excluded. Wants a permissionless/sealed beacon, a
  MAYO-authorized governance-owner (no ECDSA in the control path), AuthCore
  with a MAYO hook, and a CREATE2 `BeaconProxy` factory with per-instance
  immutable args (or initializer).
  Follow-up reply (same day, review): asks for **all mpmq contracts exempt** —
  (a) the per-user wallets are §4 per-user accounts (out of scope), (b) the
  verifiers: a `PermissionlessBeacon` gives **zero capability** (no owner, no
  upgrade), costs a delegatecall + cold beacon SLOAD per verification, and
  **loses the artifact property** (the proof story is about the exact runtime
  bytes at the deployed address; behind a beacon the proven bytes move to
  `beacon.implementation()`, a weaker link), and the two MAYO parameter sets are
  compile-time constants (`bool mayo5`), not mutable config. **Load-bearing**
  (not yet live — nothing deployed): the verifier address is pinned immutable in
  every wallet (`keyLength`/`proofLength` snapshotted at wallet construction),
  `address(this)` is inside three digests (`MAYO-ACCOUNT-v1` callDigest,
  `MAYO-SAFE-v1` signingDigest, `MayoChunkedVerifier.sessionId`), `keyHash`
  binds the account identity, and `safe`/`entryPoint` are pinned. Only
  `MayoStoredVerifier`/`MayoChunkedVerifier` (real storage) could defensibly be
  permissionless `BeaconProxy` + ERC-7201 + atomic init later.
- **mythos (t-7e8e)**: `MythosCore.admin`, `MythosDecider.admin` (no
  transfer), `setHandler` as the actual upgrade surface; handlers/peripherals
  immutables; `code[]` carriers read via `extcodecopy` (address20‖selector4)
  **cannot be beacon proxies**; `MythosLibrary` hashes `address(this)`
  (fine under a proxy); no governance code. ⇒ cores + `OwnedBeacon`, immutables
  → storage, admin → authority, carriers stay plain; storage-layout freeze +
  layout test. Follow-up reply (same day) adds the exemptions (§4.4):
  `MythosInterp` (pure), `MythosGas` (plain token, nothing to govern), the
  carriers **plus their delegatecall impls** (`LiquidityImplB0/B1` — a proxy
  forwards a regular call, not the delegatecall storage context), and the
  admin-registered handlers (migration = `setHandler`, no second owner); and
  the load-bearing addresses: peripheral (`_hash` includes `address(this)`,
  root-tree leaves keyed `(target, rootId)`, `visited` keyed `(contract,
  token)`), core (`MythosLibrary.MYTHOS` immutable in peripherals), `interp`
  and `Decider.core` pointers. Asks: an authority wrapper usable as the
  single-address `admin` gate AND a documented exemption for code carriers.
- **gkgoat-worker (t-1da0)**: `CreativeGate` + `ModelManager` UUPS with
  `AccessControl` `owners[]`; **`ModelWallet` custom CREATE2 hashes
  `creationCode ++ abi.encode(manager)`** ⇒ beacon-aware `predictWallet` +
  versioned salt; live proxies on 1/8453/84532 (migrate-vs-new-deploy call);
  browser panels pin bytecode hashes ⇒ resolve `implementation()`; OZ `Upgrades`
  scripts → beacon flow. Wants: shared beacon + owner adapters (EOA /
  owners[] / futarchic), CREATE2 beacon-proxy factory + versioned salt,
  AuthCore, committee registry, versioned bytecode-hash registry.
  Follow-up reply (same day): **exempt** `ShimSafeFactory` (stateless, immutable
  factory), `Shim` (no owner/upgrade; two fixed admins, dual-sig rotation),
  `DelegatedX402Payer` (one-shot per policy), and `ModelWallet` may stay
  immutable; **load-bearing**: `CreativeGate` (risc0 guest journals bind the
  gate address — `abi.encode(claimer, chainId, gate, commitment, expiresAt)` +
  batch journal word[2]; browser checks `config.gate`; worker config pins
  `gate` per chain ⇒ new address orphans live journals/proofs — in-place UUPS
  shim or explicit migrate+reconfig), `Shim`/`ShimSafeFactory` (counterfactual
  agent Safe addresses derive from factory + shim, fundable before deploy),
  `ModelManager` (`predictWallet` includes `address(this)` ⇒ a new manager
  address is a new wallet universe, versioned salt covers it).
- **blobvernance (t-02d3)**: `DataRegistry` ctor owner, `AttestationHub` ctor
  owner, `LeanProofRegistry` dead owner; **all constructor-initialized**;
  futarchy/blobs/lean-zk branches **unmerged** (plan against `main`, additive
  PRs); `DataRegistry.publish` reads `blobhash(i)` from the publishing tx ⇒
  stays directly callable; no conflict with the futarchic-owner direction
  (§3.6 already says a decision can be a governor). Wants the shared beacon +
  `IGovernanceOwner`-shaped owner + AuthCore signer side.
  Follow-up reply (same day): **exempt** `KzgBlobScheme`, `MerkleCommitment`,
  `BlobLib` (stateless) and `FutarchyFactory` (plain ctor factory); no EIP-712
  domain anywhere in their contracts; `LeanProofRegistry` has ctor args and
  **no setters** (hub/dataRegistry immutable in practice → initialize params);
  `AttestationHub` has `setVerifier` but **no `transferOwnership`** — in fact
  **none of `DataRegistry`/`AttestationHub`/`LeanProofRegistry` has a
  transferOwnership**, so "hand it to a futarchic owner" is a code change today
  (moot once the core drops `owner` and the bootstrap authority is an initialize
  param); `DataRegistry.setScheme` is a **live semantic upgrade over existing
  `schemeId` records** (a hostile scheme can flip `isBlobAnchored()`; freeze
  the flag into the record at publish if wanted); `LeanProofRegistry.owner` is
  dead (will be dropped); and the request: the owner interface takes
  `execute(address to, bytes calldata data)` so a `FutarchyDecision` is an
  owner with no adapter.

Carried into the design: the shared `OwnedBeacon` owner interface
(`IGovernanceExecutor`-shaped `execute`), `AuthCore`-based envelopes everywhere
(no fifth signature scheme), the CREATE2 beacon-proxy factory + versioned salt,
permissionless-only verifiers where immutability is the security property, and
a storage-layout test per repo.

---

## 8. Milestones

| id | milestone | done when |
|---|---|---|
| G-1 | **`eth/utils/governance` package** (`PermissionlessBeacon`, `OwnedBeacon`, `BeaconProxy`, `BeaconRegistry`, `IGovernanceAuthority`/`OwnedAuthority`, `AuthVote`, `Committee`, `GovernanceExecutor`, `SPEC.md`) | forge tests: both beacon modes, proxy init/upgrade, executor batch atomicity + replay, committee weighted threshold + roster-only-by-elector, AuthVote windows/nonces/1271; **`SPEC.md` defines the proof-input binding**: a decision/attestation over a proxy names `(beacon, implementation)` (or the implementation version) as public inputs, so a reader/proof that re-derives a view from calldata binds the code it ran against (corelay requested it) |
| G-2 | **signed votes in `markets`** (`Event.depositBySig`, `Resolver.voteBySig`, `claimTo`, `AuthToken` repin) | a relayer submits a signed vote for an EOA and for a 1271 smart account; replay/expired refused; `forge test` green |
| G-3 | **committees elected by futarchy** (`Committee` + `GovernanceExecutor` + `FutarchyFactory`/`FutarchyDecision` batch) | a passed decision sets the roster; weighted signatures execute a tx; a weight change is a decision; a failed decision cannot execute |
| G-4 | **futarchy branch merge** (blobvernance `FutarchyDecision`/`FutarchyFactory`/site readout onto `main` + the batch/signed-vote additions) | `markets` `forge test` + site e2e green on `main` |
| G-5 | **deploy integration** (`beaconProxy` primitive in `eth/deploy`; `beacon`/`core`/`proxy`/`owner` in `deploy.config.json`; state records) | offline `predicted` matches on-chain for a beacon proxy + core on anvil; `deploy check` verifies the beacon slot |
| G-6 | **migration wave 1** (this workspace: markets, fakeable, sphinc-wallet, autolift, sc, refuje) | each repo's cores are ownerless, proxies are `BeaconProxy`, beacons are `OwnedBeacon`, tests green |
| G-7 | **migration wave 2** (utils: attest, flow, guard, auth/KeyRegistry, messaging) | as above; `utils` gate green |
| G-8 | **link wave** (steel-restole, prawna, corelay, mpmq, mythos, gkgoat-worker, blobvernance — each via its terminal) | each repo's own PR merged with the core/beacon split (or a documented exemption), the hazards of §5 addressed |
| G-9 | **cleanup** | all `UUPSUpgradeable`/`_authorizeUpgrade`/`UpgradeableBeacon` in link repos removed or documented; dApp verification helper uses the beacon slot; docs updated |

Order: G-1 → G-2 → G-3 → G-4 → G-5 → G-6 → G-7 → G-8 → G-9 (G-6/G-7 can
overlap once G-5 lands; G-8 starts with the terminals that replied).

---

## 9. Risks and open questions

- **Immutables → storage is the real cost.** Every repo has constructor args
  that become initialize-set storage (steel's 5 per-instance config fields,
  mythos's 5, mpmq's `keyHash`/`safe`/`entryPoint`). The migration must freeze storage layouts per
  core and add a layout test; a per-proxy `initialize` must be atomic with the
  proxy deploy (the `Batcher`'s `initCall`).
- **A missed initializer is an open door.** Constructor logic does not run
  behind a proxy. corelay's `PaymentGate` sets `_owner = msg.sender` **and**
  `price = 0.001 ether` in its constructor — behind a proxy with a batched
  initializer omitted the price is 0 (free grants). Every core's `initialize`
  must be in the same tx as the proxy (`Batcher.initCall`), and `0`-valued
  defaults must be fail-closed (revert, not "free").
- **An `immutable` in a core is the core's deployer, not the owner.** Any
  `immutable` that used to hold `msg.sender` (corelay `_owner`, mythos `admin`,
  prawna `owner`) reads the factory/batcher behind a proxy. All owner/admin
  state moves to storage + authority.
- **A permissioned beacon around a security-critical core is a backdoor.**
  mpmq's verifier is the authorization: a beacon owner who can swap it can
  accept any signature. Rule: verifiers / authorization-critical cores get a
  **permissionless** beacon; where an owner is needed it must itself be a
  governance object (futarchy/committee/MAYO-authorized authority), never a key.
- **The address is the identity.** Changing a proxy address changes the
  EIP-712 domain (BlobGit, OutcomeToken), CREATE2-derived addresses (prawna
  pieces), signed bindings (corelay), counterfactual wallet addresses
  (gkgoat-worker `ModelWallet`), **gate addresses bound into guest journals**
  (gkgoat-worker `CreativeGate`), counterfactual Safe addresses derived from
  `Shim`/`ShimSafeFactory`, seeded trust roots (steel `LightClientAnchor`
  `anchors[configID]`, seed-only-once), and proof inputs (corelay/mythos). Where a live
  address is load-bearing the plan keeps it (`BeaconResolver` shim for the
  prawna gateway) or requires an explicit new-deployment decision.
- **`code[]` carriers cannot be proxies** (mythos): the engine reads the
  carrier's runtime with `extcodecopy` (address20‖selector4); a `BeaconProxy`
  runtime is not a selector table, and a proxy forwards a regular CALL (not the
  delegatecall storage context) so the impls stay plain too. The contract that
  does the `delegatecall` can be a proxy; the carriers/impls are documented
  exemptions in the package SPEC.
- **Futarchy elects → who can call `setRoster`?** Only the executor after a
  passed decision. The futarchy needs a live decision mechanism for elections
  (two Events + T + `minPool`); a dead market means a frozen committee. OQ-2:
  should there be a fallback (timelock / a second committee) or is "no
  decision" the intended freeze?
- **Vote weight & sybil.** The futarchy's weight is capital in the two
  markets; a committee's weight is the roster's configured bps. The signed vote
  path does not change the weight rule — but a ballot can now be relayed, so a
  relayer sees it first (front-running a vote is pointless on a fixed-choice
  ballot; it can only censor/delay — the voter can resubmit).
- **Nonce/expiry for signed votes.** `AuthCore` random nonces: a signed vote is
  one-shot; a leaked unused ballot is usable until `validBefore` unless the
  voter cancels it (`cancelAuthorization`). The window should be the round's
  voting window (short).
- **Relayers must not be trusted.** Anyone can submit; the digest commits to
  the exact choice/amount/round. A relayer that sends the tx sees no secret;
  it cannot change it.
- **Committee liveness / collusion.** Weighted threshold + whoever the
  futarchy elects; no timelock in v1. The threshold bounds (≥ 50%) and the
  elector-only `setRoster` are the guardrails; a malicious committee can be
  replaced only by a passed futarchy decision (with its T/minPool). OQ-3: add
  an optional per-committee timelock for high-value calls?
- **Deploy/system compatibility.** `mythdao-deploy` must learn the
  `beaconProxy` primitive and the `beacon/core/proxy/owner` manifest; the deploy
  state is per-chain; existing `launch.spec.json` `governance` entries gain
  `beacon`/`core`.
- **Old `UpgradeableBeacon` consumers.** Markets, fakeable, sphinc-wallet use
  OZ `UpgradeableBeacon`; swapping to `OwnedBeacon` keeps `implementation()` +
  `upgradeTo` + `owner()` so dApp checks (`beacon.implementation()`) and
  `launch`'s governance reads keep working; `UpgradeableBeacon` becomes
  deprecated in the link.
- **Two `fakeable` pins.** `markets`' submodule is an older `fakeable` without
  `AuthToken`; G-2 needs the repin before `depositBySig`/`approveWithAuthorization`
  compile.
- **The futarchy branch is unmerged** (t-02d3): plan against `myth/main` and
  land the futarchy PR first or alongside G-4; do not assume it is the base.
- **An address that cannot be preserved is a new deployment.** `BlobGate`
  (prawna) is plain — no proxy slot — so a beacon form is a fresh address and a
  re-point of `GroupRegistry.gateOf` + corelay consumers (a per-repo migration,
  not an upgrade). Same class: every contract whose first proxy form is new.
- **No handoff function today.** `DataRegistry`, `AttestationHub`,
  `LeanProofRegistry`, `MythosCore`, `PaymentGate` have no `transferOwnership`;
  once the core drops `owner` the bootstrap authority is an initialize param, so
  the handoff is a deploy-config value, not a code path.
- **Proof inputs bind the code, not just the state.** A view re-derived from
  calldata + block header alone no longer pins the semantics once the contract is
  a proxy: a proof or attestation over a proxy must include the beacon and the
  implementation address (or its version) as public inputs, and an upgrade is an
  explicit input change. corelay implemented the reader half (`Gate::version()`
  via the EIP-1967 beacon slot, `GateCache::note_version` eviction, persisted,
  `0030af4`); the statement shape lives in the package SPEC (G-1).
- **OQ-1**: should the executor's proposal batch be the *only* way to call a
  governance owner, or may a committee call directly (both are authorities via
  §3/§4)?
- **OQ-4**: name — `eth/utils/governance` vs `eth/utils/gov`; `GovernanceExecutor`
  vs `ProposalExecutor`. Pending review.
- **OQ-5**: should a permissionless beacon be a distinct contract or an
  `OwnedBeacon` with `owner == 0`? The plan keeps both (a distinct
  `PermissionlessBeacon` has no upgrade path in its bytecode at all — stronger
  than "owner is zero").
