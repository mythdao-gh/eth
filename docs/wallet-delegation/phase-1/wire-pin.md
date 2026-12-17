# Pin the drafts

## 1. Where this task sits

Phase 1 — A real permission works with the wallet closed.
Clients use one documented wire shape. This phase does not deploy to production.

## 2. What the developer needs to know

**Read first:** ERC-7715 normative types; ERC-7710 manager ABI; ERC-7579 modes.
**Settled:** Use the approved scope in PLAN-wallet-delegation.md.
**Seam:** EIP-1193 fixture, public account methods, and the actual transaction result.
**Run:** From sphinc-wallet/, run forge test and the offline Anvil fixture.
**Unknowns:** Stop rollout if the account cannot enforce the approved profile.

## 3. Workflow

1. Read the inputs and restate the goal.
2. Express the case below as a public-seam test.
3. Pin inputs and compare encoded fixtures with ethers and Solidity.
4. Run the checks and commit the slice.

## 4. Test case

Flat request params; packed single; ABI batch; reject other modes.
