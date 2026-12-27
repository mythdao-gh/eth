# PLAN: `mythdao-deploy` — a resumable, deterministic deployment system

Status: **implemented** · 2026-12-26 — repo `mythdao-gh/deploy` (`@mythdao/deploy`),
private; state files live in each project repo (per the user's decision:
`<project>/deploy-state/<chainId>/<project>.json`).

Built: EIP-7997 factory math + CREATE2/CREATE3 (`src/deterministic.js`); the
assembly `Batcher` + Solidity `BatcherRef` (`contracts/`), 3 forge tests
(equivalence, CREATE3 address, atomic init); the state file
(`src/state.js`), config/chain table (`src/config.js`), planner
(`src/plan.js`), signers/connection (`src/wallets.js`: key, EIP-1193/EIP-6963,
WalletConnect, floret), runner (`src/run.js`), CLI; 13 node tests incl. an
anvil e2e (predicted == on-chain for CREATE2 + CREATE3, resume skips done
intents); `spec/SPEC-deploy.md`. Halmos is not installed on this machine — the
`checkEquivalence` function is in `contracts/test/BatcherEquivalence.t.sol` and
runs under `halmos --function check` once installed (D-2 remainder).

A **separate repo**, `mythdao-gh/deploy` (the `eth` workspace's per-project repos are
independent; this one is a new tool, not a contract package). Goal: deploy contracts
like a build system — to Ethereum, Base, Arbitrum (mainnet + testnets), with state in
a git-safe file, resumable by any wallet (e.g. after a top-up), deterministic
addresses, any of the "raw key / floret / web" signers, and permissioned or
permissionless contracts. **No Railgun support.**

## 0. Research findings (pinned)

### 0.1 Deterministic deployment — EIP-7997 is the one to use

**EIP-7997 "Deterministic Factory Contract"** (Last Call, deadline 2026-11-01; authors
frangio, nerolation, Arachnid/Nick Johnson, jochem-brouwer) makes the canonical
minimal CREATE2 factory a **chain property**:

- `FACTORY_ADDRESS = 0x4e59b44847b379578588920cA78FbF26c0B4956C`, runtime bytecode
  **69 bytes** (the smallest and oldest of the deployers; a "predeploy" in the
  Amsterdam/Bogotá gas schedule and in OP-Stack chains):

  ```
  0x7fffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffe03601600081602082378035828234f58015156039578182fd5b8082525050506014600cf3
  ```

- Calldata convention: `salt (32 bytes) || initcode`; the value is forwarded; the
  address is returned in exactly **20 bytes** (no padding); failure reverts empty;
  `CALLDATACOPY` underflow on <32-byte calldata reverts (no accidental deployment).
- Deployed by Nick's method (keyless one-time tx, `r=s=0x2222…`, no key exists) — so
  it is *permissionless and permanent*, unlike the Safe Singleton Factory (a managed
  key, now deprecated for PQ reasons) or CreateX (11838 B) / create2deployer (1584 B,
  2731 B on Arbitrum).

**Measured 2026-12-26** with `eth_getCode` on all six target networks: the 69-byte
canonical runtime is present at `0x4e59…956C` on chain 1, 8453, 42161, 11155111,
84532, 421614 — so no bootstrap is needed on any target. The deployer's "smaller"
proposition is literal: 69 B vs CreateX 11.8 KB, create2deployer 1.6–2.7 KB, Safe
69 B (but keyed).

Consequences the system must honour:

- **CREATE2 addresses depend on the initcode**, so per-chain constructor arguments
  change the address. Two primitives answer it (§2.3): constructor-free contracts
  deploy with CREATE2 and share one address; **any contract whose constructor args
  differ per chain deploys with CREATE3** (factory → ephemeral proxy → CREATE, nonce
  1), whose address depends only on the factory, salt and proxy — so it is shared
  across chains as well.
- Front-running: EIP-7997's own security note says a deployment whose initcode reads
  `ORIGIN`/`NUMBER`/etc. can be front-run with attacker parameters. Our contracts are
  fixed-initcode and constructor-free; any initializer is called atomically in the
  same tx (`salt || initcode` cannot include a call — so the **assembly batcher**
  (§2.3) is the deterministically deployed contract that CREATE2s/CREATE3s and then
  initializes in one tx).
- `predeploy` on future forks is automatic: the factory is already there.

The `deploy` package therefore wraps exactly this factory: **`0x4e59…956C`, 69-byte
runtime**, plus one primitive per contract class the inventory found (§0.4):

- **Chain-independent initcode** (constructor-free): **CREATE2**,
  `salt = H(project, contract, version)` — one address on every chain.
- **Per-chain args** (owner, verifier, hub, gas token): **CREATE3**,
  `salt = H(project, contract, version)` — the address depends on the factory, salt
  and the ephemeral proxy, not on the initcode, so it is the *same* address on every
  chain even though the constructor arguments differ (§2.3).

`salt` never includes `chainId`. `version` is a **content hash** of the built
initcode (metadata included), so a rebuild of different bytecode under the same
version is a different release (new salt) — not a silent redeploy. `salt` is always
a hash — never a raw token — so it cannot be guessed or consumed by a third party,
and the *contract* (not the deployer) chooses the version. A redeploy of the same
version is a no-op (the address already has code / the proxy exists) or a hard
error if the existing code differs.

### 0.2 The pi-link "link"

pi-link is the local agent network (`link_list`/`link_send`/`link_compact`, shared
files, no locking). For a deployment system "across the pi-link" means the plan is
**file-coordinated, agent-safe**: several terminals (and humans) can drive the same
deployment state file concurrently, and pi-link is the transport for
"who is doing what". Concretely:

- **Shared files, no locks** (pi-link's own doc): so the state file must be safe
  without locks — atomic write-temp-rename, one file per `(chain, project)`, and a
  **content-addressed claim** rather than a mutex: each deploy step is keyed by
  `intentId = keccak256(chain, project, contract, version, salt)`; an intent is
  appended (never edited) and a step is "done" only when its receipt (tx hash +
  receipt + bytecode hash) is appended. Two writers racing the same intent both
  produce a tx; only the first lands (CREATE2 refuses the second) — so the race is
  **idempotent by construction**, not by lock. The state file is a log of intents
  and receipts, replayable by anyone.
- **pi-link messages** are the human coordination layer: "chain 8453 is funded, take
  the Base intents"; a terminal that finishes a step can `link_send` the next one.
  Nothing in the state file depends on pi-link being up (the file is the truth; the
  link is the notification).

### 0.3 The existing code this replaces / absorbs

| today | what it does | disposition |
|---|---|---|
| `eth/utils/launch` | `runLaunch(spec)`: forge script deploy via a **private key**, funding (anvil top-up, UniV2 swap, bridge), config merge, IPFS publish | **superseded** — its funding logic moves in as one signer/funder; its forge-script deploy is replaced by intent-driven deterministic txs |
| `eth/sc/src/deploy.ts`, `script/Deploy.s.sol`, `deploy.sh` | CreateX `deployCreate2` + Relay top-up, 4 chains | replaced; CreateX → EIP-7997 factory (and the address math changes: no `keccak256(salt)` guard, 20-byte return) |
| `eth/utils/contract-api/src/core/deploy.ts` | `CANONICAL_CREATE2_FACTORY = 0x4e59…` already (good), `deployCall`/`withCounterfactualDeploy` | reuse the address constant and the counterfactual math; the deploy *system* is the new repo |
| `eth/utils/private-rail`, `eth/utils/contract-api/src/railgun/*`, `railgun-vendor/*`, sphinc-web's railgun asset, floret's private rail | **RAILGUN** | **removed** (§5) |

### 0.4 Inventory — what the link owns (replies 2026-12-26)

Six terminals replied to the coordination request (`link_send`), plus the firestorm
repos this terminal can read directly. One table row per repo; "per-chain args" —
constructor arguments that differ per chain (the thing that breaks a same-address
CREATE2); "flow today" — what exists to migrate.

| repo (owner) | contracts | perm. | per-chain args | flow today |
|---|---|---|---|---|
| `firestorm/eth/sc` (this terminal) | `Token` + Axelar adapter + `PrimedForwarder`; `ChainConfig` | perm. (owner handed off) | **none** (constructor-free; owner set post-deploy) | `deploy.sh` + `script/Deploy*.s.sol` via **CreateX** on 1/10/42161/8453 → migrate to EIP-7997; Relay top-up |
| `firestorm/eth/markets` (this) | `Event`, `OutcomeToken`, `EventFactory` (proxy), `Resolver`, `ResolverStake` (proxy), `CreditsRegistry` (proxy), 2 beacons | perm. (owner) | `Resolver.Params` (same values) + `underlying` token | `script/Deploy.s.sol` with plain `new` (12 deploys), `launch.spec.json` |
| `firestorm/eth/markets` — futarchy (blobvernance) | `FutarchyFactory` (ctor `EventFactory`), `FutarchyDecision` (per-decision, not a deploy) | perm. | `FutarchyFactory` takes the per-chain factory | no script |
| `firestorm/eth/refuje` (this) | `Refuje` (impl) + `RefujeProxy` | perm. + owner | none (proxy ctor `(impl, owner)`) | `script/Deploy.s.sol`, optional CREATE2 salt |
| `firestorm/eth/autolift` (this) | `Store` + `StoreProxy`, `FundingCore` (ctor(proxy)), `ApplyCore` | perm. + owner | `FundingCore(proxy)` | `Deploy.s.sol` + `Configure.s.sol`, plain `new` |
| `firestorm/eth/fakeable` (this) | `FakeableERC20`, `FakeableFactory` (`BeaconProxy`) | perm. | none | no script (factory deploys its own) |
| `firestorm/eth/sphinc-wallet` (this) | `Wallet` (impl), `WalletProvider` (beacon), `WalletProxy` | perm. (beacon owner) | none (`WalletProxy(provider, pubkey)` per user, not a deploy step) | `script/Deploy.s.sol`, CREATE2 beacon |
| `firestorm/eth/utils/wots` (this) | `WotsC` lib, `WotsCAccount`, `WotsCLinkable`, `WotsCRegistry`, `WotsCProxy`, factories | **permissionless** (no owner) | none | no deploy script (tests only) |
| `firestorm/eth/utils/account` (this) | `Account`, `AccountProxy`, `AccountFactory`, `FramesBackend`, `Erc4337Backend` | **permissionless** | none | no deploy script |
| `firestorm/eth/utils/attest` (this, + blobvernance `lean-zk`) | `AttestationHub` (ctor `verifier`), `AttestationGate`, `ZirenCompactShrinkAttestationVerifier`, `LeanVmStage3AttestationVerifier`, `LeanProofRegistry` (ctor `hub, checkerProgramId, dataRegistry`) | perm. (owner) | **yes**: `AttestationHub` verifier address is per-chain; `LeanProofRegistry` hub + dataRegistry per-chain | no script |
| `firestorm/eth/utils/auth`, `flow`, `guard` (this) | `AuthCore`/`AuthToken`, `FlowDeflator`/`SteelFlowExecutor`, `CompartmentGuard` | mixed | some (flow executor takes a verifier) | no script |
| `firestorm/eth/utils/blobs` (blobvernance, `utils-blobs`) | `DataRegistry` (ctor `owner`; then `setScheme`/`setHub`), `KzgBlobScheme` (no ctor, needs Cancun), `MerkleCommitment` (no ctor) | perm. (owner) | none except owner | no script |
| `firestorm/messaging` (this; corelay depends) | `GroupRegistry` | **permissionless** | none | no script |
| `firestorm/mythos` (t-7e8e, no reply yet) | `Mythos`/`MythosCore` (ctor `gasRecipient, gasToken`), `MythosDecider` (ctor `core`) | perm. | **yes** (`gasToken` per chain) | no script |
| `steel-restole` (t-0d1d) | `CallProofVerifier` (ctor `receipts, imageId`), `CallProofDirect` (no ctor), `BatchHard` (UUPS impl), `BatchHardFactory` (ctor `impl`), `BatchHardVerifiers` (`DirectVerifier(policy, callProof)`, `ZkVerifier(...)`) | perm. use, owner-at-init (owner 0 = permissionless) | **yes** (receipt adapter, imageId, policy, CallProof address) | no script; libs local (no submodules) |
| `prawna` (t-596f) | `PrawnaGateway` (no ctor), `PrawnaProxy` (ctor `logic, initData`), `BlobGate` (no ctor), `BlobGit` (no ctor), `BlobGitVerifier` (ctor `steel, receipts, imageId`) | mostly perm.; owner-gated config | **`PrawnaProxy` initData carries owner**; `BlobGitVerifier` per-chain | no script; inline e2e on anvil; `fork-test.mjs` on Base fork |
| `corelay` (t-b371) | `StreamRegistry` (no ctor), `PaymentGate` (owner = msg.sender), + depends on `GroupRegistry` | perm. + operator | none | `cast send --create` in smokes |
| `mpmq` (t-64f0) | `MayoVerifier` (ctor `bool mayo5`), `MayoVerifierM7` (ctor `bool, bool, Prg`), `MayoChunkedVerifier` (ctor `bool, rows, lifetime, Prg`), `MayoAccount`/`Mayo4337Account`/`MayoSafeSigner` (ctor `verifier, keyHash, [entryPoint/safe]`) | perm. | per-chain constants (`verifier`), `Prg` enum | none (`vm.deployCode` in tests) |
| `gkgoat-worker` (t-1da0) | `CreativeGate` (UUPS), `ModelManager` (UUPS), `ModelWallet` (ctor `manager`, custom CREATE2), `Shim` (ctor `pqPublicKey, operatorWallet`), `ShimSafeFactory` (ctor `shim, singleton, proxyFactory`), `DelegationManager` (ctor `shim`), `DelegatedX402Payer` (ctor 8 args) | perm. | **yes** (owners, operator, verifier, commitment, steelConfigId, assets; WETH/USDC) | forge scripts + codegen + browser-wallet deploy panel; chains 1/8453/84532/31337 |

**What the inventory says about the design:**

1. **Two classes of contract, and both are common.**
   - *Construct-free* (sc, refuje, sphinc-wallet, wots, account, blob `KzgBlobScheme`,
     prawna gateway/blobgate/blobgit, corelay StreamRegistry, steel `CallProofDirect`):
     same initcode everywhere → one address on all chains → the EIP-7997 factory
     does it directly.
   - *Per-chain args* (attest hub/verifier, `LeanProofRegistry`, futures factory,
     prawna proxy owner, steel `CallProofVerifier`/`BatchHardVerifiers`, gkgoat
     all, mpmq verifiers, mythos gasToken): the address **will differ per chain**.
     The plan's answer: **CREATE3 by default for the per-chain class** (§2.3) — the
     address depends on the factory, salt and proxy, not on the initcode, so it is
     the *same* address on every chain even though the constructor args differ.
     The salt is `H(project, contract, version)` only — never a chainId — so a
     per-chain deploy is not "reproducible per chain" but "shared".
2. **Most repos have no deploy script at all** (attest, blobs, wots, account,
   steel-restole, mpmq, corelay, prawna, mythos, messaging). The system cannot
   assume a forge script; it must accept a **declarative `deploy.config.json`**
   (artifact + args per chain) and generate the txs — a script becomes optional
   (only for post-deploy configuration calls, which the config can express as
   `calls`).
3. **Three flows that already exist and must be migrated** (not just replaced):
   `sc` (CreateX → EIP-7997, and its 0x4e59 address math has no `keccak256(salt)`
   guard and returns 20 bytes), `markets` (`script/Deploy.s.sol` with plain `new` +
   `launch.spec.json`), and `gkgoat-worker` (custom CREATE2 for `ModelWallet` +
   a browser deploy panel). `utils/launch` is superseded as a whole.
4. **Chains actually in use**: 1, 8453, 42161, 11155111, 84532, 421614 **plus
   Optimism 10** (`sc/deploy.sh` targets it) and **31337** local for rehearsal.
   Add 10 to the chain table; keep 31337 as the local rehearsal chain.
5. **Ownership is a first-class value, not a deployer detail**: nearly every
   permissioned contract names an owner (a Safe, a floret account, a WOTS+C
   account) that is *not* the deployer. That is the `initialize(owner)` + batcher
   path — and the owner address itself is per-project config, so it must be a
   `deploy.config.json` field, not an env var read by a script.
6. **One more constraint**: several repos carry **libraries inline in forge**
   (steel-restole: no submodules; prawna: internal libs `BlobKzg`, `ChunkLib`), so
   the build step must link internal libraries into initcode before the address is
   computed — the "build" milestone owns linking, not the deploy step.

### 0.5 Tooling for the assembly-batcher equivalence proof (measured 2026-12-26)

- **Halmos** (a16z/halmos): symbolic executor for EVM bytecode; a Solidity/Foundry
  test function whose parameters are symbolic is checked with Z3, returning a
  concrete counterexample or a proof over all inputs. **Not installed on this
  machine** (no `halmos` on PATH; `pip 26.3` available, `uv` at `~/.local/bin/uv`).
  Install at D-2 (e.g. `uv tool install halmos`), pin the version in the repo.
- Halmos notes that shape the harness: symbolic `bytes` inputs cannot be declared as
  test parameters (the array length must be fixed) — build them with
  `svm.createBytes(len, name)` / `svm.createCalldata(contractName)` from
  `halmos-cheatcodes`; or take `uint256` words plus a length symbol and slice.
  It proves an assertion over a **bounded** region; for a batcher whose control
  flow is a handful of branches (`calldata < 32`, `initCall` empty/non-empty,
  `CREATE2`/`CREATE` fail, init call revert) the path space is small and exhaustive.
- **Foundry 1.8.3 on this machine has native symbolic execution**:
  `forge test --symbolic` runs `check*`/`prove*` tests (verified working: a
  `checkSym(uint256)` passed with paths/queries/SMT counts). It does **not** have
  `forge equivalence` (unknown subcommand at this version; upstream Foundry has
  `forge equivalence`/`hevm equivalence`-style bytecode equivalence in the process
  of landing). So:
  - **Halmos is the proof of record** for the batcher (as asked),
  - `forge test --symbolic` is the fast CI pre-check on the same assertions,
  - `forge equivalence --code-a <assembly runtime> --code-b <BatcherRef runtime>` is
    the drop-in third check once the pinned Foundry has it (no harness rewrite).
- The proof target for the batcher is the **runtime bytecode**, not the Solidity:
  both the assembly implementation and the Solidity `BatcherRef` spec are deployed
  in `setUp` and exercised at the same call sites with the same symbolic inputs, or
  compared bytecode-to-bytecode with `forge equivalence` where available.

## 1. Requirements (numbered, as in the other plans)

- **R-1 Deploy like a build system** — a declared set of contracts and their
  dependencies, built deterministically; a `deploy` run executes only what is
  missing, in dependency order; outputs are artifacts + a state record.
- **R-2 State in a file, git-safe, resumable by any wallet** — a small, diffable,
  append-only JSON state per `(chain, project)`. No secrets in it (ever). Any signer
  with funds can resume at the first missing step.
- **R-3 Deterministic deployment** — EIP-7997 factory `0x4e59…956C`; address
  computed before sending and asserted after; **the same address on every chain**,
  for both classes: CREATE2 for constructor-free initcode, CREATE3 for per-chain
  constructor args (§2.3).
- **R-4 No Railgun** — remove every RAILGUN dependency and code path from the
  deploy tooling (they are not post-quantum). The system must not import
  `@railgun-community/*` or `@mythdao/private-rail`.
- **R-5 Signers: web (standard wallets + WalletConnect + floret) + raw keys** — a
  signer interface with: a **raw key** (`--key`, `PRIVATE_KEY` env, or hidden
  prompt — never a CLI arg); a **web deployment page** that connects to **standard
  injected wallets (EIP-6963 discovery picker)**, **WalletConnect** (the option
  without an injected extension), and **floret** (the same EIP-6963 list), all as
  EIP-1193 providers; and a **browser/QR** path for a human wallet. The UX is
  compatible with floret's secure provider: the same activation-gated envelope
  (`SPEC-user-activation.md`), one confirmation per transaction, no page-side key
  material. All signers produce the same signed-tx bytes; the state file never
  records which one was used beyond provenance metadata.
- **R-6 Permissioned and permissionless contracts** — a contract may have an owner
  / admin / initializer (permissioned) or none (permissionless). The deploy system
  supports both: an `initialize(owner)` call atomically after the CREATE2, and the
  no-owner form with no extra call. It must also be able to *renounce* (set owner to
  the zero address / finalize) as an explicit step.
- **R-7 Multi-chain** — chain registry: 1, 8453, 42161, 11155111, 84532, 421614
  (the six verified for the factory; §0.1) plus **Optimism 10** (used by `sc`'s
  `deploy.sh`) and **31337** as the local rehearsal chain. Each chain has a pinned
  RPC list, a gas strategy, and a funding path. Chain-independent contracts get the
  same address on all of them; per-chain-arg contracts get a reproducible per-chain
  address (§2.3: CREATE3 for per-chain args).
- **R-8 Verification** — every deployed contract is verified (Etherscan V2 /
  Blockscout-compatible) as a build step, with constructor args and the exact
  compiler settings from the build artifact.

## 2. Design

### 2.1 The shape: build system, not script

```
project:  deploy.config.json          (declarative: works with no forge script)
            ├─ contracts: [ { name, artifact, args (literal or per-chain), calls?, initializer? } ]
            ├─ owner:     a Safe / floret account / WOTS+C account (not the deployer key)
            ├─ salts:     versioned, derived (never hand-typed); per-chain when args differ
            └─ chains:    [1, 8453, 42161, 11155111, 84532, 421614, 10, 31337]

build:    build → artifacts { bytecode, abi, initcode, metadata, solc inputs }
deploy:   for each chain, for each contract in dependency order:
            address = CREATE2(FACTORY, salt, initcode)        # computed, not asked
            if state says done and code matches → skip
            else → one tx: to = FACTORY, data = salt || initcode
            (+ atomic initializer via the deploy-and-call batcher)
            receipt → state (append)
verify:   source + args → explorer
```

A `release` is `(project, version)`. `version` is a **content hash** of the compiled
artifact set, so a rebuild of different bytecode under the same version is a
different release (new salt) — not a silent redeploy.

### 2.2 The state file (the core requirement)

One file per chain: `state/<chainId>/<project>.json`. Git-tracked. **Append-only**
array of records, so a merge of two agents' work is a textual append, never an
overwrite.

```jsonc
{
  "schema": "mythdao-deploy.state.v1",
  "project": "sphinc-wallet",
  "chainId": 8453,
  "records": [
    {
      "intent": "0x…",                 // keccak256(chainId, project, contract, version, salt)
      "contract": "Wallet",
      "version": "0x…",                // content hash of the build artifact
      "salt": "0x…",                   // keccak256(abi.encode(project, contract, version))
      "factory": "0x4e59b44847b379578588920cA78FbF26c0B4956C",
      "primitive": "create2|create3",  // which of the two primitives (§2.3)
      "predicted": "0x…",              // computed before sending, asserted after
      "tx": "0x…",                     // absent until broadcast
      "receipt": { "blockNumber": 123, "status": 1, "gasUsed": "…" },  // absent until mined
      "codeHash": "0x…",               // keccak256(runtime) — verified after mining
      "initializerTx": "0x…",          // optional; the atomic init tx
      "signer": { "kind": "floret|key|web", "address": "0x…" },  // provenance only
      "at": "2026-12-26T…Z"
    }
  ]
}
```

Rules:

- **No secrets.** A record never holds a private key, mnemonic, or password; only
  the public signer address and kind.
- **Resumable by any wallet.** `deploy` reads the records, computes the next
  missing intent, and asks the *current* signer to send it. A different signer with
  funds continues the same state. If the signer cannot pay, the step is left open
  and the next step says `"blocked": "funds"` (a status, not a mutation).
- **Idempotent.** Re-running a step whose intent is done is a no-op. A second
  broadcaster of the same intent is refused by CREATE2/CREATE3 (the address already
  has code, or the proxy exists and its CREATE would fail) and the state records
  only the first receipt; a mismatch (code differs from the predicted) is a hard
  failure.
- **Git-safe.** One record per line, sorted by intent; a `merge` of two files unions
  by intent and keeps the earliest receipt per intent. A `check` verifies the file
  against chain state (re-reads `eth_getCode` at `predicted` and compares
  `codeHash`) and reports drift.
- **The view for humans** is derived, never edited: `deploy status` prints the
  table (done / pending / blocked:funds / drifted).

### 2.3 The deterministic factory, CREATE3, and the assembly batcher

Two deploy primitives, both anchored at the same EIP-7997 factory `0x4e59…956C`:

**(a) CREATE2 — the chain-independent class.** Constructor-free initcode, one
address everywhere: `salt = H(project, contract, version)`, one tx to the factory
(`salt || initcode`). No owner, no initializer, no batcher needed.

**(b) CREATE3 — every per-chain deployment, so the address is shared anyway.**

```
proxy   = CREATE2(FACTORY, salt3, keccak256(proxyInitCode))   # salt3 = H(project, contract, version)
address = CREATE(proxy, nonce = 1)                             # the ephemeral proxy deploys once
```

The address depends on the factory, the salt and the proxy — **not on the
contract's initcode or constructor args**. So a per-chain-arg contract (owner,
verifier, hub, gas token, a UUPS initializer call) lands at **the same address on
Ethereum, Base, Arbitrum, Optimism and every testnet** and still has different
constructor arguments on each. This is now the **default for anything with per-chain
args** (the 10-of-17 repos in §0.4), replacing the earlier "per-chain salt" rule:
*salt is derived from `(project, contract, version)` only, never from `chainId`.*

The batcher is one contract, invoked **once per deploy**, and it does the whole
CREATE3 sequence plus the initializer atomically:

```
Batcher.deploy3AndCall(bytes32 salt3, bytes initcode, bytes initCall)
    1. proxy = CREATE2(FACTORY, salt3, proxyInitCode)   // 30-byte ephemeral proxy
    2. address = CREATE(proxy, 1)                      // the contract, via the proxy
    3. if initCall.length != 0: (address).call(initCall)
    4. revert the whole tx on any failure
    5. return address
```

The batcher itself is a CREATE2 deployment of the same factory at a fixed salt,
so `factory → batcher → proxy → contract` is reproducible and the whole set is
already present or derivable on every chain.

**The batcher is written in raw EVM assembly** (a Yul/Huff-style hand-written
runtime, no Solidity compiler in the loop) so its bytecode is short, auditable, and
version-stable — the address of a CREATE3 deployment depends on the proxy, and the
proxy's initcode is a constant, so a compiler upgrade cannot silently change what
the batcher is. Its **equivalence to a Solidity reference is proven with `halmos`**
(§4, D-2):

- a Solidity `BatcherRef` with the same `deploy3AndCall/1` semantics is the spec;
- a Halmos correctness proof asserts, for **all** symbolic `(salt, initcode,
  initCall, msg.sender, msg.value)`, that the assembly bytecode and `BatcherRef`
  agree on: success/revert, return data (the address), the CREATE2/CREATE sequence
  (the same proxy and contract addresses), calldata of the delegated CREATE, the
  storage writes, and log/balance effects;
- the harness may use `halmos-cheatcodes` (`svm.createBytes`) to build symbolic
  calldata bytes of fixed length, and
- since Foundry 1.8.3 on this machine exposes `forge test --symbolic` (native
  symbolic execution; verified working here) but **not** `forge equivalence`, the
  proof target is **Halmos** as you asked; `forge test --symbolic` is the
  fast CI pre-check, Halmos the proof of record.

A contract with per-chain constructor args therefore does **not** need the
constructor-free rule any more — it is deployed with CREATE3 and `initCall`; the
constructor-free pattern remains the preferred style for the chain-independent
class (one address by CREATE2, no proxy hop, cheaper).

### 2.4 Signers and wallet connection (R-5, web)

One **signer interface** (`address`, `send(tx)`) and, above it, a **wallet
connection** layer that discovers a provider and routes a request through it. The
signer is whatever provider the user connected with: a raw key, floret's own host,
an EIP-6963 injected wallet, or WalletConnect.

#### The connection options (what a user can pick on the deploy page)

| connection | how it is found | who signs | note |
|---|---|---|---|
| **standard injected wallets (EIP-6963)** | `eip6963:requestProvider` / `announceProvider`, a picker when several announce | the injected wallet (MetaMask, Rabby, Brave, …) | the standard multi-wallet discovery — no `window.ethereum` guessing |
| **WalletConnect** | `@walletconnect/ethereum-provider` / `sign-client` (v2), session over the relay, `eth_requestAccounts` | the remote wallet (mobile/desktop) | the only option that works without an injected extension |
| **floret** | the same page's floret provider (`installEip6963Provider`, `floret-client.js`), a MessageChannel to the host | the floret host (standalone SW or linked site worker) | the preferred one when available; **same interface as the other two** |
| **raw key / CLI** | `--key` / env / hidden prompt | the local key | the CLI path (§2.4a) |

All three web providers are **EIP-1193** `{request, on}` objects, so one adapter
`providerSigner(provider)` implements `Signer` for all of them. EIP-6963 discovery
already lists floret alongside the others (`installEip6963Provider` announces
`window.dispatchEvent('eip6963:announceProvider')`): the picker is one list, not a
special-cased button. WalletConnect is added as a picking option that yields the
same EIP-1193 provider.

#### The floret provider is one of the choices, not a bypass

The UX must be **compatible with floret's secure provider** — i.e. the page may use
a floret host, and when it does the same consent model applies:

- **Activation-gated** (`SPEC-user-activation.md`): a deploy tx is a
  `eth_sendTransaction` like any other. The page-edge witness (`activation` true
  only when `navigator.userActivation.isActive`; `turn` the microtask counter) is
  stamped by the floret client **after** the dApp hands the request over; the host
  keeps the per-(origin, turn) signature chain (first needs activation, later need
  the previous success, a user rejection blocks the turn, a non-user failure allows
  only an identical retry). So a multi-tx deploy is **N separate confirmations**,
  each a fresh user gesture on the page — the deploy page must render them as a
  sequence (one row per intent), not batch them behind one click.
- **Connected by the same standard**: floret is announced via EIP-6963 and picked
  from the same list; a deploy page that uses the floret provider must not bypass
  `floret-client.js` by messaging the worker directly (that is the same-origin
  script limitation already documented for website mode — the page is the origin,
  the worker only accepts link-connect from it).
- **Refusals keep the codes**: 4100 when there was no consent (no activation), 4001
  for a user rejection; the deploy page maps them to "needs a click" vs "rejected
  by user" and resumes from the state file.

#### Connection UX shape (for the deploy page)

1. Provider picker (EIP-6963 list + WalletConnect QR). Selection persisted
   (localStorage) but re-confirmed when `accountsChanged`/`chainChanged` fires.
2. `eth_requestAccounts` → the signer address; `eth_chainId` → the chain; the page
   shows the plan for that chain only (the state file is per chain).
3. Per intent: build the tx (factory call for CREATE2, batcher call for CREATE3),
   `eth_sendTransaction`, wait for the receipt, append to the state file. A read
   (`eth_call`, `eth_getCode`, `eth_estimateGas`) is **not** gated and is used for
   the preflight; a gated method is one confirmation per transaction.
4. `wallet_switchEthereumChain` / (fallback `wallet_addEthereumChain`) when the
   connected chain is not the target chain of the next intent — the two methods the
   floret `eip1193` module does **not** implement today, so the picker falls back to
   "switch in your wallet" when the provider answers 4200.
5. A failed or rejected tx leaves the intent pending; the page re-offers it (and a
   different wallet can pick it up: the state file names no signer).
6. The page never sees a mnemonic or private key — for **any** of the three
   providers. (floret: the host holds the key; EIP-6963: the extension; WalletConnect:
   the remote device.)

#### WalletConnect specifics

`@walletconnect/ethereum-provider` v2 (or `sign-client` + the `universal-provider`)
gives an EIP-1193 provider; the page creates a session with the projectId and the
chain list, opens the QR, then `eth_requestAccounts`. The provider's
`eth_sendTransaction` is the same call as any other; `eth_signTypedData_v4` is
available for a typed-data path if a contract verification needs one. Adds one
dependency, loaded lazily only when the user picks WalletConnect (not in the base
bundle). No session keys, no relay state stored beyond the WC client's own storage.

#### 2.4a Raw key / CLI (+ browser/QR print)

- **raw key** — `--key 0x…`, `PRIVATE_KEY`/`DEPLOY_KEY` env, or hidden stdin prompt
  (never argv, never logged). Same precedence as `eth/utils/launch/src/signer.js`.
- **browser/QR print** — for a human with a separate wallet, the CLI prints an
  unsigned tx (or a WalletConnect URI) and reads the signed bytes back; the CLI
  broadcasts. Same intents, same state file.

**The web deployer is the same package**: `@mythdao/deploy` ships a browser entry
(`src/web.js`) that takes the same config + state and calls whichever EIP-1193
provider the user connected with — floret, EIP-6963 or WalletConnect. The CLI and
the page share the intent/state logic, so a deploy started in the browser resumes
from a key (or the reverse).

### 2.5 Chains and funding (R-7, absorbing `launch`)

- Chain table: chainId, name, RPC list (ordered fallback), explorer v2 endpoint,
  default gas strategy, the factory address (same on all six verified + Optimism —
  check before adding a chain).
- Funding is a **signer concern**, not a deploy concern (keeps `deploy` honest):
  the tool reports `blocked: funds` when the balance is below `cost + margin`;
  funding paths (bridge from a donor chain, swap an ERC-20 to native, anvil
  top-up) live in `@mythdao/deploy/fund`, ported from `eth/utils/launch/src/fund.js`
  and `eth/sc/deploy.sh` (Relay-style prefilled top-up; the *prefilled transaction*
  is the one that works with a raw key without touching the deploy plan).
- Gas: EIP-1559 with an estimate x margin; a per-chain gas cap; the chosen fee is
  recorded in the intent so a resume uses the same economics.

### 2.6 Permissioned and permissionless contracts (R-6)

- **Permissionless**: no constructor owner, no initializer (or `initialize()` with
  no privileged arg). Deployed by plain `salt || initcode`.
- **Permissioned**: constructor-free, `initialize(owner)` called atomically by the
  batcher in the deploy tx (so the contract can never be observed uninitialized).
  The record notes `initializerTx`.
- **Finalization**: an explicit step in the config (`"finalize": "renounce"`)
  that calls `renounceOwnership()` / sets the final authority after the rest is
  deployed — a separate intent with its own record, so it can't be forgotten and
  is auditable.
- **Per-chain args go through CREATE3** (§2.3), not through a per-chain salt: the
  same address everywhere, the args (owner, verifier, hub, gas token) differ per
  chain in `initCode`/`initCall`.
- The deployer key is **never** the owner after finalization; the config names the
  owner (a Safe, a floret account, a WOTS+C account).

### 2.7 Removal of Railgun (R-4)

Remove, in this repo and in `eth-utils`/`floret`/`sphinc-wallet`:

| path | action |
|---|---|
| `eth/utils/private-rail` | delete package (and `pnpm-workspace.yaml` entry) |
| `eth/utils/contract-api/src/railgun/*`, `host-railgun.ts`, `private-deploy.ts`, `private-coin.ts`, `private-rail.ts` + `dist/*` | delete; strip exports; fix imports (`core/pipeline.ts`, `core/types.ts`, `core/multicall.ts`, `core/deploy.ts` mention it) |
| `eth/utils/railgun-vendor/*` | delete (it existed only for the pnpm trustPolicy workaround) |
| `eth/sphinc-wallet/web` railgun asset/deps | remove the RAILGUN import + dist asset |
| `eth/sc/src/railgun-session.ts`, `privacy.ts`, `private-batch.ts` (RAILGUN bits) | remove the RAILGUN path |
| `floret`'s private rail references | remove |

The deploy system itself must have **zero** RAILGUN imports, and a CI grep gate
(`! grep -r railgun`) enforces it. Anything that used private deployment through
RAILGUN is re-expressed as ordinary deterministic deployment (addresses are public
by design here; privacy of *deployment* is out of scope now).

## 3. Alternatives considered

- **Safe Singleton Factory** — 69-byte same code, but deployed by a managed key
  per chain; the Safe team deprecated it for post-quantum reasons. Rejected.
- **CreateX (11838 B)** / **create2deployer (1584 B)** — bigger, more features
  (CREATE3, guarded salts), but bigger code and not the chain-property factory;
  rejected as the default (may be an *option* for chains without the 7997 factory,
  none of our six).
- **ERC-7955 `0xC0DE…9b0E`** — permissionless via a published-key EIP-7702
  delegation; newer, needs 7702 on the chain and has its own front-running races;
  not needed while the 7997 factory is present on all targets. Noted as the
  fallback if a future chain lacks it.
- **CREATE3** — now the **default for the per-chain class** (§2.3): the address is
  the same on every chain even with different constructor args. The cost is one
  extra CREATE hop per deployment (a 30-byte proxy); the chain-independent class
  keeps plain CREATE2 and pays nothing.
- **Forge scripts per chain** — what exists today (`launch`, `sc/deploy.sh`); not
  resumable, not git-state-driven, private-key-only, and re-does everything on a
  failure.
- **hardhat-deploy / rocketh** — mature but their state is one JSON per chain
  keyed by contract name (not an append-only intent log), no pi-link/agent story,
  no floret signer, and they carry their own deployer assumptions. We take the
  good ideas (per-chain state, skip-if-deployed) and keep the format ours.

## 4. Milestones

| id | milestone | deliverable | done when |
|---|---|---|---|
| D-1 | **repo + spec** | `mythdao-gh/deploy`: `SPEC-deploy.md` (state schema v1, factory, salt derivation, batcher ABI, signer interface, chain table), `SPEC-state.md` | an implementer can reimplement the state machine and the batcher from the docs alone |
| D-2 | **factory + CREATE3 batcher (assembly) + Halmos proof** | `Deployer` wrapper for `0x4e59…956C`; `Batcher.deploy3AndCall` in **raw EVM assembly**; a Solidity `BatcherRef` spec; a **Halmos equivalence proof** (success/revert, return data, proxy+contract addresses, delegated calldata, storage, logs, balances — all symbolic inputs); `forge test --symbolic` pre-check | Halmos reports no counterexample; predicted CREATE3 address == actual on anvil; atomic initialize; re-run refused; revert on mismatch |
| D-3 | **build** | `deploy build`: artifact → `initcode`, `salt`, `predicted`; content-hash `version`; a `deploy.config.json` shape | a project's contracts + addresses are computed offline from the config |
| D-4 | **state** | append-only per-chain state file, atomic write (temp+rename), merge-by-intent, `check` vs chain, `status` view | two concurrent writers produce a valid merged file; a resume skips done intents and continues pending |
| D-5 | **signers + wallet connection** | raw key (env/hidden prompt); a **wallet-connection layer** over EIP-1193: EIP-6963 picker, **WalletConnect v2** (lazy-loaded), floret (same EIP-6963 list), and the provider→signer adapter; browser/QR print. UX: per-intent confirmation, activation-gated envelope where the provider is floret, chain switch, refusals mapped (4100 needs a click / 4001 user rejection) | each provider produces the same signed tx for the same intent; a deploy started with one (e.g. WalletConnect) resumes with another (e.g. raw key or floret); floret-signed deploys are refused without page activation and succeed with it |
| D-6 | **chains + funding** | the chain table (1, 8453, 42161, 11155111, 84532, 421614, 10, 31337), RPC fallback, `blocked: funds` reporting, funding ported from `launch`/`deploy.sh` | a deploy on Base Sepolia from zero balance reports `blocked: funds`; after a top-up (any wallet) the same state resumes and finishes |
| D-7 | **permissioned/permissionless** | owner/initialize/finalize steps; the no-owner form | a permissioned contract is initialized atomically and renounced by a separate intent; a permissionless one needs no init call |
| D-8 | **verify** | Etherscan V2 + Blockscout verify with exact build inputs | all deployed contracts verify on the explorer |
| D-9 | **railgun removal** | delete the paths of §2.7; CI grep gate; `eth-utils`, `floret`, `sphinc-wallet`, `sc` build + tests green | `grep -ri railgun` returns nothing in those repos |
| D-10 | **pi-link coordination** | file-based intents (already) + a `deploy claim`/`status` message convention through pi-link; no dependency on pi-link itself | two agents split the six chains from one state file; a commit-merge of the two state files is clean |
| D-11 | **adoption: the standard `deploy.config.json` + per-repo onboarding** | one config per repo from the §0.4 inventory; the repos with *no* script (attest, blobs, wots, account, steel-restole, mpmq, corelay, prawna, mythos, messaging) get a config, not a `script/Deploy.s.sol` | each inventoried repo builds → `predicted` addresses offline; no repo needs forge-script boilerplate to deploy |
| D-12 | **migration: existing flows** | `sc` (CreateX → EIP-7997; re-derive addresses without the `keccak256(salt)` guard), `markets` (`Deploy.s.sol` plain `new` + `launch.spec.json` → intents), `gkgoat-worker` (`ModelWallet` custom CREATE2 → `0x4e59…956C`, deploy panel → floret signer), `utils/launch` retired | the three flows deploy through the new system on a testnet with the same addresses the old flow produced where CREATE2-equivalent, and recorded state |
| D-13 | **per-chain-args path (CREATE3)** | config-driven CREATE3 for the per-chain class; the batcher's `initCall` carries `initialize(owner)`/UUPS init atomically; the chain-independent class stays CREATE2 | `AttestationHub`/`LeanProofRegistry` (verify per chain), `FutarchyFactory`, `CallProofVerifier`, `BatchHardVerifiers`, `PrawnaProxy` (owner→initialize), `CreativeGate`/`ModelManager` (UUPS init) all land at the **same address on every chain** and initialize atomically |
| D-14 | **build linking** | link internal libraries into initcode before address prediction (prawna `BlobKzg`/`ChunkLib`; steel-restole's local libs, no submodules) | predicted addresses match after linking; a repo with no git submodules builds and deploys with pinned solc settings |

Order: D-1 → D-2 → D-3 → D-4 → D-5 → D-6 → D-7 → D-8 → D-9 → D-10 → D-11 → D-12 → D-13 → D-14.

## 5. Risks and open questions

- **Initializer + CREATE2.** The factory cannot call; the batcher is a second
  deployment that must itself be at the same address on all chains. Its initcode is
  fixed, so it is. Open: include the batcher in `deploy`'s own bootstrap step, or
  ship it as a precomputed constant bytecode + address? Leaning bootstrap step
  (state record, same flow).
- **Front-running.** EIP-7997 warns: an initcode that reads the environment can be
  front-run. Our contracts are fixed-initcode and constructor-free, so the CREATE2
  address is the same whoever deploys; the only race is *who pays*. That's benign
  for permissionless contracts; for permissioned ones the atomic initialize means
  the contract cannot be taken over even if someone else pays. Keep the
  "constructor-free" rule as a hard lint.
- **The state file merge.** Append-only lines make a git merge union-able only if
  the tool implements the union; a naive line merge could duplicate. Mitigation: a
  `deploy merge` (and a `.gitattributes` merge driver) that unions by intent and
  keeps the earliest receipt.
- **The factory is not on every chain.** Our six are verified; a new chain may lack
  it. The tool refuses to deploy on a chain whose `eth_getCode(0x4e59…)` is not the
  69-byte canonical runtime (fail-closed, not a silent fallback to CreateX).
- **floret signer and activation.** A web deploy is a click, but the activation
  gate is per microtask and a deploy may be several txs (batcher + initializer +
  finalize). The web flow must show each tx as its own confirmation — a deploy is
  not a "one-click drain" and must not try to be. Multi-tx deploys in web mode are
  N separate activation-gated requests, each reviewed.
- **Wallet-connection support across providers.** EIP-6963, WalletConnect and floret
  differ in `accountsChanged`/`chainChanged` timing, in whether
  `wallet_switchEthereumChain` is implemented (floret's `eip1193` module does not
  implement it today — returns 4200), and in whether a request can be replayed. The
  connection layer must treat a provider as a black box: re-confirm the chain
  before each intent, map 4200 on a switch to "switch manually", and re-offer a
  pending intent after a rejection rather than replaying the request. The one
  invariant across all of them: the page holds no key material.
- **WalletConnect brings a relay dependency and a projectId.** It is the only
  connection that needs a third-party service (the relay) and a configured
  projectId; keep it lazy-loaded and optional, and fall back to the other two
  without losing the state file. A WalletConnect session is also the only one whose
  signer can disappear mid-deploy (closed app) — the intent stays pending, which
  the state file already handles.
- **What "resumable by any wallet" means for provenance.** The state records the
  signer address/kind per tx; it does not (and must not) record a key. A resume by
  a different wallet is visible in the records — which is desirable for auditing.
- **Verification against the exact build.** Metadata hash differences change the
  initcode and therefore the address; the build step must pin the compiler,
  settings and metadata, and `version` must cover all of it.
- **Railgun removal is cross-repo.** It touches `eth-utils` (contract-api,
  private-rail, railgun-vendor), `sphinc-wallet/web`, `sc`, `floret`; each has its
  own lockfile/tests. D-9 is a separate PR chain, not one commit.
- **Per-chain-arg contracts are the norm, not the exception** (§0.4): 10 of 17
  inventoried repos have at least one contract whose constructor args differ per
  chain. If the system only supported CREATE2 on fixed initcode it would exclude
  most of the link — hence **CREATE3 as the default for that class** (§2.3), so the
  "same address everywhere" claim holds for both classes. The cost is one extra
  CREATE hop; the re-run/idempotence rule becomes "proxy already exists and the
  contract behind it has code" rather than "the CREATE2 address has code".
- **Owners are contracts.** Almost every permissioned contract's owner is a Safe,
  a floret account, or a WOTS+C account — never the deployer key. The config must
  carry that address per project (and per chain where the owner differs) and the
  batcher must set it atomically, or a deploy can leave a contract owned by a key
  that already moved on.
- **No forge script exists in most repos** (§0.4). If adoption required a
  `script/Deploy.s.sol`, most of the link would not adopt. The declarative config
  is the smallest contract each repo can satisfy (artifact + args + owner).
- **Custom CREATE2 already exists** (`gkgoat-worker`'s `ModelWallet` from
  `modelWalletBytecode + manager`, `sc`'s primed forwarder, `sphinc-wallet`'s
  beacon salt): those derive addresses differently today. Migrating them changes
  addresses — a deliberate, announced break (the new address is the one the state
  file records), not a drop-in.
- **Two repos did not reply** (`pico-evm` t-7626, `mythos` t-7e8e) — the inventory
  row for `mythos` is from reading the repo directly; `pico-evm` has no contracts
  in the inventory and should be confirmed before D-11 closes.
- **Open:** should the state file live in each project repo (`<project>/deploy-state/`)
  or in the `deploy` repo (`state/<project>/<chain>.json`)? The plan leans **in the
  project repo** — the state is part of what is released, and the deploy tool is
  stateless; the `deploy` repo then holds only the tool + spec.

## 6. Non-goals

- **No deployment privacy** (RAILGUN removed; addresses are public).
- **No bundler / relayer / paymaster** — the deploy system signs raw txs or asks a
  floret host; it does not run infrastructure.
- **No upgrade/ownership framework beyond the declared steps** — upgrades are a
  separate (proxy) concern; this plan covers first deployment + initializer +
  finalize.
- **No CREATE3 for the chain-independent class** — those stay plain CREATE2 (one
  hop less); CREATE3 is the default only for per-chain args (§2.3).
