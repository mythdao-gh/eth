# PLAN: wrapper-aware swaps — swap the inner token, not the wrapper

Status: **DRAFT v1 — for review** · 2026-12-30 · scope: new package `eth/swap` (`mythdao-gh/swap`) + no
wrapper changes required (adapters sit outside the wrappers)

**One-line:** a wrapper token `W` is `wrap(I)`. Liquidity should only ever be
needed for the **inner** token `I` — never for `W`. A swap from `W1` to `W2` is
resolved as **unwrap `W1` → its inner `I1` → swap `I1` → `I2` on any venue →
wrap `I2` → `W2`**, all in one atomic transaction. The resolver walks the
`wrapper → inner` graph (including wrappers of wrappers) and accepts any venue
as a plugin — so `wrapper(ETH) → wrapper(DAI)` is `unwrap → ETH (WETH) →
DAI → wrap`, using the existing ETH/DAI pool.

---

## 0. What exists today (measured 2026-12-30)

### 0.1 The wrapper landscape (what "outer" and "inner" mean here)

| where | outer | inner | wrap | unwrap | notes |
| --- | --- | --- | --- | --- | --- |
| `eth/sc/src/Token.sol` | `Token` shares | **any** deposited ERC-20 / native (WETH) | `deposit(IERC20 token, uint amount, address target, address src)`; `depositEth(address target)` | `widthdraw(IERC20 token, uint amount, address target)`; `widthdrawApprove(...)`; `withdrawEth(uint, address payable)` | **basket share wrapper**, not 1:1: `toThis(token, amount) = amount * totalSupply / token.balanceOf(this)`, `fromThis` is the inverse; deposit takes a fee `r >> margin[token]` (minted to owner). No `underlying()` |
| `eth/sc/src/core/ModularTokenCore.sol` | `ModularTokenCore` shares | any registered asset (ERC-20 / WETH via `weth`) | `deposit(...)`, `depositEth(...)` | `withdraw(...)`, `withdrawEth(...)`, `withdrawApprove(...)` | same share math (`gross = amount * supply / managedAssets`), asset margin fee, position modules (ERC-4626) |
| `eth/fakeable/src/FakeableERC20.sol` | `FakeableERC20` (real + fake legs) | one `underlying` (set once) | `wrap(uint amount)` | `unwrap(uint amount)` | 1:1 on received amount (fee-on-transfer safe); **only `real` redeems**; vault seam (self by default) |
| `eth/sc/src/modules/ERC4626PositionModule.sol` + OZ `ERC4626` | vault shares | `asset()` | `deposit(assets, receiver)` | `withdraw` / `redeem` | share-price (exchange-rate) wrapper; `previewRedeem` first, `convertToAssets` fallback |
| WETH (`eth/sc/src/interfaces/IWETH.sol`) | WETH | native ETH | `deposit() payable` | `withdraw(uint)` | the native-ETH anchor; `sc.Token`/`ModularTokenCore` already treat WETH as the ETH path |
| `eth/markets/src/OutcomeToken.sol` | outcome token | `underlying` (market collateral) | **disabled** (`wrap` reverts "use Event.deposit") | **disabled** (`unwrap` reverts "use Event.redeem") | a `FakeableERC20` derivative whose flows route through `Event.deposit(k, amount)` / `Event.redeem(k)` and only settle after resolution — **not a wrapper-path candidate** |
| `eth/markets/src/Event.sol` | — | — | `deposit(uint8 k, amount)` | `redeem(uint8 k)` | the pool, not a wrapper (`underlying()` exists but is the event's collateral) |

**Every wrapper is 1:1 except the two `sc` share tokens, which are baskets.**
There is currently **no common wrapper interface**: `FakeableERC20.underlying()`
exists, `ERC4626.asset()` exists, WETH has `deposit`/`withdraw`, `sc.Token` has
`widthdraw(token, …)`. A swap layer must discover all of these without
rewriting them.

### 0.2 The swap surfaces that exist today

| where | what | shape |
| --- | --- | --- |
| `eth/sc/src/modules/UniswapFeeRelay.sol` | `IFeeRelay(relay(feeToken, payoutToken, amount, minAmountOut))` over a Uniswap V3 `exactInputSingle` | venue-specific, single-hop, fee-collection use only |
| `eth/contract-api/src/core/route.ts` | off-chain `SwapProvider` (`univ2` \| `univ3` \| `bridge` \| `rail`) → GKE1 flow steps, `composeRoute(swaps, bridges, settle)` | off-chain only; quotes are async; legs are `call` steps |
| `eth/launch/src/fund.js` | `ensureGas` — the UniV2 `swapExactTokensForETH` funding path | funding only |
| `eth/flow` (`FlowDeflator`, `SteelFlowExecutor`) | executes reviewable GKE1 flows (a `MockSwapper` stub in tests) | route transport, not a swap engine |

So there is a **swap-quote concept only off-chain** and **no on-chain router**,
and nothing that knows a token wraps another token.

### 0.3 What must not change

- **No wrapper is rewritten.** Adapters live outside (they inspect and call the
  wrapper's existing entry points), so `fakeable`, `sc`, `markets` keep their
  ABIs and their tests.
- **Liquidity is only required for inner/base tokens.** That is the whole point:
  N wrappers over M base tokens need the M base pools, not N×N wrapper pairs.
- **A swap is atomic.** Either the whole `unwrap → swap → wrap` lands, or
  nothing does — there is no intermediate custody left behind.

---

## 1. Requirements

- **R-1 — resolve inner tokens.** Given `tokenIn`, `tokenOut`, the router
  determines each one's **anchor** by walking `wrapper → inner` edges (depth
  capped) and plans the swap on the anchors, adding the wrap/unwrap legs. Two
  wrappers with the same anchor need **no venue at all** (just `unwrap` + `wrap`).
- **R-2 — apply to every current and new wrapper.** Existing wrappers are
  covered by **generic adapters** (1:1 `underlying()`/`wrap`/`unwrap`,
  OZ `ERC20Wrapper` / `FakeableERC20`, ERC-4626 `asset()`/`deposit`/`withdraw`,
  WETH, the `sc` share tokens) and a **permissionless registration** surface;
  a new wrapper works by deploying/pointing an adapter — no core change, no
  router upgrade. A conformance suite defines what "works" means.
- **R-3 — any swap service.** A venue is anything implementing `ISwapVenue`
  (`quote` + `swap`): UniV2, UniV3, an aggregator, a custom pool, or **another
  router path** (nested). The router is venue-agnostic; the path names the venue
  or the resolver picks it from quotes.
- **R-4 — nested swaps.** Support (a) wrapper chains `W2 → W1 → base`,
  (b) multi-hop venue routes, (c) a venue step whose output is again a wrapper
  (re-collapsed), and (d) a recursive inner-swap step (`INNER_SWAP` calling the
  router's own executor). Depth- and step-capped.
- **R-5 — safe, atomic, exact.** Balance-delta accounting on every leg
  (fee-on-transfer / rebasing inner tokens), exact approvals reset after use,
  `minOut` per leg and for the whole route, deadline, `nonReentrant`, no funds
  left in the router. A wrapper that reports a false `underlying()` or a false
  amount can only cause a revert (the router never trusts the wrapper's number).
- **R-6 — quoted and discoverable.** A `view` quote returns the route with the
  expected amount out (`preview` per wrapper leg + venue quote), rounded the
  same way the executor will round it; no route → a clear revert, never a silent
  zero.
- **R-7 — no authority.** The router is stateless and permissionless (no owner,
  no registry gate): a path can be supplied by the caller (who chooses their own
  venues); the resolver's registry is **advisory discovery** only, and using it
  is an explicit opt-in (`swapAuto`), never an enforced allowlist that could be
  captured.

---

## 2. The design

### 2.1 The three interfaces (the whole surface)

```solidity
/// One wrapper kind's adapter. Adapters sit outside the wrappers (no wrapper changes).
interface IWrapperAdapter {
    /// This adapter claims `wrapper` (view); the inner token it unwraps to, or address(0) if not.
    function innerOf(address wrapper) external view returns (address inner);
    /// What `amount` of `wrapper` would return as inner (view; amount == 0 → 1-unit rate).
    function previewUnwrap(address wrapper, uint256 amount) external view returns (uint256 innerAmount);
    /// What `innerAmount` of `inner` would mint as `wrapper` (view).
    function previewWrap(address wrapper, uint256 innerAmount) external view returns (uint256 wrappedAmount);
    /// Pull `amount` of `wrapper` from msg.sender (already approved) → send inner to `to`.
    function unwrap(address wrapper, uint256 amount, address to) external returns (uint256 innerOut);
    /// Pull `innerAmount` of `inner` from msg.sender (already approved) → send wrapped to `to`.
    function wrap(address wrapper, uint256 innerAmount, address to) external returns (uint256 wrappedOut);
}

/// Any swap service. One adapter per venue; the router never knows the venue's ABI.
interface ISwapVenue {
    function name() external view returns (string memory);
    /// Amount out for `amountIn` now (view). Reverts / returns 0 = cannot quote on-chain.
    function quote(address tokenIn, address tokenOut, uint256 amountIn, bytes calldata data)
        external view returns (uint256 amountOut);
    /// Execute; the venue pulls `amountIn` from msg.sender (already approved) and
    /// must deliver at least `minOut` of `tokenOut` to `to`.
    function swap(address tokenIn, address tokenOut, uint256 amountIn, uint256 minOut,
                 address to, bytes calldata data) external returns (uint256 amountOut);
}

/// The router's path: a flat list of steps; `INNER_SWAP` steps nest another path.
struct Step {
    uint8 kind;            // 0 = UNWRAP, 1 = WRAP, 2 = VENUE, 3 = INNER_SWAP
    address target;        // adapter | wrapper | venue | nested router target
    address tokenIn;
    address tokenOut;
    uint256 minOut;        // per-leg floor (0 = use the route's floor at the end only)
    bytes data;            // venue calldata, nested path, adapter hint
}
```

The router executes a `Step[]` **in order**: it holds the running amount in its
own balance, pulls only the first step's input from `msg.sender`, and at the end
transfers the last output to the recipient, assert-checking the balance delta at
each step and that no token is left over.

### 2.2 The anchor walk (R-1)

`anchor(token)` = walk `innerOf(token)` through the trusted adapter set until no
adapter claims the current value, capping the walk (default **4** layers), and
returning the chain `[t0, t1, …, base]`. A cycle or an over-depth chain is a
revert (`WrapperCycle`, `WrapperDepthExceeded`). Then:

```text
resolve(W1, W2):
  if W1 == W2: identity
  [W1 … B1] = anchor(W1)      [W2 … B2] = anchor(W2)
  if B1 == B2:  unwrap legs W1→B1 · wrap legs B2→W2          (no venue)
  else:         unwrap legs W1→B1 · venue path B1→B2 · wrap legs B2→W2
```

The anchor is the **base token** — the deepest non-wrapper token, or a declared
anchor (ETH is represented by WETH, the convention `sc.Token` already uses).
Liquidity is therefore needed for bases only.

### 2.3 Wrappers of wrappers and nested venues (R-4)

`anchor` already handles `W2(W1(base))`: the unwrap legs walk down `W2→W1→base`
and the wrap legs walk back up. A venue whose output is a wrapper is handled by
the same walk (the resolver re-anchors the venue's `tokenOut`). A route that
calls the router itself is an `INNER_SWAP` step — its sub-`Step[]` is executed by
the same executor with the running amount, so nesting is unbounded in
composition but bounded in gas by the step/depth caps (default 8 steps, depth 4).

### 2.4 Adapters for the current wrappers (R-2)

| adapter | claims | inner | wrap / unwrap calls |
| --- | --- | --- | --- |
| `Erc20WrapperAdapter` (generic) | `underlying()` + (`wrap`/`unwrap` **or** `deposit`/`withdraw`) | `underlying()` | `FakeableERC20`: `wrap(amount)` / `unwrap(amount)` (received-amount; real-only redeem — `fake` is not part of the swappable balance and is simply left alone); OZ `ERC20Wrapper`: same |
| `WethAdapter` | the chain's WETH (per-chain table, or anything `deposit()`/`withdraw(uint)` + `deposit()` payable) | native ETH (`address(0)` as the anchor) | `deposit{value: amount}()` / `withdraw(amount)` |
| `Erc4626Adapter` | `asset()` + ERC-4626 `deposit`/`withdraw`/`redeem` | `asset()` | `deposit(assets, to)` / `redeem(shares, to, owner)`; share rounding through `previewRedeem` |
| `ScShareAdapter` (opt-in, named inner) | `sc.Token` / `ModularTokenCore` | **caller names the inner asset** | `deposit(asset, amount, to, msg.sender)` / `widthdraw(asset, shares, to)` — share math and the deposit fee are in the preview |
| `OutcomeToken` | — | — | **no adapter** — its `wrap`/`unwrap` revert ("use Event.deposit/redeem"); a market outcome is only swappable post-resolution through `Event.redeem`, which is a market action, not a wrapper path |

`ScShareAdapter` is the honest exception to "one inner": a `sc` share token is a
**basket** — the same share can be redeemed as any deposited asset at the
current ratio. It is therefore only reachable when the caller names the inner
asset explicitly (the resolver does not guess a basket's anchor), and its
preview is share-math + fee (`fromThis`).

A wrapper is **registered** permissionlessly (`registry.set(wrapper, adapter)`),
and adapters are also asked directly (`innerOf`) in `swapAuto` discovery. The
registry is **advisory**: `swapPath` (explicit `Step[]`, caller-chosen venue)
never consults it, so capturing the registry can never redirect a caller's funds.

### 2.5 The router's execution contract (R-5)

- **Pull/exact approvals**: the router `safeTransferFrom`s the first input from
  `msg.sender`; each leg's allowance is `forceApprove(target, amount)` then
  reset to `0` after the call (the `ERC4626PositionModule` pattern), never an
  unlimited approval.
- **Balance-delta accounting**: after each step the router measures
  `tokenOut.balanceOf(address(this)) - before` and uses the **measured** amount,
  rejecting a mismatch (`UnexpectedDelta`). This makes fee-on-transfer and
  rebasing inners correct by construction (the same rule `Token._depositEth` and
  `ModularTokenCore` already enforce with `UnexpectedBalanceDelta`).
- **No residue**: at the end every token the route touched must be at its
  pre-call balance at the router (`ResidualBalance` revert); the output goes to
  `recipient` directly.
- **Floors**: `minOut` per step and a final `minOut` on the whole route;
  `deadline`; `nonReentrant`. Reverts bubble with the step index
  (`StepFailed(i, reason)`).
- **Malicious wrapper neutrality**: the router never reads an amount from a
  wrapper — only the measured delta — so a lying `previewUnwrap`/`underlying`
  can at worst cause a revert or a worse quote the caller's `minOut` rejects.
- **Permit path**: optional `permit` (EIP-2612) / `receiveWithAuthorization`
  (EIP-3009, `eth/auth`'s `AuthToken` surface) before the first pull, so a swap
  needs one signature, not an approval transaction.

### 2.6 Quoting (R-6)

`quote(tokenIn, tokenOut, amountIn)` is a `view` that builds the same `Step[]`
`swapPath` would execute and computes `amountOut` by chaining `previewUnwrap` /
`previewWrap` and each venue's `quote`. The **rounding is the executor's**:
share wrappers floor on redeem (`previewRedeem`), so the quote is the value the
executor will actually measure, and the final `minOut` is what the caller signs
against. A venue with no on-chain quote (e.g. an intent venue) returns 0 and the
caller must supply its own `minOut` (`NoQuote` vs `minOut` supplied).

### 2.7 Off-chain composition (the existing route layer)

`eth/contract-api/src/core/route.ts` already builds GKE1 flows with `univ2` /
`univ3` legs and `composeRoute`. The plan does not replace it: an off-chain
route can add wrapper legs to the same flow (an `unwrap` call step, a swap step,
a `wrap` step), or — once `eth/swap` exists — a single `call` to the router.
The on-chain router is the atomic, trust-minimised executor; the TS route is the
reviewable plan the user signs.

---

## 3. Per-repo dispositions

| repo | change |
| --- | --- |
| `eth/swap` (new, `mythdao-gh/swap`) | `IWrapperAdapter`, `ISwapVenue`, `ISwapRouter`/`Step`, `WrapperRegistry`, `InnerSwapRouter`, adapters `Erc20WrapperAdapter` / `WethAdapter` / `Erc4626Adapter` / `ScShareAdapter`, reference venues `UniswapV2Venue` / `UniswapV3Venue`, `SPEC-wrapper-swaps.md`, conformance suite |
| `eth/fakeable` | **no change** (its `underlying()`/`wrap`/`unwrap` are already the generic shape) |
| `eth/sc` | **no change**; `ScShareAdapter` reads `Token`/`ModularTokenCore`'s existing `deposit`/`widthdraw` and share math; `UniswapFeeRelay` stays a `IFeeRelay` |
| `eth/markets` | **no change**; `OutcomeToken` is explicitly not a wrapper-path candidate (its wrap/unwrap revert; `Event.deposit`/`redeem` is a market action) |
| `eth/auth` | **no change** — the permit/EIP-3009 path uses its existing `AuthToken` surface |
| `eth/contract-api` | later: a `wrapperLegs` helper next to `swapLeg()` in `route.ts` (optional; the router call is already a single `call` step) |
| `websites` | optional: a swap page on the `contracts` mini-frontends using the router (quotes via the read harness) |

---

## 4. Non-goals

- No new liquidity pools, no AMM math, no liquidity provision — the system uses
  **whatever venues exist**.
- No change to any wrapper's ABI (adapters are external).
- No custody between calls: the router holds no balances and has no owner.
- Not a bridge / not cross-chain (that is the GKE1 route + bridge legs; a
  cross-chain route can be composed from this router's calls).
- Not an intent/solver protocol: intent venues that settle asynchronously are
  out of the atomic path (they can be a venue adapter only when they deliver in
  the same tx, e.g. a presigned fill; otherwise they are the off-chain route's
  job).
- Not a market redemption path: `OutcomeToken`/`Event` stays a market action.

---

## 5. Milestones

| id | milestone | done when |
| --- | --- | --- |
| S-1 | **the seam + conformance** — `IWrapperAdapter`, `ISwapVenue`, `ISwapRouter`/`Step`, `WrapperRegistry`, `SPEC-wrapper-swaps.md`, `MockWrapper` + `MockVenue`, the conformance suite | forge tests: a generic `underlying()`+`wrap`/`unwrap` wrapper is claimed and round-trips; `preview*` matches what the executor measures; unknown token → `innerOf == 0`; cycle and over-depth rejected; a registered wrapper advertises an adapter; `swapPath` ignores the registry |
| S-2 | **the executor** — `InnerSwapRouter` runs `Step[]` (UNWRAP, WRAP, VENUE), balance-delta at every step, exact-and-reset approvals, no residue, floors, deadline, `nonReentrant`; `WethAdapter` + `Erc20WrapperAdapter` + `UniswapV2Venue` | forge tests: `wrapper(WETH) → wrapper(DAI)` through the ETH/DAI venue (mock; then a mainnet fork): `unwrap → swap → wrap`, atomic; a failing leg reverts the whole route; fee-on-transfer inner is measured not trusted; under-`minOut` reverts at the leg; no dust left; a non-compliant ERC-20 (returns nothing) works |
| S-3 | **the resolver + quote** — anchor walk (depth-capped), same-anchor no-venue path, multi-hop venue path, `INNER_SWAP` recursion, `quote` view | forge tests: same-anchor `W1 → W2` needs no venue; a multi-hop route picks a venue order from quotes; nested `INNER_SWAP` path executes; depth/step caps enforced; quote rounding equals the executed amount for a share wrapper (`previewRedeem`) |
| S-4 | **current wrappers** — `Erc4626Adapter`, `ScShareAdapter` (named inner, share-math + fee preview), the `OutcomeToken` exclusion | forge tests: an ERC-4626 vault share swaps to a base via `asset()`; `sc.Token` share redeems to a named asset at `fromThis` and the fee is in the quote; `OutcomeToken` is not claimed; `FakeableERC20` real-only redeem leaves `fake` untouched |
| S-5 | **venues + deploy** — `UniswapV3Venue` (the `UniswapFeeRelay` shape), optional `permit`/EIP-3009 entry, `deploy` plan (canonical singleton router on the six chains, CreateX permissionless salt; venue adapters per chain) | fork tests against real mainnet WETH/USDC/DAI pools; `deploy check` on the six chains; the router has no owner and no upgrade surface |

---

## 6. Link coordination

- **`fakeable` (t-…)** — FYI only: its `underlying()`/`wrap`/`unwrap` already
  fits `Erc20WrapperAdapter`; nothing to change. Its `fake` leg is not part of
  the swappable balance and the adapter's real-only redeem is the documented
  behaviour.
- **`sc`** — FYI: `Token`/`ModularTokenCore` are basket share wrappers; the
  adapter is opt-in and names the inner asset; the existing deposit fee and
  share math are the preview. No contract change.
- **`markets`** — FYI: `OutcomeToken` is excluded (wrap/unwrap disabled);
  `Event.deposit`/`redeem` stays the market path.
- **No blocking coordination**: the system is additive and does not require any
  repo to change. A terminal that wants its own wrapper supported points the
  conformance suite at it and adds an adapter row in `eth/swap`.

---

## 7. Risks and open questions

- **Registry capture → advisory only.** `swapPath` never reads the registry; the
  resolver reads it only in `swapAuto`, which is the caller's opt-in. A
  captured registry can mis-route a `swapAuto` quote (the caller's `minOut`
  still binds) but can never touch a `swapPath` call.
- **Malicious wrappers.** A wrapper can lie about `underlying()` or its preview
  — the executor measures deltas, so the failure mode is a revert or an amount
  the caller's `minOut` rejects, never a hidden loss. What an adapter cannot
  defend against is a wrapper that is *itself* the attacker's contract (as with
  any ERC-20); the mitigation is the caller choosing the wrapper they trust.
- **Rebasing / fee-on-transfer inners** — covered by balance-delta; share
  wrappers with a fee (`sc`'s `margin`) are quoted minus the fee.
- **Rounding** — share wrappers floor; a round-trip `wrap → unwrap` can lose
  dust. The quote is computed with the executor's rounding and the per-leg
  `minOut` absorbs the dust; a "zero out" round-trip reverts.
- **Non-standard ERC-20s** (no return value, `USDT`-style) — `SafeERC20`.
- **Gas** — a nested route is many external calls; the caps (8 steps, depth 4)
  bound it. A route that is too deep is refused, not silently truncated.
- **Reentrancy through a wrapper** (ERC-777 / callback-bearing inner) — the
  router holds no state across calls; `nonReentrant` and delta checks are the
  guard. An `INNER_SWAP` step shares the same guard.
- **Open questions for review:** (a) the depth cap value (4) and step cap (8);
  (b) whether `swapAuto` should exist at all in v1 or only `swapPath` (a router
  with only an explicit path is smaller and cannot be mis-routed); (c) native
  ETH in the path — the anchor is WETH (wrap/unwrap is the venue-agnostic leg),
  so `swap{value}` on the entry should accept ETH as `tokenIn = native`;
  (d) whether `ScShareAdapter` waits for a `Token.underlying()`-style getter
  (it cannot be added: `Token` is a basket) or stays named-inner only;
  (e) the venue adapter list for v1 (UniV2 + UniV3 enough?).
