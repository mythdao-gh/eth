# PLAN: governance — signed votes, elected committees, and MultiBeacon-governed cores

Status: **G-1 … G-9 complete** · 2026-12-28 · scope: `eth` superproject + `eth-utils` + every repo in the pi-link

Final heads: `deploy` @ `08cc019`, `markets` @ `182138c`, `fakeable` @ `8261bfc`, `sphinc-wallet` @ `4451b43`, `autolift` @ `45ba16e`, `sc` @ `146e766`, `refuje` @ `05830fe`, `wallitify` @ `169049e`; link repos: `blobs` @ `2d47711`, `corelay` @ `152f163`, `steel-restole` @ `5ecb3e7`, `prawna` @ `317e0a0`, `mythos` @ `fdec087` (mpmq no-op, gkgoat-worker excluded as personal).

**2026-12-28 — `eth/utils` split into per-package repos** (`git filter-repo`, full history preserved; `eth/utils` is retired as a read-only history/plan archive): `mythdao-gh/governance` @ `fafd8a2`, `auth` @ `2312d31`, `guard` @ `209dfdf`, `attest` @ `7d28024`, `flow` @ `2be7679`, `wots` @ `4bd8f3b`, `account` @ `83b94a1`, `batchcalls` @ `e3a3311`, `contract-api` @ `7c9f3ca`, `encoding` @ `0e48a56`, `extbuild` @ `4595a0e`, `launch` @ `afc34de`, `private-rail` @ `96fa33a`, `railgun-vendor` @ `1f18260`, `messaging` @ `7e7ba80` (it was already its own repo). **Dependency rule: every `@mythdao/*` dependency pins an exact commit of its own repo** — no `eth-utils#<sha>&path:/pkg`, no sibling-path Foundry remappings, no cross-package `workspace:*`; Foundry consumers use a commit-pinned git submodule (`lib/governance`, `lib/auth`, …). All eth/* consumers migrated and green (markets 55, autolift 90, sphinc-wallet 22, refuje 49, fakeable 22, contract-api 82 js, encoding 35, extbuild 4, launch 6, private-rail 3); mythos (`fdec087`), corelay (`152f163`), prawna (`da6b852`, governance submodule at `fafd8a2`, 144 tests on a fresh clone) migrated; steel-restole vendors a source copy (docs updated to cite `mythdao-gh/governance`); blobvernance migrated (blobs `707513b`; markets-futarchy rebased on `182138c`; 45 forge / 11 JS / 3 Rust green) — **all consumers are now on commit-pinned deps**. Also re-landed blobvernance's stranded PR-3 lean-zk work onto the attest repo as branch `blobvernance/lean-zk` @ `98d716b` (LeanProofRegistry, rv64-emu, rv64 guest/host, lean-host; test adapted to the post-G-7 HubSet fixture; 33 forge + 13 cargo on a fresh clone), merged after blobvernance's review (`c8ca998`, duplicate-import + build-cache fixes) as `148affd`.

**Repo hygiene pass (2026-12-28)**: the split had committed forge build output (`out/`, `cache/`) into seven repos. Untracked it (`git rm -r --cached`) — `out/` and `cache/` are gitignored build output and stale artifacts leaked local paths; `dist/` stays tracked where it is deliberately shipped (contract-api, messaging, encoding, auth/stuff-page). That moved HEADs, so the pins were bumped once more: governance `1410593`, auth `6f3b0b6`, guard `c278378`, attest `ba56ee0`, flow `bebd117`, wots `0c72d09`, account `f82ca52`, batchcalls `9ab83dd`; consumers markets `4294509`, autolift `f526fe3`, sphinc-wallet `902be61`, refuje `15c53e5`, fakeable `417bdd6` (all green: 55/90/22/49/22). Link repos bumped to governance `1410593`: mythos @ `208c398` (68 forge), corelay @ `84cb4f6` (28 forge + 51 cargo + both Anvil tests), steel-restole @ `3ba802c` (82 forge; VENDORED.md records the pin), prawna @ `0613eb7` (also untracked its build output); blobvernance @ `48f6266` (blobs) with markets-futarchy rebased on `4294509` (`852e1df`) — **all link repos now at governance `1410593`** (`fafd8a2`/`a66909f` pins all walked forward; the diff is deletions only). Also: the `bridge-launch` e2e used to write four tracked markets files (`launch.spec.e2e.json`, `launch/launch-31337.json`, `site/ipfs.json`, `site/public/config.json`) and leave the tree dirty — it now snapshots and restores them (launch `e6f21f2`); no tracked `out/`/`cache/` remains anywhere in the workspace.

**Hygiene caveat — a build step is now mandatory before any artifact-reading script.** Untracking `out/`/`cache/` means nothing in a fresh clone has compiled artifacts until `forge build` (or `forge test`) runs. Concretely: `launch`'s `preDeploy` reads `markets/out/MockERC20.sol/MockERC20.json` (via `specDir/pre.artifact` in `launch/src/launch.js`); `deploy`'s anvil e2e copies `eth/governance/out/GovernedProxy.sol/GovernedProxy.json` and `deploy/contracts/out/Batcher.sol/Batcher.json`; corelay's artifact tests rebuild from `out/`; prawna's `packages/e2e/governed.mjs` compile helper reads `contracts/out`. Each already required a prior build in practice, but none asserts it — add a `forge build` (or an existence check with a clear error) at the top of those scripts. Done for the two in this workspace: `launch` @ `454caea` (`preDeploy` now throws `missing build artifact … — run forge build` instead of an ENOENT) and `deploy` @ `12c47a3` (its anvil e2e checks its two artifact deps up front); both suites still green (6 and 21).

G-1 landed (34 forge + 3 JS tests, green): `MultiBeacon` (id => implementation;
per-id + default structures; `registerCore` one-time + gated; `setStructure`
gated by the current `structureOf(id)`; `implementation()` is id 0 only),
`GovernedProxy` (beacon slot + id slot + atomic `initData`), the five structures
(`NullStructure`, `OwnedStructure`, `CommitteeStructure`, `FutarchyStructure`,
`AuthorityStructure`), `IGovernanceAuthority`/`OwnedAuthority`/
`IGovernanceOwner`, `AuthVote` (EIP-712 vote + committee tx, 1271-uniform),
`Committee` (weighted signers, `{signer, sig}` pairs), `GovernanceExecutor`
(propose + execute after a pass), `BeaconRegistry`, `GovernedProxyFactory`, and
`js/readGovernedProxy.js` (`readGovernedProxy`, `idOf`); `spec/SPEC-governance.md`
is the normative document. Next: G-2 (signed votes in markets) + G-5 (deploy
integration).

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
3. **A governance proxy system.** Any contract that **can have governance**
   (it has an upgrade surface, config, or an authority) is a proxy around a
   **permissionless core**; immutable contracts (nothing to govern) are not
   wrapped at all. One **`MultiBeacon`** can serve a **set** of contracts
   (several cores share one beacon), and the beacon carries a **governance
   structure** — a pluggable contract that decides upgrades: **permissionless**
   (nobody may ever upgrade) is just one structure, alongside owned, committee,
   futarchy-executor, and authority structures. Structures are per contract id
   (with a beacon default), so one beacon can accumulate several structures
   over one contract set.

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
| prawna | — | `PrawnaGateway` hand-rolled UUPS (`PrawnaProxy`, owner slot 0); `BlobGate` single `owner` | **gateway address** derives CREATE2 piece addresses + `BlobGit` EIP-712 domain (note: no client reads `version()` — corrected 2026-12-27) |
| corelay | — | `PaymentGate` immutable `_owner`; `StreamRegistry` no owner | gate address is inside the Ed25519-signed binding + gate caches; proofs read views |
| mpmq | — | none — no proxy, no owner, no initializer | **all immutables** (verifier, keyHash, safe, entryPoint); nothing to govern ⇒ not wrapped (§4.3(1)) |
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
- **R-3 — A governance proxy system.** A contract that **can have governance**
  is a **proxy around a permissionless core**; an immutable contract (nothing
  to govern) is not wrapped at all.
  - **cores** carry no `owner`, no `admin`, no upgrade function: state that was
    a constructor/immutable becomes initialize-set storage (ERC-7201); config
    that was owner-gated goes through an injected `authority` (a governance
    object) or is immutable;
  - **one `MultiBeacon` serves a set of contracts** (ids → cores), so several
    contracts share one beacon and one governance decision can move the set;
  - the beacon carries a **governance structure** — a pluggable contract that
    decides `setImplementation`: **permissionless** (`NullStructure`, nobody may
    ever upgrade) is just one structure, alongside owned, committee,
    futarchy-executor, and authority structures; per-id overrides let one beacon
    carry several structures over its set; a structure change is
    structure-gated (permissionless can never be left);
  - a proxy's **address is the identity** (it holds the state, the EIP-712
    domain, the CREATE2-derived helper addresses, the signed bindings); the
    beacon + id + implementation are the proof inputs.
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
  everywhere else: a `FutarchyStructure` on the `MultiBeacon` (owner =
  executor), `IAuthorityModule`'s governor = executor, the committee's
  `elector` = executor.
- A batched proposal is what "sign and send transactions on vote" lands on:
  the vote's signature is consumed on-chain; the decision is the market
  verdict; the pass *sends* `calls` (e.g. `beacon.upgradeTo(newCore)`,
  `committee.setRoster(...)`, a token transfer, a config call).

`FutarchyFactory.create(params)` gains the batch: it deploys both Events
through `EventFactory.createEvent` (unchanged) and the `FutarchyDecision` (now
a `GovernedProxy` instance — §4) wired to the `GovernanceExecutor`.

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
- **The committee is a governance structure.** Its address can be:
  - a `CommitteeStructure` on a `MultiBeacon` (members sign the upgrade call
    the same way they sign any committee tx — `setImplementation(id, next,
    proof)` where the proof is the members' signature set);
  - an `OwnedStructure` whose owner is the committee (its `execute` calls
    `setImplementation`);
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

One package, one spec, used by every repo (the multibeacon/proxy code path is
the same one every dApp verifies against):

```
utils/governance/
  SPEC.md                            normative: MultiBeacon, governance structures, core rules, proof-input binding
  src/MultiBeacon.sol                IMultiBeacon: id => implementation; structure per id (or default); setImplementation(id, next, proof); setStructure(id, next, proof)
  src/GovernedProxy.sol              ERC-1967 beacon slot (= the multibeacon) + id slot; ctor(beacon, id, initData); resolves beacon.implementation(id)
  src/IGovernanceStructure.sol       isAuthorized(id, caller, next, proof) view; canSetStructure(caller, proof) view
  src/structures/NullStructure.sol   "permissionless": never authorizes, never changeable — nobody can ever upgrade
  src/structures/OwnedStructure.sol  one owner address (EOA, executor, committee, authority, …)
  src/structures/CommitteeStructure.sol   weighted signatures (Committee, §3)
  src/structures/FutarchyStructure.sol    the executor after a passed decision (GovernanceExecutor)
  src/structures/AuthorityStructure.sol   IAuthorityModule-shaped predicate
  src/IGovernedProxy.sol             read shape: beacon(), id() (the slot read a dApp verifies against)
  src/BeaconRegistry.sol             optional per-project registry: name => (beacon, id)
  js/readGovernedProxy.js            the shared read-side helper: readGovernedProxy(provider, addr) -> {beacon, id, implementation}
  src/IGovernanceAuthority.sol       isAuthorized(core, caller, selector, data) + feeRecipient (the sc IAuthorityModule shape)
  src/IGovernanceOwner.sol           owner-shaped: execute(address to, bytes calldata data) (a FutarchyDecision is one with no adapter)
  src/OwnedAuthority.sol             multi-tenant: one owner per core (claim keyed by msg.sender)
  src/GovernanceExecutor.sol         the futarchy executor: proposals, call batches, execute(proposalId) after a pass
  src/Committee.sol                  the weighted signer set (§3)
  src/AuthVote.sol                   the EIP-712 vote/committee envelope verification (AuthCore-compatible)
  test/                              multibeacon set + structures, proxy init/upgrade, executor batch, committee weights
```

### 4.2 The MultiBeacon — one beacon, a set of contracts, a governance structure

```solidity
interface IMultiBeacon {
    function implementation(bytes32 id) external view returns (address);   // the core for a contract in the set
    function implementation() external view returns (address);             // IBeacon compat: id 0
    function ids() external view returns (bytes32[] memory);               // the set
    function structureOf(bytes32 id) external view returns (IGovernanceStructure); // per-id override, else default
    function registerCore(bytes32 id, address impl, bytes calldata proof) external; // id unset; default structure's canSetStructure gates it
    function setImplementation(bytes32 id, address next, bytes calldata proof) external;
    function setStructure(bytes32 id, IGovernanceStructure next, bytes calldata proof) external;
}

interface IGovernanceStructure {
    function isAuthorized(bytes32 id, address caller, address next, bytes calldata proof) external view returns (bool);
    function canSetStructure(address caller, bytes calldata proof) external view returns (bool);
}
```

- **A beacon serves a set.** `MultiBeacon` maps `bytes32 id → implementation`;
  **the id string is pinned in SPEC.md: `keccak256(utf8("<repo>.<Contract>"))`**
  (`blobvernance.DataRegistry`, `steel.BatchHard`, `markets.Event`, …; a
  sub-family may use a path, `markets.futarchy.FutarchyDecision`), so the
  deploy config, the dApp helper and every reader agree on the exact bytes.
  Thus **several contracts share one
  beacon** and one governance decision can move the whole set (or one id). A
  `GovernedProxy` stores the beacon (ERC-1967 beacon slot) **and its id**; its
  fallback resolves `beacon.implementation(id)` and delegatecalls the core.
- **The governance structure is a pluggable contract.** `setImplementation(id,
  next, proof)` requires `structureOf(id).isAuthorized(id, msg.sender, next,
  proof)`; `setStructure` requires the current structure's `canSetStructure`.
  Structures: **NullStructure** ("permissionless" — always false, and its
  `canSetStructure` is false, so it can never be left), **OwnedStructure**
  (one owner), **CommitteeStructure** (weighted signatures), **FutarchyStructure**
  (the executor after a passed decision), **AuthorityStructure**
  (`IAuthorityModule`-shaped predicate). Structures are per id with a beacon
  default, so one beacon can carry several structures over its contract set.
- **"Permissionless" is a structure, not a beacon type.** There is one beacon
  contract; the permissionless choice is the `NullStructure` you give it (or a
  set member). A contract that *could* be governed but whose governance is
  "nobody may upgrade" gets a beacon with `NullStructure` — distinct from an
  **immutable contract**, which is not wrapped at all (§4.4).
- **Owner rules.** A structure's authority is a governance object — the
  `GovernanceExecutor` (a passed futarchy decision's batch calls
  `setImplementation`), a `Committee` (weighted signed tx), or an
  `IAuthorityModule` adapter — and may be a plain account only during
  bootstrap, with the handover to a governance object as its own deploy intent.
  **Exception (normative, SPEC):** over an **authorization-critical** core
  (a verifier — anything whose swap would let a proof or signature be
  accepted), the authority must **never** be an EOA, not even during bootstrap
  — an EOA there is the backdoor the §4.3(1) rule exists to prevent. Such a
  core is either not wrapped, gets a `NullStructure`, or a
  `MAYO`/authority-predicate structure (never a key). The same applies to a
  core whose config authorizes **handlers** (mythos `MythosCore.setHandler` —
  registering a handler authorizes `settleTransition` for any statement): the
  authority must be a governance object at initialize, not a bootstrap EOA.
- **The beacon structure and the core authority are different objects.** The
  structure gates `setImplementation`/`setStructure` (code upgrades); the
  core's `authority` gates in-core **config** (e.g. `BatchHard.setVerifier`).
  A deployment may use a `FutarchyStructure` on the beacon and a separate
  authority (an `AuthorityStructure`-backed object) for config — do not force
  both through one structure.
- **`setStructure` is gated by the current structure of that id**
  (`structureOf(id).canSetStructure`), not the default. An id whose structure
  is `NullStructure` is therefore **permanently frozen** — that is the point:
  a contract whose governance says "never upgradeable" cannot be re-governed.
  Changing a per-id override requires the override's own structure to allow it.
- **id 0 is the default, and `implementation()` is id-0 only.**
  `implementation()` (no-arg, IBeacon compat) returns the **id-0**
  implementation; it must not be relied on by a proxy whose id is non-zero (a
  generic `BeaconProxy` over a `MultiBeacon` would silently run id 0's core). A
  `GovernedProxy` stores its id and resolves `beacon.implementation(id)`; a
  single-contract set uses id 0 (e.g. `steel.BatchHard` = id 0).
- **Adding an id is gated too.** `registerCore(id, impl, proof)` is gated by
  the beacon's **default structure's** `canSetStructure` — otherwise adding an
  id would be an unguarded way to mint a new governable contract under the
  beacon. **It reverts if `id` is already set**: registration is one-time, so a
  second `registerCore(id, …)` can never overwrite an implementation without
  going through `setImplementation` (the gated update path). A new id starts at
  the default structure: if the default is `NullStructure` adding an id is a
  freeze by default; if it is a governance structure, adding an id hands the
  contract to that governance.

### 4.3 The core rules (normative for every repo)

1. **A core is for a contract that can have governance.** A contract with
   something to govern — config, an authority, upgradeable state, an upgrade
   surface — is a core behind a `GovernedProxy`. A contract with nothing to
   govern (immutable by design, stateless, a library) is **not wrapped** at all:
   no core, no beacon, a plain deployment (§4.4). "Can have governance" is the
   test; if there is no governance surface, a beacon around it is pure
   indirection (and, for an authorization-critical contract like a verifier, a
   backdoor surface).
2. **No owner/admin in the core.** No `owner`, `Ownable`, `admin`, `onlyOwner`,
   `upgradeTo`, `_authorizeUpgrade`. A core is a permissionless implementation
   shared by many proxies.
3. **Per-proxy config is initialize-set storage.** Constructor arguments that
   differ per proxy or per chain become `initialize(...)` writes into ERC-7201
   namespaced slots (with gaps), called atomically when the proxy is deployed.
   Truly universal constants stay `immutable` only if identical across every
   proxy of the beacon.
4. **Config that used to be owner-gated consults an authority.** The core
   stores an `authority` address (set at initialize, changeable only by the
   authority itself); `require(authority.isAuthorized(address(this), msg.sender,
   selector, data))`. `address(0)` means "no config — immutable".
5. **The proxy is the identity.** State, EIP-712 domain (`address(this)`),
   CREATE2-derived addresses, signed bindings, caches and proof inputs all use
   the proxy address. Anything that hashed the implementation or a core's
   `codeHash` now binds the **beacon's implementation for the id** (a proof
   input, not a constant).
6. **Verification is trustless by beacon.** *A contract's own* code hash is
   the beacon's `implementation(id)` — but a **pinned artifact/program hash**
   (mythos `codeHashOf[programId]`, a zkVM image id, a steel receipt verifier)
   is a different input: it survives an implementation upgrade and stays a
   proof input **alongside** beacon + id + implementation, not replaced by it.
   A dApp/reader reads the ERC-1967
   beacon slot, the proxy's **id**, and `beacon.implementation(id)`, then
   compares against the pinned core for the deployment. **One shared read
   helper ships in the package** — Solidity `IGovernedProxy{beacon(), id()}` and
   JS `readGovernedProxy(provider, addr) -> {beacon, id, implementation}` — so
   no dApp hand-rolls the slot read and a plain (non-proxy) address answers
   cleanly (markets' `verifyEvent` and the futarchy panel become its first
   consumers). Where a consumer attests or proves a
   view (`resolveOf`, `grantOf`, …), the **beacon + id + implementation are
   public inputs** of the statement — "valid under impl X" is reproducible and an
   upgrade is an explicit, visible input change, not a silent re-interpretation
   (corelay's cache binding is the read-side half; the package SPEC owns the
   proof-input half).
7. **A proxy is deployed once per instance**, via the deterministic deploy
   system: `deploy.config.json` gains a `governedProxy` primitive (`beacon`,
   `id`, `initCall` atomically through the `Batcher`), and the project's
   `governance` config lists `{name, beacon, id, core, proxy, structure}`.

### 4.4 What stays plain — immutable contracts are not wrapped

The rule from §4.3(1): **no wrapping of immutable contracts.** A contract with
no governance surface stays a plain deployment; a contract that *can* be
governed but whose governance decides "nobody may ever upgrade" is a
`GovernedProxy` over a `MultiBeacon` with `NullStructure` (a structure, not a
beacon type).

- **The `Batcher`** (deploy) and **libraries** (`WotsC`, `BlobKzg`, `ChunkLib`,
  `Steel`, `BatchCalls` executors, codegen) — no state, no address identity.
- **Pure/stateless contracts** (`MythosInterp`, `KzgBlobScheme`,
  `MerkleCommitment`, `BlobLib`, mpmq's verifiers, steel's `Steel.sol` libs,
  `CallProofDirect`, `MythGas`) — nothing to govern; a beacon would only add
  an impl-swap surface (and, for a verifier, a signature backdoor).
- **Per-user smart accounts** (`utils/account` shell + `AccountProxy`, WOTS+C
  accounts, `sphinc-wallet` wallets, `autolift` Cells, mpmq's
  `MayoAccount`/`Mayo4337Account`/`MayoSafeSigner` + their `MayoAuthorization`
  base): the account's upgrade
  choice is the *user's*, not governance. Their shared **beacons** (e.g.
  `sphinc-wallet`'s `WalletProvider`, `Store`-as-Cell-beacon) are governance
  surfaces and do become a `MultiBeacon`.
- **`extcodecopy` data carriers and their `delegatecall` impls** (mythos
  `LiquidityCodeCarrier` / `LiquidityBranchCarrier` / `LiquidityImplB0/B1`):
  the engine reads the carrier's runtime as a 24-byte entry table and
  `delegatecall`s the impls; a proxy runtime is not a table and a proxy forwards
  a regular CALL, not the delegatecall storage context. Written into the package
  SPEC so nobody wraps them later.
- **Admin-registered handler sets** (mythos `EvmHandler` / `WarpHandler` /
  `ZkHandler`): the governance path is `MythosCore.setHandler(new, true)` — a
  handler is replaced by registration, so a beacon would add a second owner.
- **Ctor-only immutable contracts** (`BlobGitVerifier`, `FutarchyFactory`,
  `BatchHardFactory`, `Steel`, abstract `OpSteel`, `BlobGit`).

---

## 5. Per-repo migration dispositions (the work)

Each row is a PR in that repo; the shared package lands first (§8, G-1).

| repo | contract | today | disposition |
|---|---|---|---|
| `eth/markets` | `Event`, `OutcomeToken` | beacon proxies over `UpgradeableBeacon` | one `MultiBeacon` with ids `Event`, `OutcomeToken` (a set), `FutarchyStructure`/`CommitteeStructure`; `Event` core: add `depositBySig`, drop owner; `OutcomeToken` core unchanged |
| `eth/markets` | `EventFactory`, `Resolver`, `ResolverStake`, `CreditsRegistry` | ERC-1967 proxies, `owner` | `GovernedProxy` + `MultiBeacon` (ids `EventFactory`, `Resolver`, `ResolverStake`, `CreditsRegistry`); cores drop `owner` (authority for config); `Resolver.voteBySig` + `claimTo`; `ResolverStake` repin to `eth/fakeable` (`AuthToken`) |
| `eth/markets` (futarchy) | `FutarchyDecision`, `FutarchyFactory` | plain ctor (branch only) | `FutarchyDecision` core + `GovernedProxy` (id `markets.FutarchyDecision`) — `config()`'s ABI must stay identical (storage rewrite); `FutarchyFactory` plain (no governance); the futarchy panel verifies via `readGovernedProxy` (today it has no beacon read — must add it); batch execution via `GovernanceExecutor`; additive PR to `myth/main` |
| `eth/fakeable` | `FakeableERC20` impls, `UpgradeableBeacon` | beacon proxy | `MultiBeacon` (id `FakeableERC20`); core unchanged (already permissionless); `FakeableFactory` unchanged |
| `eth/sphinc-wallet` | `WalletProvider` (beacon) + `WalletProxy` | beacon proxy | `MultiBeacon` (id `Wallet`, structure = futarchy/committee); keep `salt = keccak256(pubkey)`; `Wallet` core stays user-owned |
| `eth/autolift` | `Store` (beacon for Cells), `StoreProxy`, `FundingCore` | ERC-1967 + `ownable`, `Store` is an `IBeacon` | `Store` core + `MultiBeacon`; **keep** `implementation()` (Cell beacon surface) on the core (it becomes the MultiBeacon's id-0 answer); `FundingCore` core; `CellProxy` unchanged |
| `eth/sc` | `ModularTokenCore` + modules | `PrimedForwarder` facade + `IAuthorityModule` | cores + `MultiBeacon` (a set: core + modules, ids `TokenCore`, `Module:*`); `authority` stays the seam (`GovernanceAuthority`'s governor = executor/committee); keep the forwarder address stable; `ChainConfig` etc. cores |
| `eth/refuje` | `Refuje` + `RefujeProxy` | ERC-1967 UUPS-style, `OwnableUpgradeable` | core (no owner) + `MultiBeacon`; config via authority |
| `eth/utils/auth`, `messaging` | `KeyRegistry`, `GroupRegistry` | plain, no owner | **not wrapped** (no governance surface — §4.3(1)); keep plain; if a governance surface is ever added it becomes a core + `GovernedProxy` with a `NullStructure` |
| `eth/utils/attest` | `AttestationHub` (only) | ctor owner (`setVerifier`), flat storage, no initializer | hub core + `MultiBeacon` (id `attest.AttestationHub`, structure `AuthorityStructure`/`FutarchyStructure` — `setVerifier` is a proof-backend swap); storage rewrite (ERC-7201 + initialize, `recordOf`-style ABI freeze where a struct is returned); **not wrapped**: `AttestationGate`, the verifiers (stateless) |
| `eth/utils/flow` | `FlowDeflator`, `SteelFlowExecutor` | ctor args | cores + `MultiBeacon` (one set); ctor args → initialize |
| `eth/utils/guard` | `CompartmentGuard` | ctor `admin` | core + `MultiBeacon`; `admin` → authority (`repair`/`registerModule`) |
| `eth-utils` deploy | `Batcher` | plain | **exempt** (utility) |
| steel-restole | `BatchHard` only | UUPS + inline proxy + immutable factory | **LANDED `5ecb3e7` (G-8).** Only `BatchHard` wrapped. Core = `Initializable7201` + ERC-7201 slot `0x4e974405…6f00` (`mythdao.batchhard.core.v1`, pinned/verified), ctor `_disableInitializers`, `initialize(board, verifier, bootstrapOwner)` via the proxy's `initData`; UUPS/`_authorizeUpgrade`/`renounceOwnership`/`transferOwnership`/OZ `Initializable` all **removed** (an in-core upgrade path is gone — the core has no upgrade entrypoint, pinned by a low-level-call test). `setVerifier` is a **config** action, separate from the beacon structure: the core's `authority` seam (bootstrap owner while `authority == 0`, then `isAuthorized(this, msg.sender, msg.sig, msg.data)`), `setAuthority` one-shot and `bootstrapOwner`-only (refuses a zero next); `bootstrapOwner == 0` ⇒ never configurable (the old "permissionless build" flavour as a property, not a flag). `BatchHardFactory` stateless, no implementation immutable, `create(board, verifier, owner)` deploys `GovernedProxy(beacon, keccak256("steel.BatchHard"), initCall)` (`createPermissionless` dropped — owner=0 means no bootstrap owner; no ABI to preserve, nothing is deployed). One `MultiBeacon` with `steel.BatchHard` **and `bytes32(0)`** → the same core (id 0 for the IBeacon-compat `implementation()`); deploy order `registerCore` → proxy enforced by `UnknownId`. **not wrapped** (immutable by design — a structure over a verifier is a proof-acceptance backdoor): `CallProofVerifier`, `DirectVerifier`/`ZkVerifier`, `CallProofDirect`, `LightClientAnchor`, `Steel.sol` libs, `BatchHardFactory`, abstract `OpSteel`. `lib/governance/` = vendored copy of the package @ `2ce3463` (source + SPEC) with a `governance/` remapping; no deploy script (SPEC-deploy §6's `governedProxy` primitive + manifest covers it). 25 BatchHard / **82 forge tests** green. |
| prawna | `PrawnaGateway` (+ `BlobGate` on its own beacon/separate id) | hand-rolled UUPS + owner; `owner` on `BlobGate`; no owner on BlobGit | **LANDED `317e0a0` (G-8) — fresh-deployment case (prawna has never deployed anything; no live address, no shim).** `PrawnaGateway` → core (`Initializable7201`, ctor-locked, ERC-7201 slot `0xfde1939f…b200` for `mythdao.prawna.gateway.v1`) behind a `GovernedProxy` over `prawna.Gateway`; `owner`/`onlyOwner`/`authorizeUpgrade`/`transferOwnership` gone; config gate = the authority seam (`authority` + bootstrap owner, `setAuthority` one-shot, `onlyConfig` → `IGovernanceAuthority.isAuthorized(core, caller, selector, data)`). `BlobGate` → same shape on its **own** separate beacon/id `prawna.BlobGate` (slot `0xcaf73211…ed00`; never coupled — one decision must not move both). `PrawnaProxy.sol` **deleted**. The 8 cross-repo frozen selectors unchanged and pinned (`enforced` 0x3f553ed4, `maxAgeOf` 0xff967d16, `blobAnchor` 0xf5d0996b, `blobHashes` 0x76c486b3, `blobLocations` 0xceda4c9b, `liveness` 0x489de77c, `requireLive` 0x4ce5a06b, `requireLivePayload` 0x72edcd1e); state leaves slots 0/1/2. **not wrapped**: `BlobGit`, `BlobGitVerifier`, `BlobKzg`, `ChunkLib`, the create2 pieces. e2e (blob, blobgate, repost, browser both CSP modes, fork) run through `packages/e2e/governed.mjs`. **Also fixed a pre-existing loader bug** the browser e2e surfaced: `chainProviderFromConfig` required 32 bytes more than an ABI `bytes` return carries (64 head + padded data) so every `fetch(bytes32)` failed; two regression tests. **Two notes recorded in SPEC §2 rules 5–6** (`8e96261`): the `registerCore` default-structure gate means a test fixture must own that structure (prawna's `TestBeacon` = the shipped pattern), and `OwnedAuthority.claim` being core-keyed is unavailable to a core migrated in place (fresh deploy claims atomically via the proxy's `initData`) — one more reason to prefer a fresh deploy. 144 Foundry (13 suites), loader 46, repost 5, publisher 3, five e2e proofs green. |
| corelay | `StreamRegistry`, `PaymentGate` | no owner / immutable `_owner` + ctor-set `price = 0.001 ether` | **LANDED `1712ed1` (G-8).** `StreamRegistry` → **not wrapped** (no governance surface: no owner, no ctor, no config; its address is not in the signed binding — a redeploy re-submits the record). `PaymentGate` → core + `GovernedProxy` on a `MultiBeacon` (id `corelay.PaymentGate`, `keccak256("corelay.PaymentGate")`): `_owner` immutable gone, no constructor state, ERC-7201 slot `0x60c0555c…17b00` (`mythdao.corelay.paymentGate.v1`, pinned, never slots 0..2), `Initializable7201` constructor-locked, `initialize(price, owner)` batched atomically as the proxy's `initData` (missed-init = free grants, pinned by `test_uninitialized_proxy_mints_free_grants`), config gate = `IGovernanceAuthority` (`_onlyConfig`), `setAuthority` hands over once and retires the bootstrap owner (`owner()`→0), decision views unchanged (`grantOf`/`grantRecord`/`hasGrant`/`policyEpoch`/`price`), `scripts/deploy-payment-gate.sh` builds the stack, six smokes pass through the proxy. **Explicit new world, NOT the `BeaconResolver` shim** (a plain non-proxy gate has no implementation slot; Anvil-local only → nothing to preserve). Read path unchanged from `730e445`: `Gate::code()` + `read_gate_code` function-first (`beacon()`/`id()` + slot fallback) binds `(beacon, id, implementation)` into the gate cache key; a second core version behind the same id evicts cached grants (`policyEpoch` gates denials only). The old `Gate::version()`/`BeaconGateFixture` note is **superseded** (fixture deleted, tests run against the real `MultiBeacon`/`GovernedProxy`/`BeaconResolver`). 15 PaymentGate + 9 StreamRegistry forge tests, 50 lib, 2 real-artifact anvil tests. **`bumpEpoch` stays config-gated (decided `9ea2719`/`85cbbce`, documented in `docs/GATE-PREFLIGHT-RULES.md`)**: the epoch is an *early* denial-invalidation hint only — denials self-heal at `NEGATIVE_TTL = 15s` regardless of governance (pinned by `a_denial_lapses_without_any_policy_epoch_bump`), and positive grants are bounded by expiry, retracted early only by a structure-approved implementation upgrade (code-identity eviction). A permissionless bump would be pure griefing surface with no safety gain. |
| mpmq | verifiers, accounts/signers | plain, all immutables | **all mpmq contracts not wrapped** (no governance surface — §4.3(1)): wallets are per-user (§4 — `MayoAccount`, `Mayo4337Account`, `MayoSafeSigner`, `MayoAuthorization`), verifiers are stateless proofs (wrapping would move the proven runtime bytes behind `beacon.implementation()` — the address→semantics link weakens — and turn compile-time `bool mayo5` parameter sets into storage); `MayoPrivateSigner`/`MayoNaysayer` excluded outright. If a stateful verifier ever needs governance, only `MayoStoredVerifier` / `MayoChunkedVerifier` with a `MultiBeacon` + ERC-7201 + atomic init + layout test — and for `MayoChunkedVerifier` **bind the beacon id + implementation into the session anchor** (`sessionId` includes `address(this)`; the accumulator is in proxy storage and a mid-session upgrade would change its meaning while the anchor still looks valid), like corelay's gate cache; `MayoStoredVerifier`'s cache is a pure memo (upgrade-safe) |
| mythos | `MythosCore` (+ `Mythos` alias), `MythosDecider`, `LiquidityPeripheral` | `admin` + immutables; `code[]` carriers; ctor-built `_defaultNode[256]` | **LANDED `4510f3a` (G-8).** ONE `MultiBeacon`, three ids: `mythos.MythosCore` (ERC-7201 `mythdao.core.mythosCore.v1` = 0x9279b7ea…550700), `mythos.MythosDecider` (0x5d334192…1d5200; **same structure as the Core — asserted in a test**), `mythos.Peripheral` (template id; each peripheral its own `GovernedProxy` with its own MYTHOS; liquidity state in `mythdao.peripheral.liquidity.v1` = 0xe98c73f7…2a8b900 set by `_initPeripheral`, the peripheral's `initialize` is the proxy initData). `MythosCore` admin + ctor args gone (`Initializable7201`, ctor-locked); `initialize(gasRecipient, gasToken, authority)` atomic via proxy initData; **the 256-level default-node table + `globalRoot = D_256` are written at initialize (~1M gas), missed-init ⇒ globalRoot 0 ⇒ every `openRoot` fails (fail-closed, tested)**. `onlyAdmin` (`setHandler`) → `authority.isAuthorized(this, caller, selector, data)`; **NO bootstrap-owner phase — `initialize` rejects a zero authority, so the handler registry is never a bootstrap EOA**; `setAuthority` refuses zero and is gated by the current authority. `onlyHandler` stays a plain allowlist (NOT authority-gated; a handler settles without the authority — tested). `interp` init-only (re-init reverts). `codeHashOf[programId]` is a **program blob hash**, unchanged by an impl swap — the swap test asserts codeHashOf/isHandler preserved while beacon/id/impl change (program hash alongside, not replaced). `Mythos.sol` kept as the plain-deploy alias: its constructor runs `_initCore` and sstores version 1 into the `mythdao.governance.init.v1` slot so `initialize` cannot be replayed (`_lockImplementation()` overridden for plain deploys; the shared core still `_disableInitializers`). **not wrapped**: `MythosInterp`, `MythosGas`, the `extcodecopy` carriers + `LiquidityImplB0/B1/B2`, the admin-registered handlers (`EvmHandler`/`WarpHandler`/`ZkHandler` — migration = `setHandler`). Read path function-first (`beacon()`/`id()`), then `implementation(id)`. 68 forge (21 new in test/Governance.t.sol) + 62 rust green. |
| gkgoat-worker | `CreativeGate`, `ModelManager`, `ModelWallet` | UUPS + `AccessControl` `owners[]`; custom CREATE2 | **OUT OF SCOPE — user decision 2026-12-28: `gkgoat-worker` is personal, not DAO-owned.** No `MultiBeacon`, no `GovernedProxy`, no governance structure; its existing UUPS + `AccessControl` admin model stays. None of the original disposition (per-id structures, CreativeGate address shim, runtime-code-hash pins) is in scope. |
| blobvernance | `DataRegistry` (only) | ctor owner, flat storage, **no initializers/namespaced storage**; **no `transferOwnership` anywhere** | **LANDED `2d47711` (G-8), in place (no separate `*Core` contract — matches the G-7 recipe).** `DataRegistry is Initializable7201`, namespace `mythdao.core.dataRegistry.v1` slot `0xf96c718b…c34200` (pinned by recomputing the formula), `initialize(hub, authority) onlyInit`, ctor `_disableInitializers` locks the shared impl, **no owner surface** (`owner()` reverts), `setScheme`/`setHub`/`setAuthority` → `authority.isAuthorized(this, msg.sender, msg.sig, msg.data)` fail-closed, `setAuthority` rotation kept (only the current authority can rotate; 0 ⇒ immutable), `recordOf` **ABI byte-identical** (every field pinned at its word index: 0 = `0x20` offset, 1 schemeId, 2 commitment, 3 vh, 4 publisher, 5 publishedAt, 6 availableUntil, 7 archiveURI offset, 8 exists — prawna's 8-field struct keeps decoding), `publish` direct + permissionless through the proxy (`blobhash` is tx-scoped), publish-time `isBlobAnchored` freeze frozen separately so an authority repoint cannot re-judge an existing record. `MultiBeacon` id `blobvernance.DataRegistry`, structure `FutarchyStructure`; **the core `authority` must be a governance object at initialize — never a bootstrap EOA** (`setScheme` decides who answers `verifyOpening` = a proof-acceptance swap). **not wrapped**: `LeanProofRegistry`, `AttestationHub` (belongs to the utils/attest beacon — one beacon per contract), `KzgBlobScheme`/`MerkleCommitment`/`BlobLib`, `FutarchyFactory`. 45 forge (+11 JS, 3 Rust) green. Deploy: `registerCore` then `new GovernedProxy(beacon, id, abi.encodeCall(initialize, (hub, authority)))` in one tx, authority = governance object (no script added; the deploy tool's `governedProxy` primitive covers it per SPEC-deploy §6). |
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
- **No wrapping of immutable contracts.** A contract with no governance surface
  stays a plain deployment; a contract that can be governed but whose governance
  is "nobody may ever upgrade" is a `GovernedProxy` over a `MultiBeacon` with a
  `NullStructure` (a structure, not a beacon type).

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
  in a concrete subclass), and `CallProofDirect` (no state/config — nothing
  to govern, not wrapped);
  **load-bearing**: `LightClientAnchor` (consumers pin `anchors[configID]`,
  seed-only-once ⇒ a re-deploy loses the seeded anchor — same class as
  prawna's gateway), while `CallProofVerifier`/`DirectVerifier`/`ZkVerifier`
  are only registered in a mutable `isVerifier` mapping (a re-deploy is a
  re-registration); no EIP-712 domain anywhere. Precision: of the 10
  immutables only **5 are per-instance config** (imageId/receipts,
  policy/callProof, optimismPortal); `BatchHardFactory.implementation` stays
  immutable.
  Re-read of 2794f47 (same day): **correction** — `CallProofVerifier` is
  immutable-by-design (receipts + imageId, no `next` param; swapping it would be
  a receipt-acceptance backdoor), same for `DirectVerifier`/`ZkVerifier`
  (immutable policy/callProof) and `LightClientAnchor` (ownerless protocol:
  `seed` permissionless-once + receipt-gated `advance`) ⇒ **the only governable
  contract is `BatchHard`** (§5 row rewritten: everything else not wrapped).
  `BatchHard.setVerifier` moves from `onlyOwner` to the core's `authority` (a
  config action) — and **the core's authority and the beacon's structure are
  different objects** (FutarchyStructure on the beacon, the authority for
  `setVerifier`), now a §4.2 rule. OQ-6: one beacon, one id (`steel.BatchHard`).
  OQ-7: no per-id override; but `setStructure(id, …)` must be gated by the
  **current** `structureOf(id)` (not the default) so a `NullStructure` override
  is permanently frozen — now a §4.2 rule; and id 0 is the IBeacon-compat
  default (§4.2).
- **prawna (t-596f)**: `PrawnaGateway` + `PrawnaProxy` hand-rolled UUPS (owner
  slot 0; `version` exists but **no client reads it** — see the correction
  below); `BlobGate` `owner`; `BlobGit` /
  `BlobGitVerifier` no owner, immutables. **Main blocker: the gateway address
  is CREATE2-derived pieces' deployer and BlobGit's EIP-712 domain** — a new
  proxy address breaks published content. ⇒ the `BeaconResolver` shim keeps the
  address; a fresh deployment is a new content world. Wants the shared beacon,
  a governance-owner adapter with the `onlyOwner` call shape, AuthCore instead
  of its own `SigCheck`.
  Follow-up reply (same day): corrections — `BlobGit` is **never wrapped** (no
  governance surface; a structure that could swap it is a backdoor over who may
  push to a repo — the mpmq argument); `BlobGitVerifier` is stateless with
  **per-chain immutable** config (plain; a beacon would move them to storage for
  nothing); ChunkLib pieces are data carriers, stay plain. **The shim hazard**: the gateway's `PrawnaProxy` runtime is a fixed
  ERC-1967 stub, so a `BeaconResolver` cannot be new proxy bytecode — it must be
  a new implementation installed in `IMPLEMENTATION_SLOT` through the existing
  UUPS `upgradeTo`; the old logic gates the transition, then the beacon owns
  upgrades and the old slot is cleared (never two authorities). **Correction
  (same day): the loader does NOT read `version`** (grep of packages/loader,
  publisher, e2e and Foundry tests: no `version()` read, no ERC-1967
  detection) — prawna fixed the contract comment and D-6 (`74163b6`). The
  earlier "core must bump `version` or the loader's staleness detection dies"
  requirement is **withdrawn**: nothing breaks if the core does not bump it; it
  stays an informational signal a reader could watch (the plan must not carry a
  false dependency into G-8). MultiBeacon fit: **one id `prawna.Gateway`**; `BlobGate` on a separate
  beacon/id so a single decision does not move both; the resolver **stores the
  id in a storage slot set at migration** (not an immutable in the shared
  implementation — one implementation per id otherwise). **Load-bearing**: the gateway address (CREATE2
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
  config immutable. **A structure that could swap a verifier voids the
  post-quantum guarantee** (the verifier is the authorization). ⇒ not wrapped;
  `keyHash`/`safe`/`entryPoint` are genuine immutables (moving them to storage
  is a regression); `MayoPrivateSigner` and `MayoNaysayer` excluded. Wants a
  sealed/permissionless structure, a MAYO-authorized governance-owner (no ECDSA
  in the control path), AuthCore with a MAYO hook, and a CREATE2 governed-proxy
  factory with per-instance immutable args (or initializer).
  Follow-up reply (same day, review): asks for **all mpmq contracts exempt** —
  (a) the per-user wallets are §4 per-user accounts (out of scope), (b) the
  verifiers: a `NullStructure` beacon gives **zero capability** (no owner, no
  upgrade), costs a delegatecall + cold beacon SLOAD per verification, and
  **loses the artifact property** (the proof story is about the exact runtime
  bytes at the deployed address; behind a proxy the proven bytes move to
  `beacon.implementation(id)`, a weaker link), and the two MAYO parameter sets
  are compile-time constants (`bool mayo5`), not mutable config. **Load-bearing**
  (not yet live — nothing deployed): the verifier address is pinned immutable in
  every wallet (`keyLength`/`proofLength` snapshotted at wallet construction),
  `address(this)` is inside three digests (`MAYO-ACCOUNT-v1` callDigest,
  `MAYO-SAFE-v1` signingDigest, `MayoChunkedVerifier.sessionId`), `keyHash`
  binds the account identity, and `safe`/`entryPoint` are pinned. Only
  `MayoStoredVerifier`/`MayoChunkedVerifier` (real storage) could defensibly be
  a `GovernedProxy` (NullStructure) + ERC-7201 + atomic init later.
  Re-read of 2794f47 (same day): no breakage; `MayoAuthorization` added to the
  §4.4 per-user list; asks that the §4.2 owner rules say an
  **authorization-critical core's authority must never be an EOA, not even at
  bootstrap** (written in as a normative exception + the MAYO/authority-predicate
  structure as the only safe governance object there); notes that a
  `MayoChunkedVerifier` proxy needs the beacon id + implementation bound into
  the **session anchor** (the accumulator lives in proxy storage; a mid-session
  upgrade would change its meaning while the anchor still looks valid) — added
  to §5; `MayoStoredVerifier`'s cache is a pure memo (upgrade-safe). OQ-6: per
  project ids fine, two ids if the stateful verifiers ever move (different
  layouts/cadences); OQ-7: none — nothing on a beacon; if that changes, an
  AuthorityStructure (MAYO-authorized predicate) is the only structure wanted.
- **mythos (t-7e8e)**: `MythosCore.admin`, `MythosDecider.admin` (no
  transfer), `setHandler` as the actual upgrade surface; handlers/peripherals
  immutables; `code[]` carriers read via `extcodecopy` (address20‖selector4)
  **cannot be beacon proxies**; `MythosLibrary` hashes `address(this)`
  (fine under a proxy); no governance code. ⇒ cores + `MultiBeacon` (a set:
  core + decider + peripherals), immutables → storage, admin → authority,
  carriers stay plain; storage-layout freeze + layout test. Follow-up reply (same day) adds the exemptions (§4.4):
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
  owners[] / futarchic), CREATE2 governed-proxy factory + versioned salt,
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

Carried into the design: the `MultiBeacon` + governance-structure shape (one
beacon per contract set, the structure a pluggable contract), the
`execute(address to, bytes calldata data)` owner interface, `AuthCore`-based
envelopes everywhere (no fifth signature scheme), the CREATE2 governed-proxy
factory + versioned salt, "immutable contracts are not wrapped" as the §4.3(1)
rule (which subsumes every exemption the terminals asked for), and a
storage-layout test per repo.

---

## 8. Milestones

| id | milestone | done when |
|---|---|---|
| G-1 ✅ | **`eth/utils/governance` package** (`MultiBeacon`, `GovernedProxy`, `IGovernanceStructure`, the structures `NullStructure`/`OwnedStructure`/`CommitteeStructure`/`FutarchyStructure`/`AuthorityStructure`, `BeaconRegistry`, `IGovernanceAuthority`/`OwnedAuthority`/`IGovernanceOwner`, `AuthVote`, `Committee`, `GovernanceExecutor`, `SPEC.md`) | forge tests: one beacon serving a set (ids, per-id + default structures), `setImplementation`/`setStructure` structure-gating (NullStructure never authorizes and can never be left), proxy init/upgrade, executor batch atomicity + replay, committee weighted threshold + roster-only-by-elector, AuthVote windows/nonces/1271; **`SPEC.md` defines the proof-input binding**: a decision/attestation over a proxy names `(beacon, id, implementation)` (or the implementation version) as public inputs, so a reader/proof that re-derives a view from calldata binds the code it ran against |
| G-2 ✅ | **signed votes in `markets`** (`Event.depositBySig`, `Resolver.voteBySig`, `claimTo` + `cancelAuthorization`/`authorizationState`, `src/SignedVote.sol` EIP-712 domain+nonce, `lib/fakeable` repinned to the `AuthToken` commit, remapping `@gkgo-auth`) | landed `e88c4b8` in `markets`: 7 new tests (relayed deposit credits the signer; replay/expired/tampered/canceled refused; 1271 smart signer; resolution cutoff; relayed vote casts; `claimTo` pays a third-party address; wrong round/signer refused), 37/37 green |
| G-3 ✅ | **committees elected by futarchy** (`Committee` + `GovernanceExecutor` + `FutarchyFactory`/`FutarchyDecision` batch) | landed: `GovernanceExecutor` @ `3e7d9c5` in `eth-utils` (`record(id)` permissionless re-read of `passed()`, binds the decision's `payloadHash` against the batch, reentrancy guard) + `markets` @ `a2234c5` (`FutarchyDecision.payloadHash()` / `passed()`; `FutarchyFactory.Params.payloadHash`). 3 new tests: a passed decision's batch elects a roster (6000/4000, threshold 6000) and the elected members' weighted signatures run a tx; a payload mismatch is refused; a failed decision cannot elect or execute. `markets` 51/51, `governance` 40/40 |
| G-4 ✅ | **futarchy branch merge** (blobvernance `FutarchyDecision`/`FutarchyFactory`/site readout onto `main` + the batch/signed-vote additions) | **merged** `blobvernance/futarchy` onto `main` (FutarchyDecision/FutarchyFactory/test/Futarchy.t.sol + the dApp readout `site/src/futarchy.ts` + e2e) and extended with the batch (`payloadHash`). `site` build green, `node e2e/futarchy.test.mjs` → `futarchy e2e: OK` |
| G-5 ✅ | **deploy integration** (`governedProxy` primitive in `eth/deploy`; `governance` manifest `{name, beacon, id}` validated; `initCall` into the proxy ctor; `governanceId` = keccak256(utf8)) | landed `01721c8` in `mythdao-gh/deploy` (plan tests 19/19: CREATE2 prediction of the proxy initcode, beacon/id required, manifest validation, duplicate-id refusal, `${param}` beacon). Also landed `02b10e4`: the anvil end-to-end (structure → MultiBeacon → registerCore → CREATE2 GovernedProxy at its predicted address → `bump()` through the core → `beacon()/id()/implementation(id)` → `setImplementation` moves the live proxy keeping state) and `deploy check` now reads the governance tuple (`beacon/id/implementation(id)`, function-first with slot fallback) and fails closed (`drifted (governance identity changed)`) if a proxy no longer reports the planned beacon+id. 20/20 deploy tests. Ordering rule recorded in the SPEC: `registerCore` first, then any `GovernedProxy` for that id (a proxy deploy against an unregistered id reverts `UnknownId`). |
| G-6 ✅ | **migration wave 1** (this workspace: markets, fakeable, sphinc-wallet, autolift, sc, refuje) | **landed so far**: `markets` @ `6b4c68c` — one `MultiBeacon` for the whole set (ids `markets.Event`, `markets.OutcomeToken` as a set + `markets.EventFactory`/`markets.Resolver`/`markets.ResolverStake`/`markets.CreditsRegistry`), `EventFactory` mints `GovernedProxy`s over the beacon+ids instead of `UpgradeableBeacon`/`BeaconProxy`, `EventFactory`/`CreditsRegistry` gain the `authority` seam (`IGovernanceAuthority.isAuthorized(this, caller, msg.sig, msg.data)` also satifies the owner gate, `setAuthority` owner-gated, bootstrap `owner` still allowed to hand over) and `Deploy.s.sol` rebuilt around `MultiBeacon`+`GovernedProxy`; 55 tests incl. 4 new `test/Governance.t.sol`. `fakeable` @ `d1740e1` — `FakeableFactory(IMultiBeacon beacon, bytes32 id)` mints `GovernedProxy` instances, id `fakeable.FakeableERC20`; 22 tests. `sphinc-wallet` @ `550f269` — `WalletProvider` builds a `MultiBeacon` (id `sphinc.Wallet`) with an `OwnedStructure` it hands to `initialOwner`; `WalletProxy` is a `GovernedProxy` still `CREATE2(pubkey)`; `implementation()`/`structure()` reads added; 22 tests. `autolift` @ `6000685` — `AutoliftBeacon` builds the `MultiBeacon` set (ids `autolift.Store`/`autolift.Cell` + **id 0 = the Cell core**, keeping the old IBeacon `implementation()` surface), `StoreProxy`/`CellProxy` are `GovernedProxy` (Cell still `CREATE2(pubkey)`), `Store` loses `Ownable` and the in-core `upgrade` (i.e. the swap goes through the beacon structure), the config gate is the `IGovernanceAuthority` seam; 90 tests. `sc` @ `9b282c3` — `Token`'s `onlyOwner` config becomes an `authority` seam (`GovernanceAuthority`'s governor is the governance object; the owner is bootstrap-only and hands over via `setAuthority`); 117 tests. `refuje` @ `8a0bdb2` — `RefujeBeacon` (id `refuje.Refuje`), `RefujeProxy` is a `GovernedProxy`, the core loses `Ownable` + the in-core `upgrade` (impl locked in the ctor), the web artifact generator + deploy panel deploy the beacon set then the proxy; 49 forge + panel tests. **G-6 wave 1 complete: all six repos migrated.** |
| G-7 ✅ | **migration wave 2** (utils: attest, flow, guard) | landed `eth-utils` @ `2ce3463`: **`AttestationHub`** — ERC-7201 layout at `mythdao.attest.hub.v1` (slot `0x5b0eee2e…900`, pinned by an ERC-7201 derivation test), `initialize(verifier, owner)` `onlyInit`, `_disableInitializers` ctor, `setVerifier` behind the authority seam, `setAuthority`; **`SteelFlowExecutor`** — immutables (verifier, imageId) → ERC-7201 storage at `mythdao.flow.executor.v1` (`0xc8a933b0…c00`), `initialize`, `setVerifier` authority-gated, `executeProven` reads storage; **`CompartmentGuard`** — `admin` immutable → ERC-7201 authority seam (`mythdao.guard.compartment.v1`, `0x6bee3031…f800`), `modules`/`moduleIds`/`execLocked` in namespaced storage with getters (ABI preserved), `initialize`, ctor-locked implementation. 3 new governance suites; `utils` gate green; `KeyRegistry`/`GroupRegistry` stay plain |
| G-8 ✅ | **link wave** (steel-restole, prawna, corelay, mpmq, mythos, blobvernance — each via its terminal; **gkgoat-worker excluded: personal, not DAO-owned**) | recipe + per-repo dispositions sent to all 7 terminals (2026-12-28). **Closed no-op**: mpmq (all contracts not wrapped — confirmed, recorded in their docs/governance.md @ `1329247`), gkgoat-worker (excluded). **prawna**: row corrected to a fresh-deployment case (never deployed ⇒ clean `GovernedProxy`, no `BeaconResolver` shim). **Landed on our side**: deploy SPEC §6 + `structure` field (`08cc019`), markets/site `verifyEvent` on the shared function-first read path + `governed-read` test (`7307b98`). **PRs reviewed + approved**: blobvernance (`2d47711`, DataRegistry in place — 45 tests), corelay (`1712ed1`, PaymentGate behind a GovernedProxy — 24 tests, explicit new world not the shim; `bumpEpoch` stays config-gated, decision at `874d150`), steel-restole (`5ecb3e7`, BatchHard core + id-0 compat — 82 tests), prawna (`317e0a0`, Gateway + BlobGate fresh-deploy cores, no shim — 144 tests), mythos (`4510f3a`, three ids on one beacon, authority-only `setHandler` — 68 forge + 62 rust). **G-8 COMPLETE: all six link repos landed and reviewed** (mpmq no-op, gkgoat-worker excluded as personal). |
| G-9 ✅ | **cleanup** | **upgrade surfaces gone everywhere** (`grep` clean of `UUPSUpgradeable` / `_authorizeUpgrade` / `UpgradeableBeacon` across markets, fakeable, sphinc-wallet, autolift, sc, refuje, attest, flow, guard, blobs, corelay, steel-restole, prawna, mythos). **Read path unified**: `deploy check` reads `beacon()/id()/implementation(id)` (function-first, slot fallback) and fails closed on governance-identity drift; markets/site `verifyEvent` + admin panel use the shared helper (admin reads a MultiBeacon per id: implementation, structure owner, `setImplementation`; `governedProxy` rows show the identity) — no `UpgradeableBeacon.upgradeTo(address)` form remains; launch `governance` record handles the MultiBeacon shape (per-id rows + structure owner, `governedProxy` identity). **Docs**: governance README carries the 7-step migration recipe + current counts (40 forge / 5 js); SPEC §2 rules 5–6 record the fixture and `OwnedAuthority.claim` notes; deploy `SPEC-deploy.md` §6 documents governed proxies; every link repo has its own `docs/governance.md`. **Tests at close**: governance 40 forge + 5 js; deploy 21; markets 55; fakeable 22; sphinc-wallet 22; autolift 90; sc 117; refuje 49; utils gate green; blobvernance 45 (+11 js, 3 rust); corelay 24 forge + 50 lib; steel-restole 82; prawna 144 + loader 46; mythos 68 + 62 rust. |

Order: G-1 → G-2 → G-3 → G-4 → G-5 → G-6 → G-7 → G-8 → G-9 (G-6/G-7 can
overlap once G-5 lands; G-8 starts with the terminals that replied).

---

## 9. Risks and open questions

- **Immutables → storage is the real cost.** Every repo has constructor args
  that become initialize-set storage (steel's 5 per-instance config fields,
  mythos's 5, mpmq's `keyHash`/`safe`/`entryPoint`). The migration must freeze storage layouts per
  core and add a layout test; a per-proxy `initialize` must be atomic with the
  proxy deploy (the `Batcher`'s `initCall`).
- **"Core" is a storage rewrite, not a wrapper.** The blobvernance contracts
  (`DataRegistry`, `AttestationHub`) are flat-storage constructor contracts
  with no initializer and no namespaced storage: converting them to ERC-7201 +
  `initialize(...)` is a per-contract refactor, and any struct returned by a
  view (`recordOf`'s 8-field `Record`, `FutarchyDecision.config()`) must keep a
  **byte-identical ABI** across the rewrite (prawna reads `recordOf` as a
  struct). Size G-8 PRs accordingly.
- **A contract lives on one beacon.** An id is unique per beacon, but two
  beacons must never both claim a contract (`AttestationHub` is a utils/attest
  contract; blobvernance's beacon carries only its own `DataRegistry`). The
  `BeaconRegistry` records the one place each contract's id lives.
- **Initialize-time constant tables.** mythos's core computes a 256-level
  `_defaultNode` subtree table + `globalRoot` in its constructor (~1M gas);
  under a proxy those move into `initialize` and must be in the atomic init
  batch, or `globalRoot` is 0 and every root operation fails. Not every ctor
  body is a param list — count derived initial state in the deploy sizing.
- **The read helper is function-first.** `readGovernedProxy` calls the proxy's
  `beacon()`/`id()` and falls back to the slot read, so a `GovernedProxy` and a
  `BeaconResolver`-migrated legacy proxy both resolve (`isProxy: true`). A
  storage-only read would see zeros on a resolver (beacon/id are immutables) —
  and the `IMPLEMENTATION_SLOT` keeps pointing at the resolver forever, so a
  core that hashes its own runtime sees the resolver, not the core; bind
  `beacon.implementation(id)` (never the raw slot).
- **Never clear the implementation slot on migration.** A migrated UUPS proxy
  keeps the resolver in its ERC-1967 implementation slot: a zeroed slot makes
  every delegatecall to a codeless address *succeed* with empty return data — a
  silent no-op on every write (worse than a revert). `BeaconResolver` is the
  shipped shim for this (prawna, gkgoat-worker `CreativeGate`).
- **One authority per gate: AuthorityStructure passes `(id, next, proof)`.**
  An authority that only saw `(subject, caller, selector, proof)` could not bind
  an approval to one id / one next implementation (a signature for "X → A" would
  authorize "X → B"). `AuthorityStructure` now forwards `abi.encode(id, next,
  proof)` (upgrade) / `abi.encode(id, proof)` (structure change); `canSetStructure`
  takes `id`.
- **`AuthVote` is a new EIP-712 domain.** Adopting it for an existing signature
  domain (e.g. prawna's `BlobGit` `SigCheck`) invalidates existing signatures —
  it is opt-in per contract; old domains stay as they are.
- **`OwnedAuthority.claim` is msg.sender-keyed.** A core must claim at
  initialize (delegatecalled from the proxy, so `msg.sender` is the proxy) —
  the atomic init path, like `GovernedProxy`'s `initData`.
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
- **A mutable structure over a security-critical core is a backdoor.**
  mpmq's verifier is the authorization: a structure that can swap it can accept
  any signature. Rule: an authorization-critical core is either **not wrapped**
  (immutable by design, the §4.3(1) default) or gets a `NullStructure` (nobody
  may ever upgrade); where a structure is needed it must itself be a governance
  object (futarchy/committee/MAYO-authorized authority), never a key.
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
  carrier's runtime with `extcodecopy` (address20‖selector4); a proxy runtime is
  not a selector table, and a proxy forwards a regular CALL (not the delegatecall
  storage context) so the impls stay plain too. The contract that does the
  `delegatecall` can be a proxy; the carriers/impls are immutable contracts and
  so not wrapped (§4.3(1), stated in the package SPEC).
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
  `governedProxy` primitive and the `beacon`/`id`/`core`/`proxy`/`structure`
  manifest; the deploy state is per-chain; existing `launch.spec.json`
  `governance` entries gain `beacon`/`id`/`core`.
- **Old `UpgradeableBeacon` consumers.** Markets, fakeable, sphinc-wallet use
  OZ `UpgradeableBeacon`. `MultiBeacon.implementation()` (no args, id 0) keeps
  the IBeacon read working for a single-contract set; `launch`'s governance
  reads (`owner()`) move to reading `structureOf(id)`; `UpgradeableBeacon` is
  deprecated in the link. Where one beacon served a single contract today, the
  move to `MultiBeacon` is the id-0 set.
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
- **Bootstrap ordering.** With a production default (`FutarchyStructure`), no
  id can be registered until a passed decision: construct with an
  `OwnedStructure(deployer)` default → `registerCore` every id → hand the
  default/per-id structure to the governance object → the deploy check asserts
  `structureOf(id)` is the governance object (not the bootstrap owner). A Null
  default beacon can never register an id. `GovernedProxy`'s ctor reverts
  `UnknownId` on an unregistered id (a codeless delegatecall would silently
  "succeed").
- **`BeaconRegistry` is not a trust source.** It is an admin-written index; a
  dApp verifies by reading the proxy's own beacon slot + id
  (`readGovernedProxy`), never by name.
- **OQ-1**: should the executor's proposal batch be the *only* way to call a
  governance owner, or may a committee call directly (both are authorities via
  §3/§4)?
- **OQ-4**: name — `eth/utils/governance` vs `eth/utils/gov`; `GovernanceExecutor`
  vs `ProposalExecutor`. Pending review.
- **OQ-5**: resolved by the change — there is one `MultiBeacon`, and
  "permissionless" is the `NullStructure` (a structure), not a beacon type. A
  `NullStructure` returns false for every upgrade and for every structure change,
  so it can never be left; an *immutable contract* (no governance surface) is
  not wrapped at all.
- **OQ-6**: id naming and granularity — one `MultiBeacon` per project (ids
  `project.Contract`) vs per family (e.g. one for markets' Event+OutcomeToken,
  another for its factory/resolver/credits). The plan leans one per project
  with per-id structures, splitting only where the upgrade cadence differs.
- **OQ-7**: structure granularity — a per-id `CommitteeStructure` for a
  high-value contract while the beacon default is a `FutarchyStructure`; the
  default-vs-override mechanism supports it, the deploy config must name which.
