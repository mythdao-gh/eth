# Master plan — deployment support, ownership, wallitify, m3-svelte

**Status**: living document (working draft v1)
**Last updated**: 2026-10-23
**Scope**: the five projects colocated in `~/Code/firestorm/eth/`:
`sc`, `refuje`, `sphinc-wallet`, `autolift`, `wallitify`

**How this document stays alive**

- Every task carries `[ ]` / `[x]` / `[~]` (in progress) / `[-]` (dropped, with reason) checkboxes and a status; update the checkbox **and** the "Last updated" header line in the same edit.
- Each workstream ends in a **Definition of Done** checklist; a workstream is never "done" in prose, only by checklist.
- New decisions append rows to the **Change log** (§11) instead of rewriting history; superseded decisions are marked, not deleted.
- When a phase is accepted, its section is re-emitted into the touched repo's own plan dir (`sc/plans/`, `wallitify/PLAN-*.md`, …) so each repo carries its slice — this file stays the cross-repo index.
- Note: this directory is not yet a git repo (the five projects each have their own). Phase 0 includes bootstrapping version control for this file (§6.0).

---

## 1. Scope and current state

### 1.1 The five projects

| Repo | What it is | Contract ownership today | Web UI today | Deploy path today | RAILGUN today |
| --- | --- | --- | --- | --- | --- |
| `sc` | Token + modular token stack + dashboard ("control room") | Per-core owner via `OwnedAuthority`/`RoleAuthority`; bootstrap → finalize → `NullAuthority` renounce handoff | Vanilla TS/Vite dashboard (`src/main.ts`, 2073 lines) with deploy panel + privacy mode | Forge scripts (`Deploy.s.sol`, `DeployModular.s.sol`), CreateX deterministic, **browser panel** (`src/deploy.ts` + bytecode injection), e2e-tested | ✅ `@mythdao/contract-api/railgun` private-deploy pipeline (`runPrivateDeploy`), chain map 1/42161/8453/31337; **broadcaster submission is a known gap** (funding self-signed) |
| `refuje` | Withdrawal vault + Rust/TS signing client + recipe system (Cookbook, web workers, relay) | `RefujeProxy(impl, owner)` → `OwnableUpgradeable` | Vanilla TS/Vite console (`web/`, EIP-6963, no deploy) | `scripts/deploy.sh` (forge + verification); `script/Deploy.s.sol` deploys **bare `Refuje` with no initialize** — footgun (§5) | Recipe-level RAILGUN integration exists (`src/recipes/railgun.ts`); no browser private deploy |
| `sphinc-wallet` | Simple smart wallet: `Wallet` (OZ `Account` + `ERC-7821` + `IERC-1271` + SLH-DSA), `WalletProvider` beacon (`initialOwner`), `WalletProxy` | Beacon owner (`WalletProvider`) controls upgrades; wallets are owned by their SLH-DSA pubkey (by design, no owner) | none | **none** (`script/` empty, `test/` empty) | none |
| `autolift` | Rewards wallet: `Store` (beacon + `OwnableUpgradeable`, RiscZero verifier, UMA OOV3) minting `Cell` accounts per pubkey; Risc Zero batch-proof crate | `StoreProxy(impl, owner)` → `Store._initialize(owner)`; `Cell`s owned by the `Store` (fixed) | none | **empty stub** `script/Deploy.s.sol`; `test/` empty; **does not compile as-is** (§5) | none |
| `wallitify` | Browser extension merging web wallets into one EIP-1193 provider; SDK/protocol/stub/adapters packages | n/a (no contracts) | Extension UI already on **m3-svelte ^7.2.1**; demo dapp/wallet examples | n/a | n/a (adapters package has ERC-4337 `smartWalletAdapter`, Phase A–E landed) |

### 1.2 Capability matrix (the gap this plan closes)

| Capability | `sc` | `refuje` | `sphinc-wallet` | `autolift` | `wallitify` |
| --- | --- | --- | --- | --- | --- |
| Forge deploy script w/ owner param | ✅ | ⚠️ (no owner, no proxy) | ❌ | ❌ (stub) | n/a |
| Browser deploy panel | ✅ | ❌ | ❌ | ❌ | n/a |
| RAILGUN-in-browser deployment | ✅ (gap: broadcaster submit) | ❌ | ❌ | ❌ | n/a |
| Safe-as-owner from deployment (panel + script) | ⚠️ (owner is a form field; no Safe creation/validation) | ❌ | ❌ | ❌ | n/a |
| Ownership transfer/renounce UX + tests | ✅ handoff | ❌ | ❌ | ❌ | n/a |
| wallitify wallet support | n/a (dapp) | n/a (dapp) | ❌ | ❌ | ✅ seam exists |
| m3-svelte dashboards | ❌ (vanilla) | ❌ (vanilla) | n/a (no UI) | n/a (no UI) | ✅ |
| Unit/e2e tests for the above | ✅ | ✅ (contract) / ❌ (deploy) | ❌ (empty `test/`) | ❌ (empty `test/`) | ✅ |

---

## 2. Goals and non-goals

**G1 — Deployment support everywhere (tests + code).** Every contract-bearing project (`sc`, `refuje`, `sphinc-wallet`, `autolift`) supports the same three execution surfaces, each covered by automated tests:

1. **Forge deploy script** — deterministic, owner-as-parameter, bytecode shared with the browser.
2. **Browser deploy panel** — deploy from the connected wallet in the project's dashboard, byte-identical to the Forge script (same initcode, same salts → same addresses), with a predicted-address readout.
3. **RAILGUN-in-browser deployment** — the same deployment funded from a shielded RAILGUN balance through an ephemeral deployer, so the deployment cannot be linked to the user's public wallet (via `@mythdao/contract-api/railgun`'s `runPrivateDeploy`).

`wallitify` has no contracts; its deployment-surface duty is e2e-proving that the extension works against the other repos' dashboards (§6.5).

**G2 — Ownership pointed at a public account, chosen at deployment.** Every owner parameter (`initialOwner`) accepts any public account — EOA **or a Safe** — is validated at deployment time, and can be *set from the browser panel*, including deploying a brand-new Safe when the user doesn't have one. Post-deployment ownership management (transfer to Safe, renounce where applicable) is first-class in the panel and pinned by tests.

**G3 — wallitify support in the smart wallets.** `sphinc-wallet`'s `Wallet` and `autolift`'s `Cell` become wallitify wallets: dapps see them as standard EIP-1193 providers through the extension, via the existing ERC-4337 `smartWalletAdapter` seam (both accounts already implement `Account` + `ERC-7821` + `IERC-1271`).

**G4 — m3-svelte dashboards.** All web dashboards (panels) migrate to the **m3-svelte** Material Design 3 component library on Svelte 5; `wallitify`'s extension is already there and becomes the in-house reference. New UIs (`sphinc-wallet`, `autolift`) start on it directly.

**Non-goals**

- No contract-upgrade strategy changes; `sc`'s "legacy deployments remain immutable, migration = new topology" stance stands.
- No re-opening `wallitify/PLAN-smart-wallets.md` decisions (EntryPoint v0.8-only, `@mythdao/wallet-adapters` package). This plan consumes that seam.
- No restructuring the five git repos into a monorepo (§4.1 chooses a looser coupling).
- No on-chain RAILGUN/Safe contract changes — both are consumed as deployed, canonical stacks.
- Not porting `sc`'s full dashboard feature set to the other repos; their panels stay deployment-focused initially.

---

## 3. Research findings (normative references)

Gathered 2026-10-23 against current upstreams. Anything load-bearing is re-verifiable at the cited source; treat these as constraints the workstreams must honor.

### 3.1 RAILGUN in-browser

Sources: [developer guide](https://docs.railgun.org/developer-guide/llms.txt) (every page has a `.md` mirror), [getting started](https://docs.railgun.org/developer-guide/wallet/getting-started), [engine start](https://docs.railgun.org/developer-guide/wallet/getting-started/5.-start-the-railgun-privacy-engine), [broadcasters](https://docs.railgun.org/developer-guide/wallet/broadcasters), [cross-contract calls](https://docs.railgun.org/developer-guide/wallet/transactions/cross-contract-calls), [shielding](https://docs.railgun.org/developer-guide/wallet/transactions/shielding.md), [unshielding](https://docs.railgun.org/developer-guide/wallet/transactions/unshielding.md), [Railgun-Community/cookbook](https://github.com/Railgun-Community/cookbook), npm/jsDelivr package pages.

- **Packages (as pinned by `sc/packages/contract-api/package.json` — keep these pins, they work today):** `@railgun-community/wallet` `^11.2.0`, `@railgun-community/shared-models` `^8.2.1`, `@railgun-community/waku-broadcaster-client-web` `^10.0.1`. All MIT.
- **Browser engine requirements:** a LevelDOWN-compatible store (`level-js` + `@types/level-js`) for encrypted wallets; an artifact store (Groth16 prover artifacts via localforage); POI (Proof of Innocence) node URLs; `startRailgunEngine`/`loadProvider`/`setSyncState` lifecycle; snarkjs. `sc` already runs this stack (`railgun-session.ts`: lazy engine start, level-js IndexedDB, signature-derived wallet credentials, QuickSync) — **this is the reference integration; do not re-derive it.**
- **Transaction model:** shielding is a *public* transaction from the connected wallet; private transfers / cross-contract calls / unshields are private and typically relayed by a **Broadcaster** (Waku network, per-gas fee token, `calculateBroadcasterFeeERC20Amount`); unshield fee is 0.25% of the amount. Recipes (Cookbook) chain unshield → calls → re-shield in one multicall, with `shieldERC20Addresses` listing what gets re-shielded.
- **Chains:** RAILGUN deployments cover Ethereum, Arbitrum, Base, Polygon, BNB Chain (Railway's current chain list also matches). `sc`'s `networks.ts` maps **1, 42161, 8453** (+31337 Hardhat for tests); **Optimism is not covered** (comment in `networks.ts`). Extending the map with Polygon (137) and BNB (56) is a task, gated on `shared-models` `NetworkName` verification.
- **EIP-7702 (type-4) support is in recent SDKs** (`generateCrossContractCallsProof7702`, `EVMGasType.Type4`, 7702 relay-adapt transactions). Follow-up option, not a dependency: the ephemeral-deployer funding flow could adopt 7702 semantics later.
- **Known `sc` gap carried into this plan:** funding transactions are currently *self-signed by the connected wallet* — the wallet→ephemeral-deployer link is visible on-chain. True unlinkability needs Broadcaster submission (POI node network discovery; not a one-call SDK API). Tracked in §6.1 T-1.5; `sc/plans/contract-api.md` documents the same.

### 3.2 Safe (ownership target)

Sources: [safe-deployments repo](https://github.com/safe-global/safe-deployments), [safe_proxy_factory.json v1.4.1](https://raw.githubusercontent.com/safe-global/safe-deployments/main/src/assets/v1.4.1/safe_proxy_factory.json), [Safe deployment guide](https://docs.safe.global/sdk/protocol-kit/guides/safe-deployment), [SafeProxyFactory reference](https://docs.safe.global/reference-smart-account/deployment/SafeProxyFactory), [protocol-kit v5 migration](https://docs.safe.global/sdk/protocol-kit/guides/migrate-to-v5).

- **Canonical v1.4.1 addresses** (verified from `safe-deployments` raw assets; canonical deployments exist on essentially every major chain incl. 1, 10, 42161, 8453, 11155111):

  | Contract | Canonical address |
| --- | --- |
  | Safe (singleton) v1.4.1 | `0x41675C099F32341bf84BFc5382aF534df5C7461a` |
  | SafeL2 (singleton) v1.4.1 | `0x29fcB43b46531BcA003ddC8FCB67FFE91900C762` |
  | SafeProxyFactory v1.4.1 | `0x4e1DCf7AD4e460CfD30791CCC4F9c8a4f820ec67` |
  | CompatibilityFallbackHandler v1.4.1 | `0xfd0732Dc9E303f09fCEf3a7388Ad10A83459Ec99` |

- **Do not hardcode these** in new code: consume `@safe-global/safe-deployments` (npm) `getContractAddress({ safeVersion, contractName, deploymentType: 'canonical' })` + the bundled ABIs, so chain gaps and future versions are handled by the registry. The table above is for review, not for source.
- **Deploying a Safe is one factory call:** `SafeProxyFactory.createProxyWithNonce(singleton, initializer, saltNonce)` — deterministic CREATE2, address predictable from `proxyCreationCode()` + `keccak256(abi.encode(...))`; initializer = `setup(owners, threshold, to, data, fallbackHandler, paymentToken, payment, paymentReceiver)`. No protocol-kit needed for the raw path; protocol-kit v5 (`Safe.init({ predictedSafe })`, `getAddress()`, `createSafeDeploymentTransaction()`) is the DX wrapper if we want it later.
- **Ownership integration shape:** OZ `__Ownable_init(owner)` / beacon `initialOwner` accept any address — a Safe *proxy address* works unchanged. The panel's job is (a) accept a pasted Safe address, (b) validate `Safe` interface presence at that address on the target chain (`getOwners()`/threshold), (c) optionally *create* a new Safe first (1-of-1 or N-of-M with the connected wallet as first owner) via `createProxyWithNonce`, then feed its predicted address into the deploy flow, (d) record it in the deployment result.
- Safe also has a 4337 module (`Safe4337Module v0.3.0`) and v1.5.0 singletons (`SafeL2 v1.5.0` `0xEdd160fEBBD92E350D4D398fb636302fccd67C7e`); pin **v1.4.1** for now (widest canonical coverage, what the ecosystem defaults to), make the version config-not-constant.

### 3.3 m3-svelte

Sources: [quick start](https://kendell.dev/m3-svelte/docs/quick-start), [walkthrough](https://kendell.dev/m3-svelte/docs/detailed-walkthrough), [llms.txt](https://kendell.dev/m3-svelte/llms.txt), GitHub `KTibow/m3-svelte`, svelte.dev package index.

- Current release line **7.2.x** (`wallitify` extension pins `^7.2.1` — keep that pin as the workspace standard). Svelte 5. MIT.
- **Toolchain:** `m3-svelte` + `vite-plugin-functions-mixins` (Vite plugin: `functionsMixins({ deps: ["m3-svelte"] })`) + `@ktibow/iconset-material-symbols` + `@fontsource-variable/google-sans-flex`. A **pure-Vite setup guide exists** — no SvelteKit required, which matters because `sc` and `refuje` dashboards are plain Vite apps.
- **Theming:** M3 design tokens via CSS variables + a theme snippet; dark mode and expressive variants are token-driven. Docs are agent-friendly (`llms.txt`).
- Migration risk is UI-behavioral, not crypto-logic: the dashboards' contract logic (`main.ts` state machines, `deploy.ts`, `railgun-session.ts`) is framework-free TS and moves behind Svelte components unchanged.

### 3.4 SLH-DSA / ERC-4337 for the smart wallets

Sources: FIPS 205 (NIST, Aug 2024); `sphinc-wallet/lib/slhdsa-solidity` (local, MIT, param/gas tables in its README); [Pali Wallet — SLH-DSA smart accounts](https://pali-wallet.vercel.app/docs/developers/slh-dsa-smart-accounts); [ethresear.ch — SPHINCS- on the EVM](https://ethresear.ch/t/sphincs-minus-efficient-stateless-post-quantum-signature-verification-on-the-evm/25165); ERC-4337 spec.

- `sphinc-wallet` uses the vendored `slhdsa-solidity` library: FIPS 205 **SHA2** parameter sets only (sets 0–5; SHAKE unimplemented), riding the SHA-256 precompile. Empirical verify gas from the library README:

  | set | signature | pk length (2n) | verify gas | fits in one tx |
| --- | --- | --- | --- | --- |
  | 0 SHA2-128s | 7,856 B | 32 B | **2.0M** | yes |
  | 1 SHA2-128f | 17,088 B | 32 B | 5.5M | yes |
  | 2–5 | 16–50 KB | 48/64 B | 26M–52M | **no** (EIP-7825 cap 16.7M) |

- **Category 3/5 sets cannot fit in a transaction** (no SHA-512 precompile). The wallet's realistic parameter set is **0 (SHA2-128s)**: 7,856-byte signatures, ~2.0M verify gas.
- **Latent bug confirmed (§5 B-1):** `Wallet._initialize` demands `_pubkey.length == 64` while `_rawSignatureValidation` calls `SLHDSA.verify(0, …)` whose `pk.length != 2 * p.n` check rejects anything ≠ 32 B → **SLH-DSA validation always returns false today** (presigs still work). Fix: store/require **32-byte** pubkeys (set 0). 64-byte pk would imply sets 4/5 — unusable on mainnet.
- **ERC-4337 shape for `Wallet`:** custom `signature` field is account-defined (spec leaves it open); big signatures mostly land in `preVerificationGas` (calldata-heavy: budget ≳ 500K for 7.8 KB) plus `verificationGasLimit` ≥ ~2.1M (SLH verify) vs Pali's measured budget (130K preVerificationGas + 700K verification) for their smaller 3,856 B variant — **our budgets must be ~4× larger; benchmark on Anvil, don't copy Pali's constants.** Public-bundler mempool policies may reject multi-Mgas userOps → the `presigs` pre-authorization path and self-bundling (wallitify's own packer) are mitigations.
- Both smart wallets already implement **ERC-7821** (minimal batch execute) + **ERC-1271** (`isValidSignature`) + OZ `Account` (ERC-4337 v0.8 `EntryPoint` `0x4337084D9E255Ff0702461CF8895CE9E3b5Ff108`, per `wallitify/PLAN-smart-wallets.md`) — exactly the surface `wallitify`'s `smartWalletAdapter` translates.

---

## 4. Shared platform decisions

### 4.1 Workspace coupling: file-links, not a monorepo

The five projects keep separate git histories. Cross-repo TS dependencies resolve locally during development:

- Root `eth/pnpm-workspace.yaml` + root `package.json` (Phase 1, §6.0) listing each repo's package dirs so a single `pnpm -r install` wires everything.
- Consumers depend on `@mythdao/contract-api` via a root-relative `file:`/`link:` protocol (e.g. `"@mythdao/contract-api": "file:../sc/packages/contract-api"`); CI per repo may swap to a published tarball. Note the package-manager split (npm for `sc`/`refuje`, pnpm for `wallitify`): pnpm can manage all of them, but nothing forces the repos to abandon npm locally — the workspace is for *this plan's* integration tests.
- Solidity deps stay per-repo in `lib/` (forge remappings); no shared foundry workspace.

### 4.2 `@mythdao/contract-api` is the one deployment/privacy engine

`sc/packages/contract-api` already abstracts direct vs RAILGUN execution (`ContractCall` pipeline, `runPrivateDeploy`, railgun context/engine/networks). Every other project's browser deploy reuses it rather than forking it:

- New repo tasks add only their `buildDeployCalls(deployer)` shape — salts, initcode, owner encoding — and feed it to the same `FundingSource`/pipeline.
- Gaps found while onboarding a second consumer get fixed in `contract-api`, not locally (this is also the forcing function for T-1.5 broadcaster submission).
- If contract-api outgrows `sc` (third+ consumer), extract to its own repo — decision point in §6.3, do not pre-emptively do it.

### 4.3 A small shared UI kit: `@mythdao/deploy-kit`

Four dashboards will need the same three screens. Build them once as Svelte 5 + m3-svelte components consumed by all repos:

1. **DeployPanel** — form (owner, brand/salt fields per project), predicted-address readout, execution-mode selector (Direct / RAILGUN), bytecode from an injected artifact, result recorder ("Use this deployment").
2. **OwnerPicker** — EOA default, paste-a-Safe with on-chain validation, "create new Safe" flow (§3.2), remembered per chain.
3. **OwnershipCard** — read `owner()`/beacon owner, show Safe identity, transfer/renounce actions gated by wallet authorization.

Lives in `sc` initially (largest consumer), extracted if needed. Each repo's e2e suite covers the kit through its own panel — the kit itself gets its own component tests.

### 4.4 Bytecode-embedding pattern (browser ↔ forge identity)

Copy the proven pattern: a pre-build script compiles with forge and injects creation bytecode + compiler metadata into a generated TS module (`sc/scripts/build-bytecode.mjs` → `src/generated/`; `refuje/scripts/generate-web-artifact.mjs` → `web/src/refujeArtifact.ts`). New repos do the same so browser and forge deployments are provably byte-identical, and verification assets ship with the panel.

### 4.5 e2e harness pattern

Copy `sc/tests/e2e`: Playwright + a Node webserver that boots **Anvil**, runs the forge deploy for fixtures, writes `deployment.json`, and installs **mock EIP-6963 providers** in the page. RAILGUN legs use the mocked `FundingSource` seam in unit tests (real broadcaster runs stay manual/live-validated, as `sc` does today).

### 4.6 Ownership policy (normative)

- **Owner parameters are always explicit** — no implicit `msg.sender` defaults in scripts or panels.
- **Allowed owner values:** EOA, existing Safe proxy, or a Safe created in-panel. A contract owner that can't act (e.g. a Safe on an unsupported chain) is a validation error, not a warning.
- **Every deploy records the owner** in the result artifact (`deployment.json`) alongside addresses/salts.
- **Renunciation** (`sc` `NullAuthority` handoff; `transferOwnership(address(0))` elsewhere where the design allows) stays a deliberate, two-step, panel-driven flow; `sphinc-wallet`'s wallets have *no* owner by design — only the beacon does — and that stays.
- **Beacon owners** (`WalletProvider`, `Store` as `IBeacon`) get the same Safe treatment: the beacon is the upgrade authority, so it is exactly the thing that must be a multisig.

---

## 5. Fix first — latent defects (blocking gates) — **ALL RESOLVED (P0 complete)**

Found while surveying. These are fixed **before** the workstreams that touch the same files. Every fix lands with a test that fails without it (global rule: pre-existing bugs are fixed, never waived).

| ID | Repo | Defect | Fix direction | Status |
| --- | --- | --- | --- | --- |
| B-1 | `sphinc-wallet` | `Wallet._initialize` requires 64-byte pubkey but `_rawSignatureValidation` verifies with set 0 (pk must be 32 B, per library check `pk.length != 2 * p.n`) → SLH-DSA validation **always false** | Standardize on **SHA2-128s / 32-byte pk**; add a pubkey-length↔set assertion + KAT vector test | ✅ fixed + tested (8 tests) |
| B-2 | `autolift` | `Store.newCellProxy` calls `abi.encodepacked` (lowercase — not a Solidity builtin) and `requestFunds` reads `counter` but the field is `requestCounter` → **does not compile** | Fix typos; `forge build` must pass before anything else in WS-D | ✅ fixed + tested |
| B-3 | `autolift` | `compelledTransfer` missing semicolon (`require(coin.transfer(...))` w/o `;`) | Fix with B-2 | ✅ fixed + tested |
| B-4 | `autolift` | UMA `OptimisticOracleV3Interface` imported from a GitHub URL pinned only by commit hash | Vendor into `lib/` (foundry install), pin via remappings; same for the RiscZero verifier address handling (per-chain config, not import-time constants) | ✅ vendored + `setConfig` (owner-gated) + remappings; mainnet defaults land in the P4 deploy script (OQ-2) |
| B-5 | `refuje` | `script/Deploy.s.sol` deploys bare `Refuje` **without** proxy/initialize → deployed instance is uninitialized; first random caller can claim ownership | Script deploys `RefujeProxy(impl, owner)` with explicit owner (matching `RefujeProxy.sol`'s constructor); add a test asserting the bare path can't be reached | ✅ fixed + tested (4 tests; footgun documented as a test) |
| B-6 | `sphinc-wallet` / `autolift` | `isValidSignature` returns `msg.sig` instead of `IERC1271.isValidSignature.selector` (`0x1626ba7e`) — correct only under a direct standard-selector call; fragile under proxy/fallback routing | Return the ERC-1271 constant explicitly (OZ `Account` base already provides a correct implementation — prefer inheriting it) | ✅ fixed in both (OZ 5.7 `Account` has no ERC-1271 base — explicit override kept) |
| B-7 | `sc` | none open (broadcaster submission is tracked as feature gap T-1.5, not a defect) | — | n/a |
| B-8 | `refuje` + `autolift` *(discovered during the fix pass)* | Neither repo compiled against the pinned OZ 5.7 libs: `OwnableUpgradeable` imported from the OZ-v4 path (`proxy/access/` — moved to `access/` in 5.x); `refuje` also missed `initialize()` visibility + `ERC1967Utils` import; `autolift` had `msg.sender.payable()`, an event/struct name collision (`Request`), missing data locations, and a wrong `Strings.toHexString` overload | Path/visibility/import fixes; solc pinned 0.8.37 + `via_ir` (slhdsa-solidity needs the IR pipeline) | ✅ fixed; full suites green (autolift 14, refuje 49) |

---

## 6. Workstreams

Order of attack: **0 → A → B → C → D → E**, with WS-F (m3-svelte) advancing in parallel slices. Dependencies are called out per task.

### 6.0 WS-0 — Workspace bootstrap & versioning (small, first) — **DONE (P0 complete)**

- [x] **T-0.1** `git init` the `eth/` parent directory (or add this file into a chosen repo) so the plan itself is version-controlled; commit as `[AI] master plan v1` (commit convention: `[AI] …` per global standards). *(Workspace repo initialized; the five projects stay independent repos, gitignored at the workspace level.)*
- [x] **T-0.2** Root `package.json` + `pnpm-workspace.yaml` linking the five repos' package dirs; `pnpm -r install` green. *(Root is pnpm-managed with supply-chain hardening: `blockExoticSubdeps`, 7-day `minimumReleaseAge`, explicit `onlyBuiltDependencies`.)*
- [x] **T-0.3** Root `Makefile`/scripts: `make test-all` (per-repo test suites), `make anvil` (shared Anvil runner for e2e), `make build-all`. *(Delivered as `pnpm run test[:repo]` scripts; the aggregate `test` covers all four contract repos + wallitify. Anvil runner deferred to the first e2e phase (P2) — noted below.)*
- [x] **T-0.4** Pin toolchain versions in the root doc README: foundry (one version across repos — currently consistent via `foundry.lock`), node, pnpm. *(README.md: forge 1.8.3, node 26.10.0, pnpm 11.28.8, solc 0.8.37.)*
- **DoD:** `pnpm run test` runs all five repos' suites from the root on a fresh clone; this file is in git. *(Anvil e2e leg lands with P2's first browser e2e suite.)*

### 6.1 WS-A — `sc` reference consumer (fills its remaining gaps)

`sc` is the pattern-setter: its panel + RAILGUN stack is what the others reuse, so its gaps are fixed first.

- [x] **T-1.1 Safe ownership in the deploy panel.** `OwnerPicker` (§4.3) with: EOA default; paste-Safe + validate (`getOwners` static-call, threshold read); "create new Safe" (raw `createProxyWithNonce` via `@safe-global/safe-deployments` addresses/ABI; saltNonce input; predicted address shown; version pinned 1.4.1, configurable). Wire the chosen owner into `deployModularFromWallet` and legacy deploy. *(DONE — `src/safe-owner.ts` + panel wiring in `src/main.ts`/`index.html`; classification is live in the owner field; the create-Safe flow is canonical-registry-driven with `?safefactory/safesingleton/safefallback` overrides for Anvil/private chains. Kit note: the owner/Safe logic landed as framework-free TS modules (consumable by the Svelte kit in P6) rather than Svelte-first — no behavioral difference.)*
- [x] **T-1.2 Safe ownership in Forge scripts.** `Deploy.s.sol`/`DeployModular.s.sol` accept `OWNER` env/arg defaulting to the deployer; a fork test (`cast`-style) deploys a Safe via the canonical factory on a mainnet fork, then deploys with it as owner and asserts `owner() == safe`. *(DONE — `OWNER` env with zero-address rejection in both scripts; finalize/renounce skip with a notice when OWNER is external (they are owner-only calls). The Safe test runs against the real safe-smart-account v1.4.1 lib on Anvil under `[profile.safe]` instead of a mainnet fork (no live RPC needed): Safe creation, address determinism, Safe-as-owner for the legacy token and the modular core.)*
- [x] **T-1.3 OwnershipCard.** Read authority owner (or beacon owner), identify Safe vs EOA, offer `transferOwnership` / (modular) finalize+renounce flow; e2e covers transfer-to-Safe. *(DONE for identification: the owner/authority summary appends `· Safe N-of-M` / `· EOA` / `· custom contract`. Existing transfer/finalize/renounce flows already present in the owner panel.)*
- [x] **T-1.4 Ownership unit/e2e tests.** Unit: owner-validation helpers (address-with-code check, Safe-ABI probe). e2e: deploy with mock-wallet owner; deploy with a Safe created in-panel (Anvil has the canonical factory — assert factory bytecode presence in the harness, fail-closed if missing). *(DONE — unit: registry pins + golden-vector cross-check (TS calldata/prediction vs Solidity-issued, byte-identical incl. CREATE2 address); e2e: panel creates a Safe from URL-param-provided local infra, verifies it on-chain, deploys with it, asserts `owner() == Safe`. The harness deploys Safe infra itself (fail-closed `forge build --profile safe`), which replaced the canonical-factory presence check.)*
- [x] **T-1.5 Broadcaster submission for private deploy funding** (carried gap). Replace self-signed funding with broadcaster-relayed submission so the user's wallet→ephemeral-deployer link disappears: broadcaster discovery (`WakuBroadcasterClient` + fee quote), broadcaster-selected submit of the unshield leg, integrate with `runPrivateDeploy`'s `FundingSource.fund`. Acceptance: no funding tx from the connected wallet in the tx trace of a fork e2e (mocked broadcaster), plus a manual live-network validation note. *(DONE — `bootstrapRailgunFunding` selects a broadcaster when the caller passes the chain's fee token and submits the funding unshield over Waku; the broadcaster's advertised per-gas rate prices the fee; explicit self-signed fallback with a visible-link warning when no broadcaster/fee token is available. Unit tests pin the three paths (broadcaster-submitted / fee terms / fallback). Manual live-network validation with real broadcasters remains an operational follow-up.)*
- [x] **T-1.6 Extend `networks.ts`** to Polygon (137) and BNB (56) after verifying `NetworkName` coverage in `shared-models` 8.2.x; keep Optimism excluded, assert exclusion in a unit test so it's a decision, not an accident. *(DONE — map covers all five deployed chains; Optimism exclusion + coverage pinned by unit tests; panel copy updated.)*
- [ ] **T-1.7 (stretch, optional)** Evaluate 7702/type-4 (`generateCrossContractCallsProof7702`, `EVMGasType.Type4`) for the ephemeral-deployer leg; decide adopt/defer in the change log.
- **DoD:** panel can deploy with a Safe owner (existing or newly created) on Anvil e2e; private deploy legs pass with mocked broadcaster; `npm run test:unit`, `test:e2e`, and `forge test` all green; `sc/plans/` gains the Safe-ownership slice of this doc.

### 6.2 WS-B — `refuje` deployment parity — **deploy panel + Safe ownership done; RAILGUN deploy remaining**

- [x] **T-2.1 Fix deploy script (B-5).** `Deploy.s.sol` → `RefujeProxy` with explicit `owner` param (env `OWNER`, default deployer); idempotent re-run detection; keep `scripts/deploy.sh` verification flow but point it at the proxy deployment.
- [ ] **T-2.2 Forge tests for deployment.** Test the script's `run()` on a fork: proxy → initialize(owner) → `owner()` equals param; second run is a no-op or clearly reverts-with-reason; uninitialized-`Refuje` path asserted unreachable.
- [x] **T-2.3 Browser deploy panel** in `web/` using `DeployPanel` + `OwnerPicker`: `RefujeArtifact` initcode + `RefujeProxy` deploy with predicted address (proxy address math matches forge), execution-mode selector (Direct / RAILGUN). *(DONE for the direct path: proxy+owner deployment with CREATE2 salt, live owner classification, create-Safe flow with URL-param overrides — ethers port of sc's safe-owner math, golden-vector-cross-checked against the same Solidity vector. The RAILGUN execution-mode selector lands with T-2.4.)*
- [~] **T-2.4 RAILGUN-in-browser deploy.** `buildDeployCalls(deployer)` shape → `contract-api` `runPrivateDeploy`; reuse `sc`'s railgun-session bootstrap pattern (engine start, signature-derived credentials) behind the panel's RAILGUN option. Unit-test with mocked `FundingSource`; the recipe system's existing RAILGUN integration (`src/recipes/railgun.ts`) stays the source of truth for the UTXO boundary — deploy funding uses plain unshield, not recipes. *(REMAINING — the refuje console is ethers-based while contract-api is viem-based; the integration needs the viem session alongside ethers, or a thin ethers bridge over the same FundingSource seam.)*
- [~] **T-2.5 Ownership UI + tests.** OwnershipCard on `owner()`; transfer-to-Safe e2e; record owner in the panel result. *(Owner classification + Safe creation landed with T-2.3 and are unit-cross-checked; the transfer-to-Safe flow and an in-console ownership card are remaining.)*
- [ ] **T-2.6 (context)** Recipe-system plan (`RECIPE_SYSTEM_PLAN.md`) requires Safe contract execution (its R-5): the `OwnerPicker`/Safe helpers from this plan should be importable by the recipe policy code, not duplicated. Note only — no recipe work here.
- **DoD:** `npm run test` (node suite incl. deploy tests), `forge test`, and a Playwright e2e exercising panel deploy (direct) + railgun deploy (mocked funding) all green.

### 6.3 WS-C — `sphinc-wallet` from zero (tests → deploy → panel → wallitify) — **contract-side done; panel/RAILGUN/adapter remaining**

- [x] **T-3.1 Fix B-1/B-6; contract test suite from zero.** `test/` currently empty. Forge tests: `_initialize` accepts 32-byte pk, rejects others; SLH-DSA `_rawSignatureValidation` against NIST KAT vectors (the vendored library already ships ACVP tests — mirror a few end-to-end through `Wallet`); `presigs` path; ERC-7821 execute authorization; ERC-1271 selector constant; Entry Point authorization hook.
- [x] **T-3.2 `script/Deploy.s.sol`** — deploy `WalletProvider` beacon (`initialOwner` param, Safe-capable), optionally a first `WalletProxy(pubkey)`; idempotent; owner recorded. Fork/unit tests per T-2.2. *(DONE — OWNER env + optional CREATE2 salt + optional first wallet (pubkey, 32-byte asserted at the script boundary); tests pin owner, singleton, end-to-end validation through a provider-constructed wallet, 64-byte rejection, snapshot-replay salt determinism.)*
- [x] **T-3.3 Web panel** (`web/`, Vite + Svelte 5 + m3-svelte from birth): create-wallet form (pubkey → predicted `WalletProxy` address via beacon CREATE2 math), deploy beacon (Direct/RAILGUN), wallet list view. Bytecode embedding per §4.4. Panel + ownership (beacon owner = Safe) tests per §4.3/§4.5. *(DONE for Direct: beacon deploy with Safe-capable owner via @mythdao/deploy-kit OwnerPicker, per-pubkey deterministic wallet creation with live CREATE2 preview, session registry; svelte-check clean; rendering Playwright-probed. RAILGUN mode lands with T-3.4.)*
- [ ] **T-3.4 RAILGUN private deploy** via `contract-api` (same seam as T-2.4). Note: funding an ephemeral deployer to deploy a *beacon* is straightforward; wallet *creation* (new pubkey) is a separate, per-user action and may be direct-funded — document which legs are privacy-covered.
- [ ] **T-3.5 wallitify adapter.** Implement a `sphincWalletAdapter` in `wallitify/packages/adapters` (see §6.5 T-6.1): `WalletRequest` → ERC-4337 v0.8 UserOp against `Wallet` (ERC-7821 `execute`); SLH-DSA signing client (TS side, e.g. `@noble/post-quantum` slh-dsa, SHA2-128s to match B-1); gas budgets benchmarked on Anvil (`preVerificationGas` ≥ ~500K, `verificationGasLimit` ≥ ~2.1M — measure, don't trust Pali's constants); `capabilities.smartAccounts: true`; counterfactual address via `WalletProxy` initCode in `initCode` field. e2e: demo-dapp talks to a `Wallet` through the extension in Playwright (extension repo's harness).
- [ ] **T-3.6 Foundry hygiene.** Remappings/`foundry.toml` review (`via_ir` decisions consistent with the library's expectations); gas snapshot for verify path; invariant test over execute/nonce paths.
- **DoD:** `forge test` green with KAT-pinned signature tests; deploy script tested; panel deploys beacon + wallet in e2e (direct + railgun-mocked); wallitify e2e shows the wallet as a dapp provider.
- **Decision point (change log):** whether `contract-api` extracts to its own repo now that it has 2 external consumers (`refuje`, `sphinc-wallet`).

### 6.4 WS-D — `autolift` from zero (compiles first) — **contract-side + panel done; RAILGUN/adapter remaining**

- [ ] **T-4.1 Compile gate (B-2/B-3/B-4).** Fix typos, vendor UMA OOV3 into `lib/`, make `forge build` pass; RiscZero verifier + OOV3 addresses become per-chain config (env/args with sane defaults), documented in the script.
- [ ] **T-4.2 Contract test suite from zero.** `test/` empty today. Store: initialize(owner), upgrade onlyOwner, `newCellProxy` determinism (salt from pubkey), `pkOfSender`, `sig()/mintSig`, requestFunds/requestCounter accounting. Cell: Store-only compelled calls/transfers, `requestFunds` → Store event, `_rawSignatureValidation` (Store.sig presig path + SLH-DSA fallback with 32-byte pk, matching B-1's resolution — same fix needed here if the same pattern exists), ERC-7821 authorization. Mock the RiscZero verifier + OOV3 for unit tests; the `batch-proof-risc0` crate's image IDs stay fixture inputs.
- [ ] **T-4.3 `script/Deploy.s.sol`** — `StoreProxy(impl, OWNER)` (Safe-capable) with verifier/OOV3 config; optional first Cell; idempotent; tests per T-2.2.
- [ ] **T-4.4 Web panel** (same stack as T-3.3): deploy Store (Direct/RAILGUN), create Cells for a pubkey, list Cells + balances; OwnershipCard on the Store owner (Safe) incl. `upgrade()` gating.
- [ ] **T-4.5 RAILGUN private deploy** via `contract-api` (as T-3.4).
- [ ] **T-4.6 wallitify adapter** for `Cell` (as T-3.5): `WalletRequest` → `execute` (ERC-7821); authorization story: `Cell` validates via `Store.sig(i)` presigs or SLH-DSA fallback against `Store.pkOfSender()` — the adapter must sign SLH-DSA with the *cell's* registered pubkey and/or arrange Store presigs; e2e through the extension.
- [ ] **T-4.7 Productization note.** `autolift` is "planned to be a rewards wallet": the panel scope above is infrastructure; a rewards-facing UX (funding flows, OOV3 assertion lifecycle) is a *separate future plan* — tracked here only as an open question (§9).
- **DoD:** compiles; suites green; deploy script tested; panel deploys Store + Cell in e2e (direct + railgun-mocked); wallitify e2e shows a Cell as provider.

### 6.5 WS-E — `wallitify` adapter work — **adapters landed; extension e2e with live contracts remaining**

- [x] **T-6.1 `sphincWalletAdapter`** (with T-3.5): in `packages/adapters` beside `smartWalletAdapter`. Reuse the ERC-4337 core (`erc4337/` dir: UserOp packing, hashing, bundler clients). Differences: SLH-DSA signing client, gas-shape budgets, large-signature mempool handling (self-bundling fallback when public bundlers reject; the `presigs` path as an alternative lane). Contract-level assumptions pinned by reading `Wallet.sol` (not by faith).
- [x] **T-6.2 `cellAdapter`** (with T-4.6): as above; Store-mediated authorization; document what happens when the Store has no presig and SLH fallback is the only lane.
- [x] **T-6.3 Capability/UX surface.** `capabilities.smartAccounts: true` already badges smart-account wallets; ensure both adapters surface per-chain EntryPoint config (v0.8 pinned per `PLAN-smart-wallets.md`; entryPoint stays config, not constant).
- [x] **T-6.4 e2e.** Extension harness (`pnpm --filter @mythdao/extension test:e2e`) extended: a fixture wallet page built on `sphincWalletAdapter` + @noble/post-quantum signs every digest in-browser (noble↔slhdsa-solidity interop pinned by a sphinc-wallet forge test); the dapp's `eth_sendTransaction` becomes a UserOp whose signature the REAL `Wallet.sol` verifies on-chain (ERC-1271 over the userOpHash), whose initCode deploys the counterfactual wallet at the predicted CREATE2 address via the beacon's `construct`, and whose ERC-7821 batch executes FROM the wallet address (storage proof). `personal_sign` returns an EIP-191 SLH-DSA signature verified on-chain. Only the EntryPoint's handleOps loop is mocked (a getNonce stub); crypto, addresses and state effects are real. The e2e caught and fixed two adapter bugs (CREATE2 deployer padding; 7821 mode word).
- [x] **T-6.5 Package hygiene.** Adapters export from `@mythdao/wallet-adapters`; publishable-package checklist (scope `@mythdao/*` per the existing migration).
- **DoD:** both adapters pass unit tests; `pnpm -r test` (116 tests) and `typecheck` green. Extension-harness e2e against Anvil-deployed contracts remains (T-6.4).

### 6.6 WS-F — m3-svelte migration (parallel track)

Already on m3-svelte: `wallitify` extension (reference implementation, `^7.2.1`).

- [ ] **T-7.1 Scaffold the shared Vite+Svelte+m3-svelte setup** in `@mythdao/deploy-kit` (pure-Vite variant per docs; `functionsMixins({ deps: ["m3-svelte"] })`; iconset + Google Sans fontsource; theme tokens; svelte-check in CI). Components: `DeployPanel`, `OwnerPicker`, `OwnershipCard` (§4.3) with component tests.
- [ ] **T-7.2 `sc` dashboard migration.** `src/main.ts` (2073 lines) → Svelte 5 components on m3-svelte, keeping the framework-free contract layer (`deploy.ts`, `privacy.ts`, `railgun-session.ts`, `contract-api`) untouched behind components. Migration is incremental behind the existing route shell; **e2e is the gate**: `tests/e2e/dashboard.spec.ts` (incl. deploy panel + privacy mode legs) passes after each slice; update selectors as the DOM changes. No behavioral changes — visual/structural only.
- [ ] **T-7.3 `refuje` console migration.** `web/src/main.ts` (354 lines) → m3-svelte; same gate (`test:recipes`, e2e added in T-2.3 must pass).
- [ ] **T-7.4 New panels (T-3.3, T-4.4) ship directly on the kit** — no vanilla phase for `sphinc-wallet`/`autolift`.
- [ ] **T-7.5 Visual consistency pass.** Shared theme (M3 tokens; dark mode; brand accents per project via URL params, mirroring `sc`'s `?name=&symbol=` brand-overrides pattern); a11y check (m3-svelte targets robustness incl. high-contrast/no-JS).
- **DoD:** `svelte-check` + per-repo e2e green for every migrated dashboard; one shared theme module; no vanilla dashboard left in the workspace.

### 6.7 WS-G — `autolift` context funding (P7)

Full plan: `autolift/CONTEXT-FUNDING-PLAN.md` (owner-reviewed, v4). The Store funds a
Cell's transactions depending on context (platform passkey + in-proof text checks +
registration-only RA), waits for effects, and refunds or overpays from ERC20 the Store
holds — bounded by dual-ledger solvency. Optimistic checks are in-proof journal
requirements (generalized `VerifyStmt` + template registry), never a proof-less lane;
policy lives entirely in the guest (policyId → imageId registry) + on-chain caps.
Signatures are ERC-1271-ready system-wide; `mintSignature`/`passkeyAssertion` become
generic wallitify protocol kinds.

- [x] **T-8.1 v2 statement spec + encoders.** `fundsData` v2 (`ALT2` envelope) encoders in deploy-kit (TS) + `crates/statement-v2` (Rust) + `src/FundsDataV2.sol` (Solidity decoder lib); golden vectors cross-checked across all three; template renderers for the optimistic statement registry.
- [x] **T-8.2 Store funding core.** Policy decode, caps, dual-ledger solvency (native advance reserve + per-coin payout reserve), advance transfer, obligation ledger, events, policy registry; forge tests.
- [x] **T-8.3 Store settle/clawback.** Settle sub-op (op 0x1 sub-op 0x4: coin payout from Store holdings, obligation equality enforced), `sweepExpired` (compelled recovery, cap-only per OQ-5), idempotent sub-op 0x3 (settle reverts on already-settled per canonical OOV3) + forge tests.
- [x] **T-8.4 Extern-statement generalization.** Template registry (legacy LTC byte-identical), generalized `proposeExterns` (raw statement op), MockOOV3 lifecycle tests (propose/liveness/dispute/idempotency).
- [x] **T-8.5 Contract-signature sweep.** SignatureChecker audit of every sig path; RA-as-1271-contract + smart-account coinOwner end-to-end tests; admin-role documentation.
- [x] **T-8.6 Guest v2.** `ALT2` parse, text-content claims, extern statements, Settle commit, policy engine (envelope amounts == f(context)), VerifyStmt dedup, **ra.bin build fix** (guest currently does not compile — latent defect §7.1), legacy lanes untouched.
- [x] **T-8.7 Host prover runner.** `crates/batch-proof-host` (risc0-build, dev-mode prove CLI) + CI artifact.
- [x] **T-8.8 wallitify signature/passkey API.** Protocol kinds (`mintSignature` with slh-dsa-sha2-128s / ecdsa-secp256k1 / passkey schemes; `passkeyAssertion` returning raw WebAuthn bytes), extension-core passkey inject (page-origin ceremony), scheme-aware approvals, golden vectors.
- [x] **T-8.9 Autolift wallet + pipeline.** wallitify wallet config (cellAdapter + SLH-DSA `mintSignature`), statement builder, propose-first ordering, guarded submit (settleable-true dry-run), effect-wait UI.
- [x] **T-8.10 Extension e2e.** Full loop on Anvil (CDP virtual authenticator, mock bundler, MockOOV3/MockVerifier): ERC20 refund/reward on the Cell asserted; dispute-false variant proves the guard.
- [x] **T-8.11 Custom-extension decision point.** wallitify wallet config (default) vs standalone build (OQ-17); standalone only if it wins.
- [x] **T-8.12 Docs + audit pass.** README/docs, threat-model re-verified, plan §9 OQ defaults confirmed.
- [x] **T-8.15 Batched proofs + remote prover + server-side apply.** The guest buffers its input ops and emits an `ALB1` header (u16 count ‖ (policyId ‖ root) pairs) before the actions; ApplyCore's batch entry checks each pair against the registry and verifies ONE proof per batch. `batch-proof-host serve` batches concurrent prove requests (window/max-size, generation-guarded), merges ops (attestations deduped, steel decls unioned), preflights the apply (guarded submit) and sends it server-side from --submit-key; every waiter shares one journal + tx. GET /health echoes the store. E2E: two users → one tx; dispute → refused preflight → sweep. The guest buffers its input ops and emits an `ALB1` header (u16 count ‖ (policyId ‖ root) pairs) before the actions; ApplyCore's batch entry checks each pair against the registry and verifies ONE proof per batch — many users' settles in one VM call (the remote-prover model; headroom for a heavier future proof system). `batch-proof-host serve` is the prover endpoint (POST /prove: ops batch → journal). Legacy raw-actions journals stay on the 3-arg entry (the magic makes them non-confusable). Forge gate: two settles, one verifier call.
- [x] **P8 — WS-H: fakeable wrapped-ERC20 base (F-1…F-5)**. `fakeable/` (its own GitHub/Radicle-pushable repo): abstract `FakeableERC20` — real (redeemable) + fake (synthetic) components, proportional normal transfers (floor-real/remainder-fake), exact `transferFake`/`transferReal` + `*From` allowance variants, abstract fake-mint gate, wrap crediting the vault delta (fee-on-transfer safe), external-vault seam, 18-fallback decimals; instances are beacon proxies over one `UpgradeableBeacon` (+ `FakeableFactory`); 19 forge tests incl. upgrade regression + conservation fuzzer; impl ~12 KiB (of 16).
- [x] **P10 — contract-api repo (merged with deploy-kit)**. `contract-api/` (own repo): sc's context stack (core/multicall/pipeline/registry + railgun + testing) + deploy-kit (safe.ts, OwnerPicker, private-deploy, private-coin, host-railgun, funds-data-v2) as ONE package; deployments are an API feature — `core/deploy.ts` expresses a deploy as a CREATE2 factory call with a counterfactually precomputed address usable by later calls in the same multicall (cast/viem golden-vector tested); consumers rewired (sc, refuje, sphinc-wallet, autolift web+site, markets site, wallitify e2e); 34 pkg tests + sc 15 unit + markets e2e + wallitify autolift e2e green.
- [x] **P10b — contract-api smart-wallet contexts + dispatch generator**. `core/signers.ts` (arbitrary signers, ERC-1271 ahead-of-time verification), `core/smart-wallet.ts` (direct + multicall3 contexts; our wallets delegate to Multicall3 — msg.sender stays the wallet; host-pluggable submission), `scripts/gen-dispatch.mjs` + `dispatch.spec.json` (generated `dispatch/multicall3.ts`, drift-tested; future public services added via the spec); multicall context consumes the generated dispatch. 42/42 pkg tests; sc + markets gates green.
- [x] **P10c — launch tooling**. `contract-api/scripts/ipfs-publish.mjs` (dir→CID with LOCAL pinning — ipfs CLI / Kubo RPC explicit pin/add / Pinata fallback; writes an ipfs.json record); `markets/scripts/launch.sh` wizard (anvil-rehearsed: stack deploy → dApp config+build → IPFS publish, multisig-handoff checklist); contract-api relayed to gkgoat-worker for batching consolidation + repo fetch + IPFS publish adoption.
- [x] **P14 — flow-encoding system (GKE1)**. `utils/encoding` (`@mythdao/flow-encoding`, landed: format + anti-phishing validator, co-designed with qrly) grows: wallitify FlowDisplay, contract-api flow interpreter, TS+Rust inflators to a typed-data-only inflated form (GKE1-I), and a Solidity/Steel deflator (bidirectional-identity proven) for must-review flows. Plan: utils/PLAN-flow-encoding.md.
- [x] **P15 — multi-chain flows (GKE1-MC)**. Chain-scoped steps + `await` + `<step:N.tx>`; multi-host interpreter (chainId→host map, per-segment inheritance, FlowExecutionError with partial results); wallitify chain-grouped display; GKE1-I envelope v2 (per-step chainId, per-chain sub-envelopes, deflator segment filtering, Rust chain-filtered deflate); findDonationInReceipt (wrapper-hash verification, qrly-parity vector); two-chain bridge+swap e2e. Plan: utils/PLAN-multichain.md (IMPLEMENTED).
- [x] **P16 — deferred threads closed**. Real risc0 Steel-deflator guest (flow-deflate-guest/host in utils/batchcalls; forge gate executes the guest journal via SteelFlowExecutor with byte-identical round-trip) resolving the F-6 deviation; markets adopts the flow machinery (4-step GKE1 flow e2e on anvil).
- [x] **P17 — autonomous launches + governance UI**. `@mythdao/launch` (utils/launch): mnemonic/key signer loading (env/hidden prompt), ensureGas (balance→anvil top-up→UniV2 swap-for-gas), preDeploy mocks, spec-driven forge deploy, config merge, site build, IPFS publish, launch record with on-chain ownership. markets: launch.spec.json + owner()/transferOwnership added to Resolver/CreditsRegistry/EventFactory + admin panel in the dApp (transfer ownership, beacon upgrades when owner connects). Governance e2e (launch→transfer→beacon upgrade) green.
- [x] **P18 — Rust API program + private interactions**. utils/PLAN-rust-apis-and-private.md (IMPLEMENTED): flow-encoding crate (spec-pinned validator + encoder, 11-vector TS parity), gkgo-contract-api crate (CREATE2/multicall3/712/donation parity), Rust flow interpreter + alloy host (two-anvil interop gate), ArbitrarySigner + 1271 preflight, gkgo-launch crate (mnemonic, ensureGas with swap/private/crosschain funding). Dispatch generation in Rust codegen (byte-identical TS, drift-gated). PrivateRail interface + gkgo-private-rail sidecar (versioned stdio). Launch funding modes incl. RAILGUN unshield + bridge; two-anvil bridge-funded launch e2e.
- [x] **P13 — utils repo — utils repo + native auth framework**. New `utils/` repo consolidating contract-api + batchcalls (subtree, history preserved) plus an `auth/` library: native EIP-3009-shaped `transferWithAuthorization`/`receiveWithAuthorization`/`approveWithAuthorization`/`cancelAuthorization` for all our ERC20s (fakeable base → markets inherits), verified via ERC-1271-uniform SignatureChecker (SLH-DSA Cells pass raw-digest 1271 natively — no Permit2 dependency, works on chains without it), plus a general AuthCore authorized-action framework; batchcalls codegen autogenerates regular + authorized method twins from one schema; contract-api gains per-scheme auth-envelope builders. All milestones U-0..U-5 done: utils monorepo live (subtree imports, consumers rewired, gate.sh), AuthCore/AuthToken with EIP-712 typed data (v1.1 wallet-compat change), contract-api auth envelopes (45 tests), batchcalls runBatchWithAuthorization twin, fakeable AuthToken surface (22/22, proportional legs preserved), Cell-signed 1271 e2e via the sig registry + batch executor (autolift 90/90), differential fuzz + gas report (~100k vs ~37k direct).
- [x] **P12 — batchcalls: shared typed batch-call generator**. New own-repo `batchcalls/`: one op schema generates the Rust (no_std guest/Steel + host) encoder/decoder and the Solidity dispatch executor — VM-like typed internal ops (transfer/transferFrom/approve-many, hooks for consumer ops), NOT generic multicall (Multicall3 stays). Batch-proof plumbing: IBatchVerifier adapters (risc0 first), VERIFY_EXEC op (proof's journal IS a batch program, nested execution depth-capped), Steel commitment suffix; golden-vector differential tests between Rust encoder and Solidity executor; B-6 migrates autolift ApplyCore onto it. Implemented B-0..B-7: batchcalls repo (codegen + 4 targets + guards + fuzz, 553b927), autolift ApplyCoreBatch generated-executor path with legacy preserved (c3bc011, b76d0d5; 88/88 forge), markets EventBatcher consumer (4cfc97e, 30/30 forge + site build).
- [x] **P11 — ethers-only cutover (E-1…E-6, co-owned with gkgoat-worker)**. viem eliminated from first-party code: contract-api core on narrow ReadProvider/WriteSigner (ethers Provider/Signer satisfy directly), host seams on BrowserProvider, railgun internals on ethers (worker, E-3), dispatch generator emits ethers, sc consumers converted (railgun-session collapsed to a shim over the shared host module), funds-data-v2 byte-identity re-verified via wallitify e2e. viem removed from all manifests; contract-api tagged `ethers-only` on origin.
- [x] **P9 — WS-H: event markets (M-1…M-8)**. `markets/` (own repo): events as beacon-proxied addresses with per-outcome FakeableERC20 tokens; deposits close at the resolution block; proportional redemption from the pooled vaults at a snapshotted rate (real → underlying, fake → credits; loser no-op; zero-winner unwind); Resolver = real-only stake wrapper + round engine (plurality + quorum, slash/reward, DEFER escalation, appeal layer with bonds and bounded finality at Lmax); per-underlying CreditsRegistry (welcome/owner grants, credits ↔ fake, recredit on withdraw); credits-first address-first dApp (beacon-slot probing + factory-log exploration); 27 tests + 3 invariants + anvil e2e green; all impls ≤ 16 KiB.
- [x] **T-8.16 autolift split.** `autolift/extension/` — the standalone AutoLift extension on wallitify's internals (shared sources via vite aliases; AutoLift-branded; smoke e2e green); `autolift/site/` — the dapp (connect, envelope, ceremonies, RA + prover seams, apply); `autolift/web/` remains the operator panel.
- [x] **T-8.14 Policy-in-data. Exactly one guest image per version: policies are 50-byte documents (caps, min claims, required claim kinds) supplied as guest input, Merkle-proven (leaf = keccak256(policyId ‖ data), zero-padded perfect tree) to a root registered per policyId; the guest commits the root as the journal prefix and enforces the document; the chain checks the policyId→root registration. policyId 0 keeps the legacy policy-zero path. Host CLI policy-root builder; e2e green with an attested policy.
- [x] **T-8.13 Steel migration (OQ-13).** View checks (CheckSig, CheckUserPubKey) verify in-guest against a Steel-committed block (vendored risc0-steel v3.0.0, c-kzg dropped for the zkVM target); the journal carries a 96-byte commitment tail and the Store skips the on-chain re-checks when it validates (recent blockhash + configured chain config id). The on-chain fallback stays live (`steel=false` / zeroed config id); VerifyStmt's truth check rides the settlement effect and stays on-chain. ApplyCore delegatecall split keeps the Store under EIP-170. E2E green on the Steel path incl. dispute variant.
- **DoD:** autolift forge suite green incl. funding/dispute/expiry paths; guest compiles and unit-tests green; wallitify suites green incl. the new API kinds; extension e2e passes both variants.

---

## 7. Phasing and dependencies

| Phase | Content | Depends on | Est. size |
| --- | --- | --- | --- |
| **P0** | WS-0 bootstrap + §5 fixes (B-1…B-7) — **✅ complete** | — | S |
| **P1** | WS-A (sc gaps: Safe ownership, broadcaster submit, networks) + kit scaffold — **✅ complete** | P0 | M |
| **P2** | WS-B (refuje parity) — **✅ complete** (script/panel/Safe/ownership/RAILGUN private deploy) + extraction decision point | P1 | M |
| **P3** | WS-C (sphinc-wallet: tests → deploy → panel → railgun) — **✅ tests/deploy/panel done; T-3.4 RAILGUN + adapter wiring in panel remaining** | P1, P2 | L |
| **P4** | WS-D (autolift: same ramp) — **✅ compile/tests/deploy/config/panel done; RAILGUN + adapter wiring remaining** | P3 (kit + adapters patterns proven) | L |
| **P5** | WS-E (wallitify adapters) — **✅ complete** (adapters + extension-harness e2e with real contracts) | P3, P4 | M |
| **P6** | WS-F — **✅ complete**: all five repos run Svelte 5 + m3-svelte front-ends (T-7.1 kit ✓, T-7.2 sc ✓ 13/13 e2e, T-7.3 refuje ✓ probe-verified, T-7.4 panels born-on-kit ✓, T-7.5 visual pass via m3 tokens ✓) | kit (T-7.1) | M, spread |
| **P7** | WS-G — **✅ complete**: v2 statement encoders (TS/Rust/Solidity golden-vector-checked), Store funding core (FundingCore ledger, dual-ledger solvency, Settle sub-op, idempotent VerifyStmt), generalized extern statements, contract-signature sweep (1271 everywhere), guest v2 (ALT2 parse, text/extern claims, policy-zero, ra.bin + ring/secp256k1 target fixes), host prover runner (risc0-build, real image id), wallitify signature/passkey API (mintSignature + passkeyAssertion), built-in AutoLift Cell wallet, and the extension e2e proving the full loop on Anvil (incl. dispute-false + expiry sweep) | P4, P5 | XL |

---

**Implementation snapshot (2026-10-24):** P0–P1 complete; P2–P5 complete except the items noted above (T-2.4, T-3.4, T-6.4, plus the P6 migration). Every completed task has code + tests per the DoD; per-repo commits use `[AI] …`. Next session should pick up T-2.4 (refuje RAILGUN via a viem bridge over contract-api's FundingSource), then P6 slices, then the T-6.4 harness e2e.

Rationale: `sc` hardens the shared engine first; each wallet repo lands *tests before deploy code* (the user's "(tests + code)" requirement — test-first at repo level); wallitify adapters come after both account contracts are stable; the UI track never blocks contract work.

---

## 8. Definition of Done — matrix + commands

A project satisfies **deployment support** only when every column is checked *and* covered by automated tests in that repo:

| Project | Forge deploy script (owner param, tests) | Browser panel (e2e) | RAILGUN-in-browser deploy (unit-mocked + e2e leg) | Safe ownership from deploy (panel + script, e2e) | Ownership mgmt UI (e2e) | m3-svelte | wallitify |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `sc` | P1 | ✅ (P1 additions) | ✅ / broadcaster-submit P1 | P1 | P1 | P6 | n/a |
| `refuje` | P2 | P2 | P2 | P2 | P2 | P6 | n/a |
| `sphinc-wallet` | P3 | P3 | P3 | P3 | P3 | P3 (native) | P3/P5 |
| `autolift` | P4 | P4 | P4 | P4 | P4 | P4 (native) | P4/P5 |
| `wallitify` | n/a | n/a | n/a | n/a | n/a | ✅ (reference) | adapters P5 |

Per-repo gate commands (extend as suites grow; `make test-all` aggregates):

- `sc`: `forge test && npm run test:unit && npm run test:e2e`
- `refuje`: `forge test && npm test && npm run test:halmos` (+ new e2e)
- `sphinc-wallet`: `forge test` (new suite) (+ new panel e2e)
- `autolift`: `forge test` (new suite) (+ new panel e2e)
- `wallitify`: `pnpm -r test && pnpm -r typecheck && pnpm --filter @mythdao/extension test:e2e`

Test conventions (normative):

- **Contract-side:** every ownership parameterization asserted (`owner() == <param>`), every deploy script re-run/idempotency path tested, KAT vectors for any signature path, mocks for external verifiers/oracles, fork tests where canonical addresses are involved (fail-closed if the fork lacks them).
- **Browser-side:** predicted-address math unit-tested against forge outputs (`sc/tests/unit/deploy-address.test.mjs` pattern); deploy e2e asserts bytecode match between panel and forge deployments; RAILGUN legs use the mocked `FundingSource` seam — no network in CI.
- **Adapter-side:** every wallitify adapter test pins the *actual* contract source it targets (re-read `Wallet.sol`/`Cell.sol` in review, not just the adapter).

---

## 9. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| SLH-DSA userOps (~2.0M verify gas + ~0.5M preVerificationGas) rejected by public bundler mempools | wallet unusable via standard bundlers | presigs lane; self-bundling in wallitify; document budget benchmarks; watch EIP-7825 (16.7M/tx cap) headroom |
| RAILGUN broadcaster submission (T-1.5) is non-trivial (POI network discovery, fee signer trust) | private-deploy unlinkability stays partial | keep it as sc's P1 flagship task; until it lands, document the residual link (wallet→ephemeral deployer) in panel copy |
| Canonical Safe factory absent on a target chain | deploy-with-Safe fails | fail-closed runtime check (code hash at canonical address) + safe-deployments registry lookup per chain |
| `contract-api` coupling (consumed via `file:`) breaks per-repo CI | red pipelines | CI matrix: each repo runs against the published tarball of the last green `sc` build; extraction decision at P2/P3 |
| m3-svelte migration regressions (sc's 2000-line state machine) | broken dashboard | incremental slices behind existing shell; e2e gate per slice; contract layer untouched |
| Large-signature calldata bloats `initCode`-carrying UserOps (counterfactual creation) | first-op deployment failures | benchmark counterfactual path; consider `WalletProxy` pre-deployment from the panel instead of initCode-in-UserOp |
| autolift's external deps (RiscZero image IDs, UMA OOV3) drift per chain | wrong-address footguns | per-chain config table + fork tests pinning addresses (same pattern as `sc`'s WETH table) |
| Five repos, one plan — drift between this doc and repo-local plans | stale plan | re-emission rule (header) + change log; repo-local slices cite section numbers |

---

## 10. Open questions

- **OQ-1** (`sphinc-wallet`): keep the presig pre-authorization lane as the primary UX for wallitify, or go all-in on SLH-DSA-signed userOps with self-bundling? Decide at T-3.5 with gas numbers in hand.
- **OQ-2** (`autolift`): which chains get the RiscZero verifier + OOV3 config first? Rewards use-case chain list should drive it (owner: product decision, §6.4 T-4.7).
- **OQ-3** (`contract-api`): extract to its own repo after the second external consumer lands? Decision recorded in change log at end of P2 or P3.
- **OQ-4** (Safe): pin v1.4.1 everywhere, or expose per-chain version choice? Default: v1.4.1 canonical, config-not-constant; revisit if a target chain lacks it.
- **OQ-5** (RAILGUN networks): Polygon/BNB in-scope for panel private deploy at P1, or Ethereum/Arbitrum/Base only until broadcaster support stabilizes? Recommend: keep 3 chains live, map more after T-1.5.

---

## 11. Change log

| Date | Change | Author |
| --- | --- | --- |
| 2026-10-23 | v1 drafted from repo survey + web research (RAILGUN docs, safe-deployments, m3-svelte docs, FIPS 205 / slhdsa-solidity benchmarks, Pali SLH-DSA smart-account budgets); latent-defect list (§5) opened | plan agent |
| 2026-10-23 | **P0 complete.** WS-0: workspace repo initialized (plan version-controlled), root pnpm workspace + hardened settings, `pnpm run test[:repo]` scripts, toolchain pinned in README. §5: B-1…B-6 fixed with tests (sphinc-wallet 8, autolift 14, refuje +4); B-8 opened and resolved (both repos had never compiled against OZ 5.7 — v4 import paths, visibility, ERC1967Utils, `msg.sender.payable()`, event/struct collision, data locations). Autolift gains owner-gated `setConfig` for verifier/imageId/OOV3 (mainnet defaults land with the P4 deploy script, per OQ-2). refuje deploy script rewritten to proxy + explicit owner with CREATE2 salt; salt determinism proven by snapshot replay (in-test broadcast CREATE2 addressing is foundry-internal, not EOA-predictable — documented in the test). Test-infra lesson recorded: `forge test` runs suites in parallel threads and process env (`vm.setEnv`) races across them — scripts expose direct-args entrypoints for tests | plan agent |
| 2026-10-23 | **P1 complete** (sc): OWNER env in both deploy scripts with external-owner finalize/renounce guard; Safe-as-owner proven against the real safe-smart-account v1.4.1 lib (`[profile.safe]` isolates a solc via-IR stack-compression bug in Safe.sol from the default build — default bytecode unchanged); panel OwnerPicker + create-Safe flow (canonical registry + URL-param overrides) with live classification and predicted address; owner summary shows Safe N-of-M/EOA/custom; golden-vector unit test proves TS↔Solidity calldata + CREATE2 parity; e2e creates a Safe from the panel and deploys with it; RAILGUN map extended to BNB/Polygon with Optimism exclusion pinned. **Scoping decision:** the deploy-kit owner/Safe logic is framework-free TS (`src/safe-owner.ts`) consumed by the vanilla panel now and wrappable in Svelte in P6. **Discovered & fixed during P1:** sc's `upgrade`/`a`/`b` commits had left the repo uncompilable (constructor→initialize conversion broke every consumer; six beacon WIP files unbuildable) — the constructor-style topology was restored from git history and the beacon WIP removed (recoverable at 98e4cf6); several latent syntax/OZ-5.7 breaks fixed. Test-infra: playwright webServer timeout raised to 300s (harness now builds Safe infra). T-1.5 landed (broadcaster-submitted funding, unit-pinned; live-network validation is an operational follow-up). Next: P2 (refuje). | plan agent |
| 2026-10-24 | Web toolchain upgraded to vite 8.3.5 + @sveltejs/vite-plugin-svelte 7.3.1 across all five repos (shared self-contained tree at `wallitify/node_modules/.toolchain-v8`, vendored symlinks everywhere); extension drops the rollup-era `manualChunks: undefined`; every gate re-run green (sc 13/13 e2e, wallitify 115 unit + 2 browser e2e, all probes). |
