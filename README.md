# eth workspace

Cross-repo plan and tooling for the eth stack. Each project is an independent
repository under [github.com/mythdao-gh](https://github.com/mythdao-gh); this
repo tracks only the shared plan, docs, and cross-repo scripts.

| Repo | What it is |
| --- | --- |
| [`sc`](https://github.com/mythdao-gh/sc) | Token + modular token stack + dashboard (deploy panel, RAILGUN private deploy) |
| [`refuje`](https://github.com/mythdao-gh/refuje) | Withdrawal vault + Rust/TS signing client + recipe system |
| [`sphinc-wallet`](https://github.com/mythdao-gh/sphinc-wallet) | Simple smart wallet on SLH-DSA (ERC-4337 `Account` + ERC-7821) |
| [`autolift`](https://github.com/mythdao-gh/autolift) | Rewards wallet: `Store`/`Cell` stack (RISC Zero, UMA OOv3) |
| [`wallitify`](https://github.com/mythdao-gh/wallitify) | Browser extension merging web wallets into one EIP-1193 provider |
| [`markets`](https://github.com/mythdao-gh/markets) | Prediction markets contracts and site |
| [`fakeable`](https://github.com/mythdao-gh/fakeable) | `FakeableERC20` base token and factory |
| [`floret`](https://github.com/mythdao-gh/floret) | Modular object-capability wallet (SES modules, txtx, MV3 + linked hosts) |
| [`governance`](https://github.com/mythdao-gh/governance) | MultiBeacon, GovernedProxy, governance structures, `AuthVote`, `Committee`, `GovernanceExecutor`, `readGovernedProxy` |
| [`contract-api`](https://github.com/mythdao-gh/contract-api) | `@mythdao/contract-api` — interaction contexts, counterfactual CREATE2, RAILGUN host plumbing, auth envelopes |
| [`encoding`](https://github.com/mythdao-gh/encoding) | `@mythdao/flow-encoding` — GKE1 typed-data flow encoding |
| [`flow`](https://github.com/mythdao-gh/flow) | `FlowDeflator` / `SteelFlowExecutor` (GKE1-I flows) |
| [`guard`](https://github.com/mythdao-gh/guard) | `CompartmentGuard` (hydra compartment guard) |
| [`attest`](https://github.com/mythdao-gh/attest) | `AttestationHub` + attestation verifiers + `batchDigest` |
| [`auth`](https://github.com/mythdao-gh/auth) | `AuthCore` / `AuthToken` (EIP-712 + EIP-3009-shaped authorizations) |
| [`wots`](https://github.com/mythdao-gh/wots) | WOTS+C one-time signatures (verifier, linkable, account, factories) |
| [`account`](https://github.com/mythdao-gh/account) | Account shell: pluggable Frames/4337 backends, ERC-7579 modules |
| [`batchcalls`](https://github.com/mythdao-gh/batchcalls) | Schema-driven typed batch-call generator (Rust/JS/Solidity) |
| [`launch`](https://github.com/mythdao-gh/launch) | `@mythdao/launch` — signer-driven deployment pipeline |
| [`private-rail`](https://github.com/mythdao-gh/private-rail) | RAILGUN sidecar for non-TS consumers |
| [`railgun-vendor`](https://github.com/mythdao-gh/railgun-vendor) | Vendored RAILGUN dependency chain (trustPolicy-clean) |
| [`extbuild`](https://github.com/mythdao-gh/extbuild) | `@mythdao/ext-build` — MV3 extension build/zip helper |
| [`messaging`](https://github.com/mythdao-gh/messaging) | Group messaging: interface, on-chain + native transports, proofs |
| [`swap`](https://github.com/mythdao-gh/swap) | Wrapper-aware swaps: swap the inner token, not the wrapper (unwrap → swap → wrap, any venue, nested) |

- **[MASTER-PLAN.md](./MASTER-PLAN.md)** — the living cross-repo plan.
  Start there.
- **[PLAN-wallet-delegation.md](./PLAN-wallet-delegation.md)** — ERC-7710/7715
  delegation plan, with [implementation notes](./docs/wallet-delegation/IMPLEMENTATION.md).
- **[PLAN-wrapper-swaps.md](./PLAN-wrapper-swaps.md)** — wrapper-aware swaps: swap
  the inner token, not the wrapper (unwrap → swap → wrap, any venue, nested).
- **[PLAN-clear-signing.md](./PLAN-clear-signing.md)** — clear signing: nested
  preimages, a descriptive DSL asserted by hash, ERC-7730/EIP-712 compatibility,
  Rust/Solidity interpreters with Lean proofs, floret/pico-evm/in-page UIs.

## Dependency model

Each repo is independently clonable. Shared `@mythdao/*` packages are **not**
consumed by sibling path or by a subdirectory pin: they are pinned to an
**exact commit of their own repo** and fetched remotely.

```jsonc
"@mythdao/contract-api": "github:mythdao-gh/contract-api#<40-char-sha>"
```

Foundry consumers use a commit-pinned git submodule plus a remapping to
`lib/<pkg>/src/`:

```toml
# lib/governance is a submodule pinned to a governance commit
remappings = ["governance/=lib/governance/src/"]
```

`eth/utils` is retired (its packages were split with `git filter-repo` into the
per-package repos above); see [utils/README.md](./utils/README.md).

**Every consumer uses pnpm** and sets two things in its own `pnpm-workspace.yaml`:

```yaml
blockExoticSubdeps: false   # allow the git-hosted subdependency
allowBuilds:                # native deps that need postinstall
  blake-hash: true
  # ...
```

`contract-api` and `messaging` ship `dist`, so a pinned consumer needs no build
step. To bump a package, update the full 40-char SHA in the consumer's
`package.json` (or the submodule commit) and reinstall.

### Repos that are fully standalone

`sc`, `refuje`, `markets` (`site/`), `floret`, `sphinc-wallet` (`web/`), and
`wallitify` install and build from a fresh clone with no sibling repos. Repos
that need `forge build` first (for their artifacts) say so in their own README.

### Known exception: `autolift/extension`

`autolift/extension` shares **wallitify's extension source files** rather than a
published package — `scripts/build.mjs` runs `pnpm --filter @mythdao/wallet-stub
build` inside `../../wallitify`, and several UI entries import
`wallitify/extension/src/...` directly. It therefore still needs `wallitify`
cloned as a sibling. Making it standalone would require publishing wallitify's
extension internals; that is not done yet.

## Toolchain (pinned)

| Tool | Version |
| --- | --- |
| Foundry (`forge`/`cast`/`anvil`) | 1.8.3 |
| Node | 26.10.0 |
| pnpm | 11.28.8 (root manager; `sc`/`refuje` also work with npm locally) |
| Solidity compiler | 0.8.37 (pinned per `foundry.toml` in the contract repos) |

Commit convention across all repos: `[AI] …`.
