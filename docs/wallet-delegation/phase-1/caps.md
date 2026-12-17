# Enforce the effective grant

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
The session cannot exceed a cap or change the action. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** Wallet tests; ERC-7579 execution format; grant profile.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Enforce fixed recipient, empty calldata, cumulative cap, and expiry.
4. Run the checks and commit the slice.

## 4. Test case

Wrong action, recipient, redeemer, expiry, or cap reverts atomically.
