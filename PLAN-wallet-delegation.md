# Wallet delegation — ERC-7710 and ERC-7715

Status: Local implementation in progress · 2026-12-17 · no production enablement

See the [implementation report](docs/wallet-delegation/IMPLEMENTATION.md) for tested routes, remaining wallet work, and the revocation runbook.

Give a dApp permission once, then let its session account execute bounded actions while the user, browser, and wallet are offline. ERC-7715 handles the grant; ERC-7710 enforces it on-chain. A transaction rewrite can prepare a redemption, but cannot create permission or expand it.

The native-transfer profile works locally for Sphinc and Safe. Wallet adapters must remain off by default until their deployment, approval, and recovery paths pass review.

## 1. Requirements

- **R-1 Grant through standard RPC** — [ERC-7715 draft][7715] defines discovery, grant, listing, and revocation. Show and approve the exact grant once.
- **R-2 Redeem without the user** — user request and [ERC-7710 draft][7710]. The dApp's session account submits bounded actions without the user's wallet, signature, or confirmation for each action.
- **R-3 Enforce attenuation and revocation** — user request. A grant can be narrower than requested, never broader in this rollout. Enforce limits and revocation on-chain.
- **R-4 Preserve authority through rewrites** — user request and `floret/spec/SPEC-txtx.md` in the sibling repo. Support delegation through rewrites without changing who acts or what was approved.
- **R-5 Cover every wallet surface** — user request. Share the wire behavior; advertise support only for an account and chain where an adapter can enforce it.
- **R-6 Prove interoperability before rollout** — both drafts and the Node/Rust parity policy in `utils/PLAN-rust-apis-and-private.md`. Ship shared vectors, real execution tests, and an explicit support matrix.

## 2. Approach

### R-1 Grant through standard RPC

- **Approach:** Add an origin-bound grant service behind the existing EIP-1193 transports. Route discovery, request, listing, and revoke to the selected wallet/account, not the aggregator's key.
- **Touches:** Provider routing, approval UI, wallet grant store, and account adapters.
- **Test seam:** Existing browser provider request path and approval harness.
- **Acceptance:** [ ] Show the verified dApp origin, chain, account, session address, permitted actions, limits, expiry, and gas payer before consent. [ ] Return the effective grant, manager, opaque context, and deployment dependencies. [ ] List and revoke only within the requesting dApp's authorized scope; give wallet owners a view across origins. [ ] Reject unsupported requests and leave no usable partial grant after a failed multi-item request.
- **Hard part:** Both standards are drafts. Pin the upstream revisions, exact RPC schemas, and error fixtures before claiming support. Resolve the revoke-return and sample parameter-shape inconsistencies against normative text and an independent client.

Plan for `wallet_getSupportedExecutionPermissions`, `wallet_requestExecutionPermissions`,
`wallet_getGrantedExecutionPermissions`, and `wallet_revokeExecutionPermission`.

### R-2 Redeem without the user

- **Approach:** Let a designated session account redeem at a verified manager. The manager validates the context and calls a restricted execution entry point on the granting account. Require explicit account opt-in to that manager; keep owner authentication on the grant path only.
- **Touches:** Delegation manager, smart-account adapters, and dApp submission helpers.
- **Test seam:** Foundry/Anvil with real account contracts, then a browser grant followed by a separate dApp process.
- **Acceptance:** [ ] After one grant, close the browser and stop the wallet host; redeem twice within budget from the dApp session. [ ] The target sees the granting account as caller. [ ] Simulate from the actual session account before submission. [ ] Wrong callers, unsupported modes, mismatched tuple lengths, and partially failing redemption batches revert without effects.
- **Hard part:** The context is manager-specific, not a universal signature format. The on-chain caller is the session account, not the transaction's gas payer, bundler, or arbitrary wrapper.

Use the ERC-7710 manager's `redeemDelegations(bytes[],bytes32[],bytes[])` entry point. Each tuple pairs an opaque context with an ERC-7579 execution mode and calldata.

### R-3 Enforce attenuation and revocation

- **Approach:** Compile typed permissions into constraints the manager checks on each redemption. Treat the effective grant as a subset of the request, including when the draft permits broadening.
- **Touches:** Grant review, constraint compiler, enforcers, and revocation controls.
- **Test seam:** Policy vectors and on-chain balance, counter, and revocation checks.
- **Acceptance:** [ ] An adjustable request can be narrowed; a non-adjustable request is accepted exactly or rejected. [ ] Each permitted action binds chain, account, manager, session address, target, selector or action, relevant arguments, and expiry. [ ] Asset grants bind recipient, asset, and cumulative spend. [ ] After confirmed revocation, old contexts fail even if copied or held offline.
- **Hard part:** A selector alone is not an action constraint. Track spend across redemptions against the same grant ID; do not reset it when a context is reused. Test reentrancy, batch limits, replay across domains, proxy/manager upgrades, and expiry boundaries. No generic approvals, account administration, self-calls, or delegatecalls in v1. Defer delegation chains; do not substitute them for wallet-side attenuation.

### R-4 Preserve authority through rewrites

- **Approach:** Add an explicit delegated execution route alongside normal signing. Freeze and check the inner action, encode redemption, then apply a submission wrapper only if the manager still sees the authorized session account.
- **Touches:** Floret txtx, Wallitify smart-wallet adapters, and shared transaction builders.
- **Test seam:** Shared golden calldata vectors, then call traces and state changes on Anvil.
- **Acceptance:** [ ] Redeem as a session EOA and through a supported session smart account using a UserOp or Safe call. [ ] Distinguish the granting account from the session account in both UI and execution. [ ] Reject a wrapper that changes caller, chain, value, or the effective action. [ ] A failed delegated route cannot silently fall back to owner signing.
- **Hard part:** Floret's current UserOp/Safe rewrites are shape builders, and its ERC-8009 encoder is a placeholder. No wrapper gets a support claim until it preserves authority in a real trace. A Safe acting as grantor is distinct from a Safe acting as session account.

### R-5 Cover every wallet surface

- **Approach:** Use one client and adapter contract, with separate capability checks for issuing grants and submitting redemptions. Probe account version, deployed code or deploy path, chain, and manager configuration before offering a grant.
- **Touches:** The wallet surfaces in the inventory below, plus shared account and call builders.
- **Test seam:** Run the same grant/redeem/revoke scenario through each supported surface. Test explicit rejection on the others.
- **Acceptance:** [ ] Standalone and linked Floret keep their existing host boundary. [ ] Wallitify routes to the actual account adapter. [ ] Sphinc, AutoLift, and supported Safe deployments enforce grants on-chain. [ ] EOA-only and unsupported paths do not claim to issue grants.
- **Hard part:** The same RPC can have different capabilities on two chains or account versions. EIP-1271 validates signatures; it does not give a manager permission to execute from the account.

| Wallet or integration | Planned coverage |
| --- | --- |
| Sphinc Wallet and web UI | Opt in from the wallet; wire web controls and Wallitify's Sphinc adapter. Verify the real SLH-DSA path. |
| AutoLift Cell, web UI, and extension | Wire Cell adapter, standalone extension, and Wallitify built-in wallet. Protect Store and funding authority. |
| Safe | Review a pinned Safe version and constrained module. Require normal threshold approval to install or grant. |
| Other ERC-4337 accounts | Support only verified execution adapters. EntryPoint or ERC-7821 support alone is insufficient. |
| Wallitify and registered wallet pages | Carry grant RPC through protocol, stub, router, and SDK. Forward only explicit adapter support. |
| Floret standalone, linked, and web | Share the grant service and UI. Use the selected host; the link bridge is transport, not grant authority. |
| Plain EOAs and unsupported imported wallets | May act as session accounts. Cannot issue smart-account grants without an explicit supported account setup. |
| Shared clients and dApps | Put typed builders and fixtures in `utils/contract-api` (Node and Rust); use one dApp as a consumer fixture. |

`sc`, `refuje`, `markets`, and the AutoLift site are dApp consumers, not new grantors merely because they connect wallets. Confirm the inventory during the first phase, including test/demo wallets and alternate entry points. No delegation from private rails or opt-in EIP-7702 account migrations in v1.

### R-6 Prove interoperability before rollout

- **Approach:** Pin wire and execution vectors against the draft standards and an independent client. Gate by account implementation, chain, permission type, rules, and submission route.
- **Touches:** Shared Node/Rust helpers, contract suites, extension and web integration tests, and deployment config.
- **Test seam:** Shared fixture battery, real account deployments on Anvil, and existing Chromium extension harness. Document Firefox build/manifest checks separately from browser tests.
- **Acceptance:** [ ] Cross-language encoders match the Solidity ABI and ERC-7579 execution vectors. [ ] Counterfactual grants include verified factory dependencies, or the account must be deployed before a grant. [ ] Prove redemption and revocation with a real manager and supported wallet, not a permissive mock. [ ] No live enablement until account migration, contract review, gas ceilings, and disable/revoke procedures pass.
- **Hard part:** Measure signature, calldata, and bundler costs. Do not assume 65-byte signatures or that a signature registered for another purpose authorizes a grant. A failed simulation or an unverified deployment must fail closed.

## 3. Phases

### Phase 1 — A real permission works with the wallet closed

**Covers:** R-1 Grant through standard RPC, R-2 Redeem without the user, R-3 Enforce attenuation and revocation, and R-6 Prove interoperability before rollout.

**Goal:** On Anvil, approve a capped action from a Sphinc account. A separate session account redeems it after the wallet stops.

**Tasks**

- Trace a single bounded grant from an EIP-1193 fixture through real Sphinc authorization and ERC-7710 redemption.
- Pin draft revisions and vectors for the four ERC-7715 methods and ERC-7579 single and atomic batch modes.
- Compare a reviewed manager with a minimal local adapter; pick the smallest reviewed execution hook that passes the trace.
- Add a first typed permission for a bounded transfer to a fixed recipient, plus mandatory expiry and a cumulative cap.
- Demonstrate attenuation and account-authorized revocation against the same context.
- Measure SLH-DSA verification and calldata costs, with and without any existing presignature path proposed for reuse.

**Proof:** The separate process executes within the cap. Increasing the cap, changing the recipient or redeemer, exceeding the budget, or using a revoked context fails on-chain. Review the manager choice and measured gas before widening scope.

**Not here:** Live deployment, generic call permissions, or silent installation on existing accounts.

### Phase 2 — A rewrite keeps the approved action and caller

**Covers:** R-2 Redeem without the user, R-4 Preserve authority through rewrites, and R-6 Prove interoperability before rollout.

**Goal:** Build and redeem the same approved action through direct and smart-account session submission.

**Tasks**

- Run one Floret txtx intent through real manager calldata and a real session-account execution on Anvil.
- Share redemption encoding, context handling, dependency checks, and simulation across Node and Rust.
- Validate final caller, chain, manager, execution mode, and inner calls after composing rewrites.
- Test direct EOA, ERC-4337 session UserOp, and Safe session submission against a single permission profile.
- Reject caller-changing and opaque wrappers, including ERC-8009 until its real route passes these checks.

**Proof:** Calldata matches across languages. Traces show the session account calling the manager and the granting account calling the target. No user signature or approval is requested during redemption.

**Not here:** Implicit conversion of every send into a delegation, arbitrary relay support, or cross-chain grants.

### Phase 3 — Each wallet offers only grants it can enforce

**Covers:** R-1 Grant through standard RPC, R-3 Enforce attenuation and revocation, and R-5 Cover every wallet surface.

**Goal:** From each supported frontend, review one grant, see its effective limits, and revoke it without relying on local deletion.

**Tasks**

- Run grant, close, redeem, and revoke through Wallitify and its real Sphinc adapter first.
- Wire the same RPC and consent view through Floret standalone, linked, and web hosts without forwarding owner controls to dApps.
- Wire AutoLift through the Cell adapter and both extension paths; require on-chain spend isolation where balances include restricted advances.
- Prove Safe grants using a version-pinned module with a constrained execution path and existing owner threshold approval.
- Add origin/account isolation, grant management, and pending-versus-confirmed revocation status.
- Gate undeployed accounts on verified factory dependencies and unsupported accounts on explicit errors.

**Proof:** Each inventory row has an integration test or a named reason it stays disabled. Changing origin or selected account cannot read or revoke another dApp's grant. AutoLift cannot delegate protected funds or Store administration under the tested profile.

**Not here:** Enabling a manager globally on a beacon upgrade. If a Safe or AutoLift deployment cannot enforce the limits, keep issuance off for that deployment.

### Phase 4 — The feature can be enabled and withdrawn safely

**Covers:** R-2 Redeem without the user, R-3 Enforce attenuation and revocation, R-5 Cover every wallet surface, and R-6 Prove interoperability before rollout.

**Goal:** Enable one reviewed account and chain at a time, with a tested way to stop both new grants and outstanding authority.

**Tasks**

- Run a standalone dApp client against the pinned RPC and ABI. Grant in the browser, then redeem after closing it.
- Test expiry, wrong chain/manager/caller, repeated and concurrent spending, reentrancy, and failed atomic batches.
- Verify migration and rollback against existing account state; test on-chain per-grant revoke and emergency disable for outstanding grants.
- Publish the account/chain capability matrix, gas measurements, known restrictions, and a grant/revoke runbook.
- Run Chromium browser tests, validate Chromium and Firefox packages, and record browser coverage separately from manifest validation.

**Proof:** The release matrix links every enabled row to a verified offline redemption and revocation test. Reviewers can reproduce the tests and confirm that disabling discovery alone does not revoke an issued grant.

**Not here:** Broad production enablement before review, new permission types without enforcers, or long-lived unrestricted session grants.

[7710]: https://eips.ethereum.org/EIPS/eip-7710
[7715]: https://eips.ethereum.org/EIPS/eip-7715

## Changelog

- 2026-12-17 — Draft v1: scope, wallet inventory, proposed limits, and implementation gates.
- 2026-12-17 — Local native-transfer implementation and tests; tracked remaining wallet and rollout gates.
