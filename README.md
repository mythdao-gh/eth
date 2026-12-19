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

## Checkout layout

Several repos resolve their siblings by relative path, so clone them **as
siblings** using the directory names above. Notably
`wallitify/extension` imports `@mythdao/flow-encoding` and `@mythdao/ext-build` from
`../../utils/`, which requires `eth-utils` to be cloned as `utils/`:

```sh
mkdir eth && cd eth
git clone https://github.com/mythdao-gh/eth-utils.git utils
git clone https://github.com/mythdao-gh/wallitify.git
git clone https://github.com/mythdao-gh/sc.git
# ... other repos as needed
```

Repository history excludes build artifacts and `node_modules`; build
`utils/encoding` and `utils/contract-api` before typechecking `wallitify`.

## Toolchain (pinned)

| Tool | Version |
| --- | --- |
| Foundry (`forge`/`cast`/`anvil`) | 1.8.3 |
| Node | 26.10.0 |
| pnpm | 11.28.8 (root manager; `sc`/`refuje` also work with npm locally) |
| Solidity compiler | 0.8.37 (pinned per `foundry.toml` in the contract repos) |

Commit convention across all repos: `[AI] …`.
