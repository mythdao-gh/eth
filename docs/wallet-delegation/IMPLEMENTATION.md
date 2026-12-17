# Wallet delegation implementation

2026-12-17 · Baseline: approved wallet delegation plan · Local verification only

A deployed Sphinc account or a Safe 1.4.1 with the native-transfer module can give a session a capped allowance. The session can redeem with the owner wallet offline. No production chain was enabled and nothing was published.

| Surface | Verified behavior | Release status |
| --- | --- | --- |
| Sphinc Wallet | Real SLH-DSA grant/revoke; offline redemption; owner recovery controls in the web panel | Local |
| Safe 1.4.1 | Threshold-authorized module grant and revoke; also works as a session account | Anvil, 1-of-1 fixture |
| Wallitify | Routes grants to an opted-in Sphinc web wallet; closes, redeems, reopens and revokes | Chromium fixture |
| Floret | Standalone and linked hosts accept a trusted grant adapter; txtx plans EOA, UserOp and Safe redemption | Library and Anvil; default host is EOA-only |
| AutoLift | Shared adapter leaves Cell issuance disabled; standalone extension builds | No isolated spendable balance |
| Other wallets | No issuance without a verified adapter | Disabled by default |

## Wire profile

The reference revisions are [ERC-7710], [ERC-7715], and [ERC-7579] at `ethereum/ERCs` commit `6c3989e32c3ece7ba84730363a2611f4c25c0f16`.

- This is the local `gkgo-native-transfer-v1` profile, not the draft's example `native-token-allowance`. Permission data is `{recipient, allowance}`. Allowance is in wei. The `expiry` rule uses chain time in Unix seconds and grants have at most 30 days of life.
- Request params are a flat array containing one object. Discovery and listing take `[]`; the grant result is a one-element array. Revocation takes `[{permissionContext}]` and returns `null` after confirmation. These choices follow the draft's normative prose where its examples disagree.
- The wallet can reduce the allowance or expiry only if `isAdjustmentAllowed` is true. It confirms the effective grant. Immutable fields cannot be adjusted.
- The wallet only grants for already deployed grantors. Deploy a contract session before redemption. The helpers do not run factory dependencies and cannot infer whether a code-less address is an EOA or a counterfactual account.
- A context is opaque to clients. For these managers it is the 32-byte grant ID. The manager and chain must both match the grant. The standard redemption selector is `0xcef6d209` (plural `redeemDelegations`). Single CALL uses packed address and uint256 followed by calldata; batch CALL uses ABI-encoded execution tuples. This profile accepts only empty calldata, a fixed recipient, positive amounts, default atomic modes, and at most 32 calls per redemption.
- A dApp controls the session. Session authority is on-chain and bound to its address, not browser origin. The wallet uses browser origin to scope consent and grant records. Disconnecting an origin does not revoke its authority.

## Reproduce

```sh
(cd utils/contract-api && npm run build && npm test)
(cd utils/contract-api/rust && CARGO_TARGET_DIR="$(mktemp -d)" cargo test --locked)
(cd sphinc-wallet && forge test)
(cd sphinc-wallet/web && npm run check && npm run build)
(cd sphinc-wallet/delegation-e2e && npm ci --ignore-scripts && npm test)
(cd wallitify && pnpm -r typecheck && pnpm -r test)
(cd wallitify/extension && pnpm build && ../node_modules/.bin/playwright test pq-wallet.test.ts)
(cd ../floret && npm test && npm run build:extension)
```

The Anvil fixture uses a real EntryPoint v0.9 runtime at the canonical address with deployed accounts only. The browser test exercises the real Sphinc adapter and signature verification, but uses its existing mock bundler. The fixture measured about 2.2–2.4M gas for a Sphinc grant or revoke, with a 7,856-byte signature. Direct redemption was about 68k gas. No presignature shortcut or public bundler acceptance was tested. Firefox verification is build and manifest validation, not browser automation.

## Revoke or disable

- For one grant, use the granting wallet's revoke RPC or an owner-authorized call to `revokeNativeTransfer`. Sphinc's web panel can submit this call from a connected Sphinc account without the original dApp. Wait for confirmation, then check that the old context fails simulation.
- For all grants, send `revokeAllNativeTransfers` from the granting account. This permanently invalidates the current epoch. Stopping future grants in the frontend does not invalidate that epoch.
- For a Safe, revoke the epoch before disabling the module, or permanently retire the module address. Do not re-enable an old module without invalidating its outstanding grants. Module enablement and grant registration are separate owner-authorized calls.
- For Sphinc, the wallet is its own manager. The beacon owner remains a trusted upgrade authority. Removing the manager in an upgrade is not proof of revocation: restoring a compatible implementation can restore access to old state. Revoke outstanding grants before migration and verify the result.

## Open before production

Production hosts still need reviewed account deployment pins, wallet-owned approval and grant recovery UI, and wallet-specific signer and transport configuration. Floret's current default hosts do not issue grants; the origin-bound hook is only an integration point. The Sphinc panel supports revocation with a connected smart wallet, not grant issuance or custody. AutoLift needs on-chain separation of a Cell's unrestricted balance from Store advances. Existing-account migration review, production bundler budgets, and independent contract review remain open.

[ERC-7710]: https://github.com/ethereum/ERCs/blob/6c3989e32c3ece7ba84730363a2611f4c25c0f16/ERCS/erc-7710.md
[ERC-7715]: https://github.com/ethereum/ERCs/blob/6c3989e32c3ece7ba84730363a2611f4c25c0f16/ERCS/erc-7715.md
[ERC-7579]: https://github.com/ethereum/ERCs/blob/6c3989e32c3ece7ba84730363a2611f4c25c0f16/ERCS/erc-7579.md
