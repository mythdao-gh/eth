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
| [`eth-utils`](https://github.com/mythdao-gh/eth-utils) | Shared utilities: `contract-api`, flow encoding, batchcalls, launch, guard, private-rail |

- **[MASTER-PLAN.md](./MASTER-PLAN.md)** — the living cross-repo plan.
  Start there.
- **[PLAN-wallet-delegation.md](./PLAN-wallet-delegation.md)** — ERC-7710/7715
  delegation plan, with [implementation notes](./docs/wallet-delegation/IMPLEMENTATION.md).

## Dependency model

Each repo is independently clonable. Shared `@mythdao/*` packages are **not**
consumed by sibling path: they are pinned to a git commit of `eth-utils` and
fetched remotely.

```jsonc
"@mythdao/contract-api": "github:mythdao-gh/eth-utils#<sha>&path:/contract-api"
```

npm cannot fetch a subdirectory of a git repo, so **every consumer uses pnpm**
and sets two things in its own `pnpm-workspace.yaml`:

```yaml
blockExoticSubdeps: false   # allow the git-hosted subdependency
allowBuilds:                # native deps that need postinstall
  blake-hash: true
  # ...
```

`eth-utils` ships `contract-api/dist`, so a pinned consumer needs no build step.
To bump a package, update the SHA in the consumer's `package.json` and reinstall.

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
