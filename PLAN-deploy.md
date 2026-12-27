# PLAN: `mythdao-deploy` — a resumable, deterministic deployment system

Status: **plan** · 2026-12-26 · research done, nothing built yet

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
  change the address. The pattern to use: **constant initcode + a deterministic
  address independent of chain config** — i.e. deploy a constructor with no
  per-chain args (or an implementation behind a proxy, or a primed forwarder whose
  configuration is set post-deploy). Where an argument genuinely differs (WETH,
  chainId), use a **CREATE3**-style hop (factory → transient proxy → CREATE, nonce 1)
  only if required; otherwise keep the contract constructor-free and `initialize()`
  in the same deployment transaction.
- Front-running: EIP-7997's own security note says a deployment whose initcode reads
  `ORIGIN`/`NUMBER`/etc. can be front-run with attacker parameters. Our contracts are
  fixed-initcode and constructor-free; any initializer is called atomically in the
  same tx (`salt || initcode` cannot include a call — so use a tiny **deploy-and-call
  batcher** contract, also deterministically deployed, that CREATE2s and then
  initializes in one tx — or a factory whose `deploy(bytes32 salt, bytes initCode,
  bytes initCall)` does it atomically).
- `predeploy` on future forks is automatic: the factory is already there.

The `deploy` package therefore wraps exactly this factory: **`0x4e59…956C`, 69-byte
runtime, salt = `keccak256(abi.encode(project, contract, version))`** — never a raw
token, always a hash, so a salt can't be guessed/consumed by a third party, and
the *contract* (not the deployer) chooses the version. A **version bump** changes
the salt and therefore the address; a redeploy of the same version is a no-op (code
already there) or a hard error if the existing code differs.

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

## 1. Requirements (numbered, as in the other plans)

- **R-1 Deploy like a build system** — a declared set of contracts and their
  dependencies, built deterministically; a `deploy` run executes only what is
  missing, in dependency order; outputs are artifacts + a state record.
- **R-2 State in a file, git-safe, resumable by any wallet** — a small, diffable,
  append-only JSON state per `(chain, project)`. No secrets in it (ever). Any signer
  with funds can resume at the first missing step.
- **R-3 Deterministic deployment** — EIP-7997 factory `0x4e59…956C`; address
  computed before sending and asserted after; same address on every chain.
- **R-4 No Railgun** — remove every RAILGUN dependency and code path from the
  deploy tooling (they are not post-quantum). The system must not import
  `@railgun-community/*` or `@mythdao/private-rail`.
- **R-5 Signers: web + raw keys (+ floret)** — a signer interface with: a **raw key**
  (`--key`, `PRIVATE_KEY` env, or hidden prompt — never a CLI arg), a **floret** web
  signer (EIP-1193/6963 through the floret host, activation-gated as
  `SPEC-user-activation.md` requires), and a **browser/QR** path for a human
  wallet. All signers produce the same signed-tx bytes; the state file never
  records which one was used beyond provenance metadata.
- **R-6 Permissioned and permissionless contracts** — a contract may have an owner
  / admin / initializer (permissioned) or none (permissionless). The deploy system
  supports both: an `initialize(owner)` call atomically after the CREATE2, and the
  no-owner form with no extra call. It must also be able to *renounce* (set owner to
  the zero address / finalize) as an explicit step.
- **R-7 Multi-chain** — chain registry: 1, 8453, 42161, 11155111, 84532, 421614
  (the six verified). Each chain has a pinned RPC list, a gas strategy, and a
  funding path. Same addresses across all six.
- **R-8 Verification** — every deployed contract is verified (Etherscan V2 /
  Blockscout-compatible) as a build step, with constructor args and the exact
  compiler settings from the build artifact.

## 2. Design

### 2.1 The shape: build system, not script

```
project:  deploy.config.json          (what to deploy, in order)
            ├─ contracts: [ { name, artifact, args, initializer? } ]
            ├─ salts:     versioned, derived (never hand-typed)
            └─ chains:    [1, 8453, 42161, 11155111, 84532, 421614]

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
      "predicted": "0x…",              // CREATE2 address, computed before sending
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
  broadcaster of the same intent is refused by CREATE2 (address already has code)
  and the state records only the first receipt; a mismatch (code differs from the
  predicted) is a hard failure.
- **Git-safe.** One record per line, sorted by intent; a `merge` of two files unions
  by intent and keeps the earliest receipt per intent. A `check` verifies the file
  against chain state (re-reads `eth_getCode` at `predicted` and compares
  `codeHash`) and reports drift.
- **The view for humans** is derived, never edited: `deploy status` prints the
  table (done / pending / blocked:funds / drifted).

### 2.3 The deterministic factory and the deploy-and-call batcher

`0x4e59…956C` only does CREATE2 — it cannot call an initializer. For permissioned
contracts (`initialize(owner)`), deploy in **one** transaction through a
deterministically deployed **batcher** (itself a CREATE2 deployment of the same
package, at a fixed address on every chain):

```
Batcher.deployAndCall(bytes32 salt, bytes initcode, bytes initCall)
    → CREATE2(salt, initcode)   // the contract
    → (address).call(initCall)  // atomic initialize; revert if it fails
```

The batcher is a plain contract with no owner; its address is itself computed from
the same factory and a fixed salt, so the whole set (factory → batcher → contracts)
is reproducible.

A contract with per-chain constructor arguments can't be CREATE2'd with the same
address; the plan's answer: **constructor-free + initializer** (the pattern the
`account`/`wots` packages already use) so the initcode is constant. CREATE3 is
described as the escape hatch (§3) but not used by default.

### 2.4 Signers (R-5)

One interface, three implementations, all returning a signed raw tx (so the
broadcaster is identical):

```ts
interface Signer {
  address: string;
  send(tx): Promise<{ hash }>;        // or sign + broadcast through one path
}
```

- **raw key** — `--key 0x…`, `PRIVATE_KEY`/`DEPLOY_KEY` env, or hidden stdin prompt
  (never argv, never logged). Mirrors `eth/utils/launch/src/signer.js` (precedence
  key → mnemonic → hidden prompt).
- **floret** (web / linked) — the deployment page is a floret frontend: it builds
  the tx and asks the **floret host** to sign/send through the EIP-1193 provider,
  which is activation-gated (`SPEC-user-activation.md`): a deploy click is a user
  gesture, the host sees `activation: true`, the chain applies. The page never
  sees key material; it holds the deployment plan and the state file, and gets a
  tx hash back. This is the **web deployment** path compatible with floret's
  security model: `MessageChannel` to the host (standalone SW or linked page), the
  same envelope as any provider request, and the host is the only signer.
- **browser/QR** — for a human with a separate wallet, the CLI prints an unsigned
  tx / a wallet-connect-able payload; the signed bytes come back; the CLI
  broadcasts. Useful when no local key and no floret.

**The web deployer is the same package**: `@mythdao/deploy` ships a browser entry
(`src/web.js`) that takes the same config + state and calls the floret provider.
The CLI and the page share the intent/state logic, so a deploy started in the
browser can be resumed from a key (or the reverse).

### 2.5 Chains and funding (R-7, absorbing `launch`)

- Chain table: chainId, name, RPC list (ordered fallback), explorer v2 endpoint,
  default gas strategy, the factory address (same on all six — verified).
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
- **CREATE3** — use only where constructor args genuinely differ per chain;
  the plan instead pushes constants out of constructors (initializer pattern).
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
| D-2 | **factory + batcher** | Solidity `Deployer` wrapper for `0x4e59…956C` + the CREATE2 `Batcher.deployAndCall`; forge tests on anvil with the real factory | predicted == actual on CREATE2; atomic initialize; re-run refused; revert on mismatch |
| D-3 | **build** | `deploy build`: artifact → `initcode`, `salt`, `predicted`; content-hash `version`; a `deploy.config.json` shape | a project's contracts + addresses are computed offline from the config |
| D-4 | **state** | append-only per-chain state file, atomic write (temp+rename), merge-by-intent, `check` vs chain, `status` view | two concurrent writers produce a valid merged file; a resume skips done intents and continues pending |
| D-5 | **signers** | raw key (env/hidden prompt), floret web/extension signer (EIP-1193, activation-gated), browser/QR print | each produces the same signed tx for the same intent; a deploy started with one resumes with another |
| D-6 | **chains + funding** | six-chain table, RPC fallback, `blocked: funds` reporting, funding ported from `launch`/`deploy.sh` | a deploy on Base Sepolia from zero balance reports `blocked: funds`; after a top-up (any wallet) the same state resumes and finishes |
| D-7 | **permissioned/permissionless** | owner/initialize/finalize steps; the no-owner form | a permissioned contract is initialized atomically and renounced by a separate intent; a permissionless one needs no init call |
| D-8 | **verify** | Etherscan V2 + Blockscout verify with exact build inputs | all deployed contracts verify on the explorer |
| D-9 | **railgun removal** | delete the paths of §2.7; CI grep gate; `eth-utils`, `floret`, `sphinc-wallet`, `sc` build + tests green | `grep -ri railgun` returns nothing in those repos |
| D-10 | **pi-link coordination** | file-based intents (already) + a `deploy claim`/`status` message convention through pi-link; no dependency on pi-link itself | two agents split the six chains from one state file; a commit-merge of the two state files is clean |

Order: D-1 → D-2 → D-3 → D-4 → D-5 → D-6 → D-7 → D-8 → D-9 → D-10.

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
- **What "resumable by any wallet" means for provenance.** The state records the
  signer address/kind per tx; it does not (and must not) record a key. A resume by
  a different wallet is visible in the records — which is desirable for auditing.
- **Verification against the exact build.** Metadata hash differences change the
  initcode and therefore the address; the build step must pin the compiler,
  settings and metadata, and `version` must cover all of it.
- **Railgun removal is cross-repo.** It touches `eth-utils` (contract-api,
  private-rail, railgun-vendor), `sphinc-wallet/web`, `sc`, `floret`; each has its
  own lockfile/tests. D-9 is a separate PR chain, not one commit.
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
- **No CREATE3 by default** — described as the escape hatch for per-chain
  constructor args, which the constructor-free rule avoids.
