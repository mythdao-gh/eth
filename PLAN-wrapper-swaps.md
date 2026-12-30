# PLAN: wrapper-aware swaps — swap the inner token, not the wrapper

Status: **IMPLEMENTED — S-1..S-5 landed in `eth/swap` (`mythdao-gh/swap` @ 778fa86); 33 forge tests
green** · 2026-12-30 · scope: new package `eth/swap` (`mythdao-gh/swap`) + no wrapper changes
required (adapters sit outside the wrappers)

**One-line:** a wrapper token `W` is `wrap(I)`. Liquidity should only ever be
needed for the **inner** token `I` — never for `W`. A swap from `W1` to `W2` is
**unwrap `W1` → its inner `I1` → swap `I1` → `I2` on any venue → wrap `I2` →
`W2`**, all in one atomic transaction. The resolver walks the `wrapper → inner`
graph (including wrappers of wrappers) and accepts any venue as a plugin — so
`wrapper(ETH) → wrapper(DAI)` is `unwrap → ETH → DAI → wrap`, using the existing
ETH/DAI pool.

**v2 (this revision) resolves every open question (user decisions, 2026-12-30):**

- **No caps** — no depth cap, no step cap. The walk follows `innerOf` until a
  token no adapter claims; a *cycle* is still refused (it is an impossibility,
  not a limit). Gas is the only bound, and a route that runs out of gas reverts
  atomically.
- **No auto** — the router executes only an **explicit path** supplied by the
  caller. There is no `swapAuto`, no resolver that picks venues. The wrapper
  registry is discovery metadata (for quotes / UI / off-chain planning) and is
  never consulted by the executor.
- **Plain ETH is allowed** — `address(0)` is a first-class token in the path
  (entry `msg.value`, native venues, native recipient payout); WETH is just
  another adapter on the same graph.
- **Named-inner stays** — a basket share (`sc.Token` / `ModularTokenCore`) is
  reached only when the caller names the inner asset; nothing guesses a basket's
  anchor.
- **Multi-wrappers are explicit** — a wrapper chain `W_n(…W_2(W_1(base)))` is
  emitted as **one WRAP/UNWRAP step per layer** in the path (visible to the
  caller and to `minOut`), not collapsed into a magic step.
- **Uniswap v4 is a first-class venue** — `UniswapV4Venue` over the canonical
  `PoolManager` (per-chain, from the Uniswap deployments table; the six chains:
  1 `0x000000000004444c5dc75cB358380D2e3dE08A90`, 10 `0x9a13f98Cb987694C9F086b1F5eB990EeA8264Ec3`,
  8453 `0x498581fF718922c3f8e6A244956aF099B2652b2b`, 42161 `0x360E68faCcca8cA495c1B759Fd9EEe466db9FB32`,
  11155111 `0xE03A1074c86CFeDd5C142C4F04F1a1536e203543`, 84532 `0x05E73354cFDd6745C338b50BcFDfA3Aa6fA03408`),
  flash-accounting swap with `unlock`/`unlockCallback`, native ETH as
  `Currency.wrap(address(0))`, and the honest caveat that v4 has **no view
  quote** on-chain (the V4Quoter reverts to compute, so its quote is off-chain).

---

## 0. What exists today (measured 2026-12-30)

### 0.1 The wrapper landscape (what "outer" and "inner" mean here)

| where | outer | inner | wrap | unwrap | notes |
| --- | --- | --- | --- | --- | --- |
| `eth/sc/src/Token.sol` | `Token` shares | **any** deposited ERC-20 / native (WETH) | `deposit(IERC20 token, uint amount, address target, address src)`; `depositEth(address target)` | `widthdraw(IERC20 token, uint amount, address target)`; `widthdrawApprove(...)`; `withdrawEth(uint, address payable)` | **basket share wrapper**, not 1:1: `toThis(token, amount) = amount * totalSupply / token.balanceOf(this)`, `fromThis` is the inverse; deposit takes a fee `r >> margin[token]` (minted to owner). No `underlying()` |
| `eth/sc/src/core/ModularTokenCore.sol` | `ModularTokenCore` shares | any registered asset (ERC-20 / WETH via `weth`) | `deposit(...)`, `depositEth(...)` | `withdraw(...)`, `withdrawEth(...)`, `withdrawApprove(...)` | same share math (`gross = amount * supply / managedAssets`), asset margin fee, position modules (ERC-4626) |
| `eth/fakeable/src/FakeableERC20.sol` | `FakeableERC20` (real + fake legs) | one `underlying` (set once) | `wrap(uint amount)` | `unwrap(uint amount)` | 1:1 on received amount (fee-on-transfer safe); **only `real` redeems**; vault seam (self by default) |
| `eth/sc/src/modules/ERC4626PositionModule.sol` + OZ `ERC4626` | vault shares | `asset()` | `deposit(assets, receiver)` | `withdraw` / `redeem` | share-price (exchange-rate) wrapper; `previewRedeem` first, `convertToAssets` fallback |
| WETH (`eth/sc/src/interfaces/IWETH.sol`) | WETH | native ETH (`address(0)`) | `deposit() payable` | `withdraw(uint)` | the native anchor; `sc.Token`/`ModularTokenCore` already treat WETH as the ETH path |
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

- **R-1 — resolve inner tokens.** `anchor(token)` walks `wrapper → inner` edges
  through the wrapper adapters and returns the full chain `[t0, …, base]` (no
  depth cap; a cycle reverts). Two wrappers with the same anchor need **no venue
  at all** — the route is `unwrap` legs + `wrap` legs.
- **R-2 — apply to every current and new wrapper.** Existing wrappers are
  covered by **generic adapters** (1:1 `underlying()`/`wrap`/`unwrap`,
  OZ `ERC20Wrapper` / `FakeableERC20`, ERC-4626 `asset()`/`deposit`/`withdraw`,
  WETH, the `sc` share tokens) and a **permissionless registration** surface;
  a new wrapper works by deploying/pointing an adapter — no core change, no
  router upgrade. A conformance suite defines what "works" means.
- **R-3 — any swap service.** A venue is anything implementing `ISwapVenue`
  (`quote` + `swap`): UniV2, UniV3, **UniV4**, an aggregator, a custom pool, or
  another router path (nested). The router is venue-agnostic and **executes only
  an explicit caller-supplied path**; it never chooses a venue.
- **R-4 — nested and multi-wrapper swaps, explicitly.** The path is a flat
  `Step[]` where every layer and every leg is its own step:
  (a) wrapper chains `W3(W2(W1(base)))` → one WRAP/UNWRAP per layer (no cap);
  (b) multi-hop venue routes → one VENUE step per hop;
  (c) a venue whose output is again a wrapper → the wrap step follows it;
  (d) a nested sub-path (`INNER_SWAP`) calling the router's own executor.
- **R-5 — safe, atomic, exact.** Balance-delta accounting on every leg
  (fee-on-transfer / rebasing inner tokens), exact approvals reset after use,
  `minOut` per leg and for the whole route, deadline, `nonReentrant`, no funds
  left in the router. A wrapper that reports a false `underlying()` or a false
  amount can only cause a revert (the router never trusts the wrapper's number).
- **R-6 — quoted.** `quotePath(Step[])` is a `view` that replays the same path
  with `previewUnwrap`/`previewWrap` and each venue's quote, rounded the same way
  the executor rounds. A venue without a view quote (v4) has its quote supplied
  off-chain and the caller's `minOut` is what binds on-chain.
- **R-7 — no authority.** The router is stateless and permissionless (no owner,
  no upgrade surface, no gate). The wrapper registry is **discovery metadata
  only** and is never read by the executor.

---

## 2. The design

### 2.1 The three interfaces (the whole surface)

```solidity
/// One wrapper kind's adapter. Adapters sit outside the wrappers (no wrapper changes).
/// `address(0)` as `inner` means native ETH.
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
    /// Amount out for `amountIn` now (view). Returns 0 = no on-chain quote (caller supplies minOut).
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
    address tokenIn;       // address(0) = native ETH
    address tokenOut;      // address(0) = native ETH
    uint256 minOut;        // per-leg floor (0 = use the route's floor at the end only)
    bytes data;            // venue calldata (v4 PoolKey + fee tier), nested path, adapter hint
}
```

The router executes a `Step[]` **in order**, pulling only the first step's input
(from `msg.sender`; when `tokenIn == address(0)` the input is `msg.value`) and
transferring the last output to `recipient`. Every step asserts its balance
delta and the route asserts that no token is left over.

### 2.2 The anchor walk (R-1)

`anchor(token)` = walk `innerOf(token)` until no adapter claims the current
value, returning the chain `[t0, t1, …, base]`. **No depth cap.** A repeat of an
already-seen token is a cycle and reverts (`WrapperCycle`); nothing else is
refused. Then:

```text
anchor(W1) = [W1, …, B1]      anchor(W2) = [W2, …, B2]
if W1 == W2:  identity
if B1 == B2:  unwrap legs W1→…→B1, then wrap legs B2→…→W2   (no venue)
else:         unwrap legs W1→…→B1 · venue path B1→B2 · wrap legs B2→…→W2
```

The anchor is the **base token** — the deepest token no adapter claims. Native
ETH (`address(0)`) is a valid base (`WethAdapter.innerOf = address(0)`), and
WETH is a valid anchor too; the path decides which it uses. Liquidity is needed
for bases only.

### 2.3 Multi-wrappers, nesting and venues (R-4)

- **A wrapper chain is explicit**: `W3(W2(W1(base)))` is emitted as
  `UNWRAP(W3→W2) · UNWRAP(W2→W1) · UNWRAP(W1→base)` (and the mirror for the
  output side). Each layer has its own step, its own `minOut`, and its own
  adapter. There is no depth limit; a route is as long as the chain is.
- **A venue hop is explicit**: each hop is a VENUE step naming the venue adapter
  and the hop's `data` (fee tier, `PoolKey`, hook data).
- **An output wrapper is explicit**: the wrap legs follow the venue step, one
  per layer.
- **Nesting**: an `INNER_SWAP` step carries an abi-encoded `Step[]` the same
  executor runs with the running amount — so a caller can compose a sub-route
  a venue itself expects (e.g. a venue that wants a pre-swapped input), and
  nesting is unbounded (the executor recurses; gas is the bound).

### 2.4 Adapters for the current wrappers (R-2)

| adapter | claims | inner | wrap / unwrap calls |
| --- | --- | --- | --- |
| `Erc20WrapperAdapter` (generic) | `underlying()` + (`wrap`/`unwrap` **or** `deposit`/`withdraw`) | `underlying()` | `FakeableERC20`: `wrap(amount)` / `unwrap(amount)` (received-amount; real-only redeem — `fake` is not part of the swappable balance and is simply left alone); OZ `ERC20Wrapper`: same |
| `WethAdapter` | the chain's WETH (or any token with `deposit()` payable + `withdraw(uint)`) | native ETH (`address(0)`) | `deposit{value: amount}()` / `withdraw(amount)` |
| `Erc4626Adapter` | `asset()` + ERC-4626 `deposit`/`withdraw`/`redeem` | `asset()` | `deposit(assets, to)` / `redeem(shares, to, owner)`; share rounding through `previewRedeem` |
| `ScShareAdapter` (**named inner only**) | `sc.Token` / `ModularTokenCore` | **the caller names the inner asset** | `deposit(asset, amount, to, msg.sender)` / `widthdraw(asset, shares, to)` — share math and the deposit fee are in the preview |
| `OutcomeToken` | — | — | **no adapter** — its `wrap`/`unwrap` revert ("use Event.deposit/redeem"); a market outcome is only swappable post-resolution through `Event.redeem`, which is a market action, not a wrapper path |

`ScShareAdapter` stays **named-inner**: a `sc` share token is a **basket** — the
same share redeems as any deposited asset at the current ratio — so its
`innerOf` is whatever the caller declares for that call, never a guess. Naming a
basket wrapper therefore always means one adapter per (wrapper, inner) pair, and
the adapter's preview is share math + fee (`fromThis`).

The registry (`registry.set(wrapper, adapter)` plus the optional per-call
adapter hint) is **discovery metadata**: quotes, UI, off-chain planning. The
**executor never reads it** — a `Step` names its adapter/wrapper/venue
explicitly.

### 2.5 The router's execution contract (R-5)

- **Pull/exact approvals**: the router `safeTransferFrom`s the first input from
  `msg.sender`; each leg's allowance is `forceApprove(target, amount)` then
  reset to `0` after the call (the `ERC4626PositionModule` pattern), never an
  unlimited approval. When the first input is native (`tokenIn == address(0)`)
  the entry is `payable` and `msg.value` is the input.
- **Balance-delta accounting**: after each step the router measures
  `tokenOut.balanceOf(address(this)) - before` (or `address(this).balance` delta
  for native) and uses the **measured** amount, rejecting a mismatch
  (`UnexpectedDelta`). This makes fee-on-transfer and rebasing inners correct by
  construction (the same rule `Token._depositEth` and `ModularTokenCore` already
  enforce with `UnexpectedBalanceDelta`).
- **No residue**: at the end every token the route touched must be at its
  pre-call balance at the router (`ResidualBalance` revert); the output goes to
  `recipient` directly (native payout included).
- **Floors**: `minOut` per step and a final `minOut` on the whole route;
  `deadline`; `nonReentrant`. Reverts bubble with the step index
  (`StepFailed(i, reason)`).
- **Malicious wrapper neutrality**: the router never reads an amount from a
  wrapper — only the measured delta — so a lying `previewUnwrap`/`underlying`
  can at worst cause a revert or a worse quote the caller's `minOut` rejects.
- **Permit path**: optional `permit` (EIP-2612) / `receiveWithAuthorization`
  (EIP-3009, `eth/auth`'s `AuthToken` surface) before the first pull, so a swap
  needs one signature, not an approval transaction.
- **Native ETH**: `address(0)` in `tokenIn`/`tokenOut`; a native input is
  `msg.value`, a native output is sent with the recipient call (the ETH-unwrap
  leg of a `WethAdapter` or a v4 native pool). ERC-20 and native legs share one
  `_delta` helper so the accounting is the same for both.

### 2.6 Venues (R-3, including UniV4)

Each venue is an adapter over an existing on-chain venue; the router never sees
a venue's ABI.

| venue adapter | venue surface | quote | notes |
| --- | --- | --- | --- |
| `UniswapV2Venue` | router `swapExactTokensForTokens` / `swapExactETHForTokens` (per-chain router address) | `getAmountsOut` (view) | path `data` = the hop path or the pair |
| `UniswapV3Venue` | SwapRouter `exactInputSingle` / `exactInput` (the `UniswapFeeRelay` shape) | `Quoter` / `QuoterV2` — a view-ish quoter call, best-effort | `data` = fee tier (+ optional path); `exactInput` supports multi-hop inside one hop |
| **`UniswapV4Venue`** | canonical `PoolManager` (per chain, see §2.6 table): `unlock` → `unlockCallback` → `swap(PoolKey, SwapParams, hookData)` returning `BalanceDelta`; settle the debit with `sync`+`settle`, take the credit with `take` | **none on-chain** — the V4Quoter computes by reverting (not a view); quote returns 0 and the caller supplies `minOut` from an off-chain quoter/SDK | native ETH is `Currency.wrap(address(0))` (zero address sorts first in `currency0`); `data` carries the `PoolKey` (`currency0, currency1, fee, tickSpacing, hooks`) and the hook data; `SwapParams{zeroForOne, amountSpecified (= -amountIn for exact-in), sqrtPriceLimitX96}` |
| any aggregator / Curve / Balancer / custom pool | its own `swapExact…` entry | adapter-specific | same interface; deferred until a caller needs one |

**UniV4 specifics the adapter must get right** (verified against the v4-core
source, 2026-12-30):

- **PoolManager addresses are per chain** (the deployments table, 2026-12-30):
  Ethereum 1 `0x000000000004444c5dc75cB358380D2e3dE08A90`; Optimism 10
  `0x9a13f98Cb987694C9F086b1F5eB990EeA8264Ec3`; Base 8453
  `0x498581fF718922c3f8e6A244956aF099B2652b2b`; Arbitrum 42161
  `0x360E68faCcca8cA495c1B759Fd9EEe466db9FB32`; Sepolia 11155111
  `0xE03A1074c86CFeDd5C142C4F04F1a1536e203543`; Base Sepolia 84532
  `0x05E73354cFDd6745C338b50BcFDfA3Aa6fA03408`. The adapter takes the address
  as a constructor arg per chain (the `deploy` chain table supplies it); the
  tests pin each address's code hash the way `canonical check` does.

- The PoolManager is **unlocked per call**: `unlock(data)` calls back
  `IUnlockCallback(msg.sender).unlockCallback(data)`; inside it the adapter
  calls `swap`, settles what it owes (`sync(currency)` then `settle()` after
  transferring the token in, or `settle{value: …}()` for native), and `take`s
  what it is owed to `to`. The callback lives on the **venue adapter**, not
  the router, so the router keeps its single-purpose surface.
- The `PoolKey` is **caller-supplied in `data`** (v4 has no factory enumeration
  of pools; a pool is a `bytes32` hash of `(currency0, currency1, fee,
  tickSpacing, hooks)`). The adapter does not search for a pool.
- `hooks` is part of the key and runs arbitrary code during the swap. The
  router holds only the current running amount at that moment, and the
  balance-delta checks catch a short delivery (a hook that takes the amount
  fails the step). The caller chose the `PoolKey` — the same trust rule as any
  venue.
- Native ETH pools use `address(0)` as the currency; the adapter passes
  `msg.value` through when the input is native and pays native out of `take`.
- v4 quotes are **off-chain by design** (the V4Quoter reverts to return its
  result and must not be called on-chain); the on-chain `minOut` the caller
  signs is the binding protection.

### 2.7 Quoting (R-6)

`quotePath(Step[])` is a `view` that replays the same `Step[]` the executor
would run and computes `amountOut` by chaining `previewUnwrap` / `previewWrap`
and each venue's `quote`. **Rounding is the executor's**: share wrappers floor on
redeem (`previewRedeem`), so the quote is the value the executor will actually
measure. Where a venue has no view quote (v4, intent venues), the venue's
`quote` returns 0 and the caller supplies its `minOut` from an off-chain quoter —
the plan states that plainly rather than pretending an on-chain quote exists.

### 2.8 Off-chain composition (the existing route layer)

`eth/contract-api/src/core/route.ts` already builds GKE1 flows with `univ2` /
`univ3` legs and `composeRoute`. The plan does not replace it: an off-chain
route can add wrapper legs to the same flow (an `unwrap` call step, a swap step,
a `wrap` step), or — once `eth/swap` exists — a single `call` to the router.
The on-chain router is the atomic, trust-minimised executor; the TS route is the
reviewable plan the user signs. v4 quote fetch belongs here (callStatic against
the V4Quoter) and feeds the corresponding plan's `minOut`.

---

## 3. Per-repo dispositions

| repo | change |
| --- | --- |
| `eth/swap` (new, `mythdao-gh/swap`) | `IWrapperAdapter`, `ISwapVenue`, `ISwapRouter`/`Step`, `WrapperRegistry` (discovery only), `InnerSwapRouter`, adapters `Erc20WrapperAdapter` / `WethAdapter` / `Erc4626Adapter` / `ScShareAdapter`, venues `UniswapV2Venue` / `UniswapV3Venue` / `UniswapV4Venue`, `SPEC-wrapper-swaps.md`, conformance suite |
| `eth/fakeable` | **no change** (its `underlying()`/`wrap`/`unwrap` are already the generic shape) |
| `eth/sc` | **no change**; `ScShareAdapter` reads `Token`/`ModularTokenCore`'s existing `deposit`/`widthdraw` and share math; `UniswapFeeRelay` stays a `IFeeRelay` |
| `eth/markets` | **no change**; `OutcomeToken` is explicitly not a wrapper-path candidate (its wrap/unwrap revert; `Event.deposit`/`redeem` is a market action) |
| `eth/auth` | **no change** — the permit/EIP-3009 path uses its existing `AuthToken` surface |
| `eth/contract-api` | later: a `wrapperLegs` helper next to `swapLeg()` in `route.ts` + the off-chain v4 quote (`callStatic` on the V4Quoter) (optional; the router call is already a single `call` step) |
| `websites` | optional: a swap page on the `contracts` mini-frontends using the router (quotes via the read harness) |

---

## 4. Non-goals

- No new liquidity pools, no AMM math, no liquidity provision — the system uses
  **whatever venues exist**.
- No change to any wrapper's ABI (adapters are external).
- No custody between calls: the router holds no balances and has no owner.
- No automatic routing: no `swapAuto`, no venue selection, no registry-driven
  execution. The caller names the path.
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
| S-1 | **the seam + conformance** — `IWrapperAdapter`, `ISwapVenue`, `ISwapRouter`/`Step`, `WrapperRegistry`, `SPEC-wrapper-swaps.md`, `MockWrapper` + `MockVenue`, the conformance suite | forge tests: a generic `underlying()`+`wrap`/`unwrap` wrapper is claimed and round-trips; `preview*` matches what the executor measures; unknown token → `innerOf == 0`; a cycle reverts (`WrapperCycle`), a long chain (e.g. 6 layers) walks to its base with no cap; a registered wrapper advertises an adapter; the executor never reads the registry |
| S-2 | **the executor** — `InnerSwapRouter` runs `Step[]` (UNWRAP, WRAP, VENUE), balance-delta at every step, exact-and-reset approvals, no residue, floors, deadline, `nonReentrant`; `WethAdapter` + `Erc20WrapperAdapter` + `UniswapV2Venue`; native ETH entry/payout | forge tests: `wrapper(WETH) → wrapper(DAI)` through the ETH/DAI venue (mock; then a mainnet fork): `unwrap → swap → wrap`, atomic; `tokenIn = address(0)` with `msg.value` works and pays native out; a failing leg reverts the whole route; fee-on-transfer inner is measured not trusted; under-`minOut` reverts at the leg; no dust left; a non-compliant ERC-20 (returns nothing) works |
| S-3 | **multi-wrapper + nested paths + quote** — per-layer steps for `W3(W2(W1(base)))`, `INNER_SWAP` recursion, same-anchor no-venue path, multi-hop venue path, `quotePath` view | forge tests: a 3-layer wrapper chain swaps with one step per layer; same-anchor `W1 → W2` needs no venue; a multi-hop route runs each hop as its own step; an `INNER_SWAP` sub-path executes; quote rounding equals the executed amount for a share wrapper (`previewRedeem`) |
| S-4 | **current wrappers** — `Erc4626Adapter`, `ScShareAdapter` (named inner, share-math + fee preview), the `OutcomeToken` exclusion | forge tests: an ERC-4626 vault share swaps to a base via `asset()`; `sc.Token` share redeems to a named asset at `fromThis` and the fee is in the quote; the basket is never auto-claimed (`innerOf` only with the named inner); `OutcomeToken` is not claimed; `FakeableERC20` real-only redeem leaves `fake` untouched |
| S-5 | **venues + deploy** — `UniswapV3Venue`, **`UniswapV4Venue`** (PoolManager `unlock`/`unlockCallback`, `sync`/`settle`/`take`, `PoolKey` in `data`, native currency, per-chain PoolManager address), optional `permit`/EIP-3009 entry, `deploy` plan (canonical singleton router on the six chains, CreateX permissionless salt; venue adapters per chain) | fork tests against real mainnet WETH/USDC/DAI pools on v2, v3 and v4; a v4 swap with a native-ETH pool; a v4 step with `minOut` enforced; `deploy check` on the six chains; the router has no owner and no upgrade surface |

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

- **Registry is discovery only.** The executor never reads it; a captured or
  stale registry can only mislead an off-chain planner, and the caller constructs
  the `Step[]` (and its `minOut`) explicitly. Nothing to capture.
- **Malicious wrappers.** A wrapper can lie about `underlying()` or its preview
  — the executor measures deltas, so the failure mode is a revert or an amount
  the caller's `minOut` rejects, never a hidden loss. What an adapter cannot
  defend against is a wrapper that is *itself* the attacker's contract (as with
  any ERC-20); the mitigation is the caller choosing the wrapper they trust.
- **A long chain or deep nesting has no cap** (user decision). Gas is the bound:
  a route that runs out of gas reverts the whole transaction, so the failure is
  atomic but costs the gas. The path is caller-supplied, so the caller sizes it;
  the README documents the practical depth.
- **Rebasing / fee-on-transfer inners** — covered by balance-delta; share
  wrappers with a fee (`sc`'s `margin`) are quoted minus the fee.
- **Rounding** — share wrappers floor; a round-trip `wrap → unwrap` can lose
  dust. The quote is computed with the executor's rounding and the per-leg
  `minOut` absorbs the dust; a "zero out" round-trip reverts.
- **Non-standard ERC-20s** (no return value, `USDT`-style) — `SafeERC20`.
- **v4 hooks are part of the caller's trust boundary.** A pool's hooks run
  arbitrary code inside the unlock callback; the router holds only the running
  amount then and the delta checks catch a short delivery. The caller supplies
  the `PoolKey`, so the hooks address is a caller choice — the adapter does not
  filter pools, and does not pretend to.
- **v4 has no on-chain view quote** (the V4Quoter reverts to compute). The
  `UniswapV4Venue.quote` returns 0; quotes come from an off-chain quoter/SDK and
  the caller's `minOut` is the binding protection. Any UI must show that plainly.
- **Reentrancy through a wrapper** (ERC-777 / callback-bearing inner) — the
  router holds no state across calls; `nonReentrant` and delta checks are the
  guard. An `INNER_SWAP` step and a v4 `unlockCallback` share the same guard on
  the router (the callback is on the venue adapter; the router's entering call
  is guarded).
- **Remaining open items for review:** (a) the venue adapter list beyond
  v2/v3/v4 (aggregators, Curve, Balancer) — deferred until a caller needs them;
  (b) whether `quotePath` should also accept the `minOut`-less form for venues
  that cannot quote (the plan says quote returns 0 and the caller supplies
  `minOut`); (c) the exact `ScShareAdapter` registration shape (one adapter per
  (wrapper, inner) pair, registered by the caller who knows the basket).


---

## 8. Implementation log

- **S-1 (seam) ✅** — `mythdao-gh/swap` @ `778fa86`: `IWrapperAdapter`, `ISwapVenue`,
  `ISwapRouter`/`Step`/`StepKind`, `WrapperRegistry` (advisory), `SafeMove`, `CodeScan`.
  Tests: generic wrapper claimed + round-trips; unknown token not claimed; anchor walk
  same-chain and a 6-layer chain (no cap); cycle reverts `WrapperCycle`; registry
  advertises but `innerOf` refuses a liar.
- **S-2 (executor) ✅** — `InnerSwapRouter`/`SwapRouter`: explicit `Step[]` only; balance
  delta measured every step; exact approvals reset; no residue; native entry/payout;
  `minOut` per leg + route; deadline; `nonReentrant`; `WethAdapter` + `Erc20WrapperAdapter`
  (style 0 FakeableERC20, style 1 OZ `depositFor`/`withdrawTo`) + `MockVenue`.
  Tests: `wrapper(WETH)→wrapper(DAI)` through a venue; native in (wrap leg) and native
  out (unwrap leg); failing leg reverts the whole route; fee-on-transfer inner measured
  (1.8 then 1.62 of 2); under-`minOut` per leg and route; deadline; non-standard ERC-20
  (no return value); empty path; native value mismatch.
- **S-3 (multi-wrapper / nesting / quote) ✅** — one WRAP/UNWRAP step per layer for a
  `W3(W2(W1(base)))` chain; same-anchor two-step path with no venue; `INNER_SWAP` nested
  path (shape-mismatch reverts); `quotePath` equals the executed amount.
- **S-4 (current wrappers) ✅** — `Erc4626Adapter` (rate 2:1 shares ↔ base, `previewRedeem`
  rounding); `ShareWrapperAdapter` named-inner `sc`-style basket (claim is per (wrapper,
  inner) pair, never auto-claimed; deposit fee in `previewWrap`); `OutcomeToken`-shaped
  wrapper fails closed (wrap reverts → route reverts, nothing moves).
- **S-5 (venues) ✅** — `UniswapV2Venue` (`getAmountsOut` quote, path data),
  `UniswapV3Venue` (`exactInputSingle`, no on-chain view quote → `quote` 0),
  `UniswapV4Venue` (PoolManager `unlock`/`unlockCallback`/`swap`, `sync`+`settle`/`take`,
  native `address(0)` currency, `PoolKey` in data, `minOut` enforced, callback caller
  check). Mock PoolManager reproduces the v4 flash-accounting delta convention; tests
  cover native pool and token→token. Canonical PoolManager addresses per chain are in
  `spec/SPEC-wrapper-swaps.md` §6.
- **Not done yet (follow-ups, not blockers):** the canonical singleton router deployment
  across the six chains (`deploy` plan entry + CreateX permissionless salt) and fork
  tests against the live WETH/USDC/DAI pools on v2/v3/v4; the optional `permit`/EIP-3009
  entry; the `contract-api` `wrapperLegs` helper and the `websites` swap page.

---

## 9. Review notes

- The generic adapter's `claims` is a **bytecode-selector heuristic** (it cannot tell a
  real wrapper from a reverting stub such as `OutcomeToken`). The plan's guarantee is
  fail-closed at execution (the whole route reverts), not perfect discovery: a caller
  names its adapter, so discovery is a convenience only.
- `wrap` in `Erc20WrapperAdapter` wraps **what actually arrived** after the pull, so a
  fee-on-transfer inner is handled exactly (measured twice: once at the pull into the
  adapter, once at the router's step delta).
- v4's `quote` honestly returns 0: the V4Quoter computes by reverting and is not a view.
  `minOut` from an off-chain quoter is the binding protection; the executor measures the
  delivered balance delta regardless.
- `WrapperRegistry` is advisory by construction (the executor has no reference to it).
