# @gkgo/deploy-kit

Shared deployment-panel logic + Svelte components for the firestorm/eth panels
(master plan §4.3): Safe-as-owner support (live owner classification,
create-a-Safe through SafeProxyFactory v1.4.1 canonical addresses) and the
`OwnerPicker` component consumed by every panel.

- `src/safe.ts` — framework-free logic (ethers). CREATE2 math matches
  SafeProxyFactory 1.4.1 exactly; cross-checked byte-for-byte against sc's
  Solidity golden vector (`sc/tests/unit/safe-owner.test.mjs`).
- `src/OwnerPicker.svelte` — Svelte 5 + m3-svelte owner field with live
  classification and an optional create-Safe flow.

## Runtime coin interactions (RAILGUN)

- `src/private-coin.ts` — the runtime counterpart to private-deploy: any dApp's
  coin movements (deposits, redeems, wraps, …) route through
  `runCoinsPrivately(host, calls)`. Each call declares its ERC-20 `spends` and
  `receives`; the context unshields exactly the spends into Relay Adapt,
  executes the calls atomically (Relay Adapt is msg.sender), and re-shields
  every declared output to the user's 0zk balance — undeclared flows are
  refused as a funds-safety measure. `quoteCoinsPrivately` prices gas +
  RAILGUN fees up front; `shieldErc20` is the public on-ramp. Broadcasters
  submit when a fee token is configured (the wallet↔interaction link never
  appears on-chain), otherwise self-signed fallback. e2e hook:
  `window.__contractApiFunding`.
- Consumers: markets/site (private deposit/redeem mode), refuje (deploys),
  the panels (deploys). Autolift's site moves no user coins at runtime.

## node_modules provenance

`node_modules/` here (and in the panels' `web/node_modules/`) is **vendored by
copy** from the workspace's other toolchains (wallitify's pnpm store for the
Svelte stack; sc/refuje's npm tree for ethers) because the npm registry is
rate-limited from this machine. Top-level symlinks are absolute. If you run a
real `npm install` in one of these packages, it will replace the vendored tree
with registry truth — that is fine; the versions are pinned by the consumer
package.json files.

## Usage (from a panel)

```svelte
import OwnerPicker from "@gkgo/deploy-kit/src/OwnerPicker.svelte";
import { classifyOwnerAddress } from "@gkgo/deploy-kit/src/safe.ts";
```

`web/node_modules/@gkgo/deploy-kit` links back here (absolute symlink).
