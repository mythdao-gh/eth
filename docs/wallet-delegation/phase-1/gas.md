# Measure real authorization

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
Reviewers can budget one grant and repeated use. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** Noble proof fixture; real EntryPoint; Sphinc presig tests.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Record grant/revoke and redemption receipt gas; state whether presigs are used.
4. Run the checks and commit the slice.

## 4. Test case

Record SLH-DSA length and calldata; no presig shortcut in the fixture.
