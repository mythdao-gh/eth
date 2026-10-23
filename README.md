# firestorm/eth

Workspace of five colocated but independent git repositories:

| Repo | What it is |
| --- | --- |
| `sc/` | Token + modular token stack + dashboard (deploy panel, RAILGUN private deploy) |
| `refuje/` | Withdrawal vault + Rust/TS signing client + recipe system |
| `sphinc-wallet/` | Simple smart wallet on SLH-DSA (ERC-4337 `Account` + ERC-7821) |
| `autolift/` | Rewards wallet: `Store`/`Cell` stack (Risc Zero, UMA OOv3) |
| `wallitify/` | Browser extension merging web wallets into one EIP-1193 provider |

The repos are gitignored here on purpose — each keeps its own history. This
workspace tracks only the shared plan and cross-repo tooling:

- **[MASTER-PLAN.md](./MASTER-PLAN.md)** — the living cross-repo plan
  (deployment support, Safe ownership, wallitify smart-wallet support,
  m3-svelte dashboards). Start there.
- Root scripts run each repo's suite: `pnpm run test` (aggregates),
  `pnpm run test:sc`, `test:refuje`, `test:sphinc-wallet`, `test:autolift`,
  `test:wallitify`.

## Toolchain (pinned)

| Tool | Version |
| --- | --- |
| Foundry (`forge`/`cast`/`anvil`) | 1.8.3 |
| Node | 26.10.0 |
| pnpm | 11.28.8 (root manager; `sc`/`refuje` also work with npm locally) |
| Solidity compiler | 0.8.37 (pinned per `foundry.toml` in the contract repos) |

Commit convention across all repos: `[AI] …`.
