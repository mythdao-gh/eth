# Choose the execution hook

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
No external manager receives general account execution authority. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** ERC-7710 manager roles; Wallet owner auth; DelegationManager reference.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Compare external executor authorization with a self-managed account.
4. Run the checks and commit the slice.

## 4. Test case

The manager is the grantor; direct callers cannot register permission.
