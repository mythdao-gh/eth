# Revoke on-chain

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
The same context cannot redeem after revocation. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** Wallet tests; grant profile; owner approval path.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Revoke by grant ID and invalidate an epoch for emergency shutdown.
4. Run the checks and commit the slice.

## 4. Test case

Revoked contexts and contexts from a disabled epoch fail.
