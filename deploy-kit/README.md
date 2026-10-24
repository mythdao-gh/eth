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
