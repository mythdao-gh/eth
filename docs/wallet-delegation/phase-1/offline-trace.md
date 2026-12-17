# Trace a real grant

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
A session redeems after the owner process exits. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** Sphinc Wallet contract; WalletProxy; EntryPoint ABI.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Run the Anvil fixture with an owner subprocess and a separate session signer.
4. Run the checks and commit the slice.

## 4. Test case

A valid grant permits two native transfers without further owner calls.
