# PLAN: frames (EIP-8141) as a pluggable module for all smart accounts

Status: **plan** · 2026-12-26 · research done, nothing built yet

Research question: make EIP-8141 frame transactions a **pluggable module** for
every smart account in the stack, and **share the common components as
delegatecall targets** — across the link.

## 0. What the research found (normative, pinned)

Primary source: `ethereum/EIPs` master `EIPS/eip-8141.md` (draft, created
2026-01-29, **scheduled for Hegotá / SFI**; 174,606 bytes fetched 2026-12-26),
plus `ERC-8286` "Modular Accounts for Frame Transactions" (CFI-adjacent
extension of ERC-7579). Status: not on a public network; devnets running
(`hegota-devnet-0/1`, bogota EL, spec tests `tests-hegota-devnet@v1.0.0`).

### 0.1 The transaction type

`FRAME_TX_TYPE = 0x06`, an EIP-2718 type:

```
[chain_id, nonce_keys, nonce, sender, frames, fees, blob_versioned_hashes]
frames = [[mode, flags, target, limits, value, data], ...]
limits = [execution, state]                       (EIP-8037 two-dimensional gas)
fees   = [max_fee, max_priority_fee_per_gas]
```

Constants that matter: `ENTRY_POINT = 0xaa` (the caller identity for DEFAULT/
VERIFY/PROOF frames — **not** an authorization, see §0.4), `MAX_FRAMES = 64`,
`FRAME_TX_INTRINSIC_COST = 9000`, `FRAME_TX_PER_FRAME_COST = 475`,
`PROOF_FLOOR_GAS_PER_BYTE = 48`, `DEFAULT_ACCOUNT = 0x8141`,
`KEY_SLOT = 0x4cf110af…95c500`.

### 0.2 Modes and flags

| mode | name | summary |
|---|---|---|
| 0 | `DEFAULT` | execute frame as `ENTRY_POINT`; also the deploy-frame mode |
| 1 | `VERIFY` | transaction validation; runs as `STATICCALL`; revert invalidates the tx |
| 2 | `SENDER` | execute as `tx.sender`; needs `sender_approved` from APPROVE |
| 3 | `PROOF` | prove a claim with the verifier at `target`; before all other frames |

Flags bit 0-1 = approval scope mask (`0x1` PAYMENT, `0x2` EXECUTION),
bit 2 = `ATOMIC_BATCH_FLAG` (`0x4`), bit 6 = `ELIDED_FLAG` (`0x40`, invalid
when set in a real tx).

### 0.3 The five new instructions

| op | name | effect |
|---|---|---|
| `0xaa` | `APPROVE(offset, length, scope)` | exit the **current** call frame successfully and set tx-scoped `sender_approved` / `payer` |
| `0xb0` | `TXPARAM(param)` → word | tx introspection: type, nonce, sender, fees, blob count, frame count, **current frame index (0x0A)**, state-gas-left (0x0B) |
| `0xb1` | `FRAMEDATALOAD(frameIndex, offset)` | a frame's `data` word |
| `0xb2` | `FRAMEDATACOPY(frameIndex, memOffset, dataOffset, length)` | copy a frame's `data` |
| `0xb3` | `FRAMEPARAM(frameIndex, param)` | `0x00` resolved_target, `0x01` execution gas limit, `0x02` mode, `0x03` flags, `0x04` data length, `0x05` status (completed only), `0x06` allowed scope, `0x07` atomic batch, `0x08` value, `0x09` state gas limit, `0x0A/0x0B` gas used |
| `0xb4` | `HASCLAIM(verifier, offset, length)` | does a proof frame prove this claim |

Two hard constraints from the spec:

- **Only a frame's resolved target (or code it DELEGATECALLs into) may call
  `APPROVE`** (it checks `ADDRESS == resolved_target`, `scope ⊆ flags & 0x3`,
  and reverts otherwise). A module reached by `STATICCALL` *cannot* approve —
  the account must be the caller of `APPROVE`.
- `APPROVE` is **transaction-scoped and one-shot**: after
  `APPROVE_EXECUTION`, every later `SENDER` frame runs with
  `caller = tx.sender`, unchecked. All execution policy must be enforced at
  validation time (the validator inspects the SENDER frames via the
  introspection opcodes).

`VERIFY` frames run under `STATICCALL`, so they cannot write storage — which
is why "key rotation per signature" (WOTS+C) has no home in a plain VERIFY
frame and needs the `PROOF`+`SENDER` split or the default-code `set-key`
operation (§0.5).

### 0.4 The security rules that shape any design

- `msg.sender == ENTRY_POINT` (`0xaa`) is **not** authorization: any DEFAULT
  frame can call any contract with that caller and no prior approval. An
  account MUST check its own VERIFY frame mode/status (`FRAMEPARAM`) before
  approving.
- A `DEFAULT` frame calling `execute` with `caller = ENTRY_POINT` is an
  unauthenticated path unless the account authenticates the call itself.
- Validator selection should be bound to the signed tx (e.g. derive the
  validator from `nonce_keys[0]`, EIP-8250) since the raw signature bytes are
  not readable from the EVM.
- `PROOF` frames always execute first, in a pure context (no state reads, no
  `CALL/DELEGATECALL`, no `SLOAD`, no `APPROVE`/`TXPARAM`). A proof frame's
  claim is `k(1) ‖ m(1) ‖ key(k) ‖ msg(m)`, `32 ≤ k,m ≤ 64`, and a `msg` of
  exactly 32 or 40 zero bytes stands for the signature hash. Protocol
  verifiers: `SECP256K1_VERIFIER = 0x81a1` (3000 gas, `v‖r‖s`, low-s) and
  `LEANSPHINCS_VERIFIER = 0x81a3` (23500 gas, 40-byte key, 6772-byte sig).
- The public mempool admits only txs whose validation prefix is: zero or more
  PROOF frames → optional expiry verifier → optional deploy frame →
  one VERIFY frame with `flags == 0x3` targeting `tx.sender`, with
  `Σ limits.execution ≤ 100,000` and `Σ limits.state ≤ 500,000`.
- `VERIFY`-frame static restrictions for mempool: no storage reads outside
  `tx.sender`, no `BALANCE/EXTCODE*`, no block/tx env opcodes
  (`GASPRICE/TIMESTAMP/NUMBER/…`), only `STATICCALL` to pure-context
  precompiles, no `GAS` except before such a `STATICCALL`.

### 0.5 The default code is already a smart-account-VM

The protocol's *default code* (for code-less accounts, or accounts carrying the
ECDSA-disabled delegation indicator `0xef0101 ‖ DEFAULT_ACCOUNT`) implements a
keyed account: it stores `verifier(20) ‖ k(1) ‖ key(k)` at `KEY_SLOT`, proves
the key with a PROOF frame, and its SENDER frames support `set-key`
(`0x01`), `set-delegate` (`0x00`), and `vouch` (`0x02`) operations. That is a
*built-in* minimal account: PQ-ready, key-rotating, no bundler.

### 0.6 ERC-8286 — the modular-account standard for frames

ERC-8286 extends **ERC-7579** unchanged (module types, `onInstall/onUninstall/
isModuleType`, install/uninstall, `accountId`, `supportsModule`,
`supportsExecutionMode`) and adds only:

- **module type `11` = frame validator**, with
  `validateFrame(bytes data) external view returns (uint8 approvalMode)`
  (returns the EIP-8141 `APPROVE` scope; must read context via introspection,
  not arguments; must not modify state; `0x0` on failure; the account masks
  the result with `allowedScope`).
- `IERC8286FrameAccount`: `verify(bytes data) returns (uint8 approvalMode)`,
  `supportsApprovalMode(uint8)`, `executionRoute() returns (uint8)`
  (`0x00` protocol-dispatched, `0x01` contract-dispatched).
- Account/vendor checks before approving: mask to `allowedScope`; if the
  execution bit is set, every presented `SENDER`-frame execution mode
  (`callType 0x02/0x03`, `execType 0x00/0x01`) must be in
  `supportsExecutionMode`, and in contract-dispatched mode every SENDER frame
  must resolve to the account itself; otherwise clear the execution bit.
- If the resulting mode is `APPROVE_NONE`, do not call `APPROVE` (the frame
  reverts → the tx is invalid).

### 0.7 Tooling reality on this machine (measured 2026-12-26)

- **Stock Foundry 1.8.3 (this machine) has no EIP-8141**: `forge test` on an
  `0xaa` opcode call fails the call with out-of-gas (the unknown opcode halts
  and consumes all gas — measured), `--hardfork` offers up to `amsterdam` and
  no frame-tx type. Solidity (`solc 0.8.37`) **rejects** `verbatim` in
  assembly (compiler error 4619), so the opcodes cannot even be embedded in
  Solidity today.
- **Pure Yul** *does* compile `verbatim_3i_0o(hex"aa", …)` and emits the raw
  byte (verified: deployed runtime `5f35805f5faa50`); that is the escape hatch
  for emitting 0xaa/0xb0–0xb9 before solc gains builtins.
- The community fork **FrameTx-toolkit** (leekt/FrameTx-toolkit) provides a
  patched revm/Foundry/solc (`--enable-frame-transactions` on anvil,
  `setFrameTx`/`clearFrameTx` cheatcodes, `evm_version = "@future"`), 311
  frame-account tests across 16 suites. It is the only practical way to
  execute frame txs locally today. **Not installed here** (disk: keep it out
  of the repo; optional dev dependency).

## 1. The design

Three layers, so that a validator works for every account and the common code
lives once.

```
   ┌───────────────────────────────────────────────────────────────┐
   │  account (any: WotsCAccount, sphinc Wallet, 7702 delegate,   │
   │           keyed default-code account, a Safe-shaped account)  │
   │                                                               │
   │  frames path:                                                 │
   │    VERIFY frame → account.verify(data)                        │
   │       └─ STATICCALL → frame-validator module (type 11)        │
   │            returns approvalMode (0..3)                        │
   │       └─ account masks + policy-checks → APPROVE(scope)       │
   │    SENDER frames → (contract route) account.execute(...)      │
   │                 → (protocol route) direct calls               │
   └───────────────────────────────────────────────────────────────┘
              │ DELEGATECALL (shared, once, immutable)
              ▼
   ┌───────────────────────────────────────────────────────────────┐
   │  shared frame library (the delegatecall target)               │
   │    FrameAccountLib.verify(...)      the ERC-8286 flow          │
   │    FrameIntrospection.sol           TXPARAM/FRAMEPARAM readers │
   │    FrameApprove.sol                 the APPROVE emitter (Yul)  │
   │    FrameModes.sol                   execution-mode table       │
   │    FrameValidatorBase.sol           IERC7579Module + type 11   │
   └───────────────────────────────────────────────────────────────┘
              ▲ plugged in as a module (STATICCALL, stateless)
   ┌───────────────────────────────────────────────────────────────┐
   │  validator modules (type 11), one per signature scheme:       │
   │    WotsCFrameValidator       (our rotating WOTS+C)            │
   │    EcdsaFrameValidator       (SECP256K1 protocol verifier)    │
   │    Erc1271FrameValidator     (any contract signer)            │
   │    MultisigFrameValidator    (threshold over claims)          │
   │    PasskeyFrameValidator     (P256)                           │
   └───────────────────────────────────────────────────────────────┘
```

### 1.1 The pluggable seam (the module interface)

The Erc-7579 `IERC7579Module` + `IFrameValidator` (ERC-8286 type **11**) is
the plug. One module per signature scheme. Every account implements the same
three-method adapter (`verify`, `supportsApprovalMode`, `executionRoute`) and
the same `supportsExecutionMode`.

- A **validator** returns a `uint8 approvalMode`; it never approves itself.
- The **account** is the only caller of `APPROVE` (a delegatecall into the
  shared library, or a small in-account stub).
- Protocol-dispatched (`0x00`) accounts keep only a validator; they have no
  `execute`. Contract-dispatched (`0x01`) accounts reuse ERC-7579 `execute`.

### 1.2 The shared delegatecall target (the "common components")

Everything an account needs to implement the ERC-8286 flow without
re-implementing it is **one immutable, stateless library contract**, and
accounts **delegatecall** into it from inside their VERIFY frame:

- `FrameAccountLib` (the delegatecall target) does, under the account's own
  `ADDRESS` (so its `APPROVE` passes the `ADDRESS == resolved_target` check):
  1. reads `frameIndex = TXPARAM(CURRENT_FRAME_INDEX)` and
     `allowedScope = FRAMEPARAM(frameIndex, ALLOWED_SCOPE)`;
  2. calls the selected module via `STATICCALL` → `approvalMode`;
  3. masks `approvalMode &= allowedScope`;
  4. if the execution bit is set, checks the SENDER-frame modes against
     `supportsExecutionMode` and the execution route (protocol vs contract:
     every SENDER frame must resolve to the account for the contract route);
     clears the execution bit on any mismatch;
  5. if the result is `NONE`, reverts; else executes the `APPROVE` opcode once
     with the result.
- The account's `verify(bytes data)` is then a ~20-line delegatecall into
  `FrameAccountLib`, plus its ERC-7579 module-install surface.
- The shared **introspection**, **mode table**, and **validator base** are
  separate pure libraries (compile-time inlined or delegatecall-able) so a
  module author does not re-derive the `TXPARAM`/`FRAMEPARAM` constants.

Why delegatecall **shared** rather than each account vendoring the logic:
one audited copy of the approve/mask/route logic; an account can be as small
as a diamond proxy that delegatecalls the library; a new account kind (Safe,
sphinc `Wallet`, a 7702 delegate, the default-code account) only adds an
adapter, not a fork of the flow. It also matches the "compartments" rule in
`~/AGENTS.md`: the library is a single breakaway unit with a spec and test
vectors, not a copy in each account.

### 1.3 Cross-account reuse, in the existing stack

| account today | frame role |
|---|---|
| `eth/utils/wots/…/WotsCAccount` (ERC-4337 + 1271, rotating key) | implements `IERC8286FrameAccount`; `WotsCFrameValidator` is its type-11 validator; the key rotation becomes a PROOF frame (claim = the validator) + a SENDER frame that commits the next key, instead of storage write in a VERIFY frame |
| `eth/sphinc-wallet/…/Wallet` (OZ Account + ERC-7821 + SLH-DSA) | same adapter; `SphincsFrameValidator` (SLH-DSA verify) |
| a keyed default-code account (`0xef0101 ‖ 0x8141`) | already a protocol-native account; the shared library's `verify` is what a code-bearing delegate replaces |
| ERC-7702 designee | its code is the account; the same library delegatecall |

The address of the shared library is a single immutable constant per chain
(read from a registry, or baked into each account's `initialize`).

### 1.4 What "across the link" means for this

The link has two meanings in this codebase; the plan covers both:

1. **The dependency-cycle link** (`WotsCLinkable`, `eth/utils/wots`): a
   contract's counterpart is fixed by a one-time signature at construction.
   The shared frame library is published the same way — one canonical
   deployment, its address recorded by a `WotsCRegistry`-style pinned
   `(id → address)` entry signed once, so every account on every chain can
   bind to the same audited library without trusting a mutable registry.
   A dependency cycle of account→module→library adds one `WotsCLinkable` edge
   per hop.
2. **The floret link** (`floret` host transport): the wallet-side module that
   builds frame transactions (signer → frames) is a floret module, alongside
   the existing `userop`/`safe`/`erc8009` `txtx` routes — a new
   `txtx` route kind `frames`.

### 1.5 Where the frame code goes

New package `eth/utils/frames/` (sibling of `wots/`, same `eth-utils` repo,
same plain+proxy permissionless factory pattern):

```text
eth/utils/frames/
  spec/SPEC-frames.md          normative: the module contract, the shared
                               library ABI, the opcode wrappers, test vectors
  src/FrameIntrospection.sol   TXPARAM/FRAMEPARAM/FRAMEDATALOAD wrappers (Yul)
  src/FrameApprove.sol         the APPROVE emitter (Yul)
  src/FrameModes.sol           SENDER-frame execution-mode table + checks
  src/FrameAccountLib.sol      the delegatecall target (approve/mask/route)
  src/IFrameAccount.sol        IERC8286FrameAccount + IFrameValidator
  src/FrameValidatorBase.sol   IERC7579Module + type 11 base
  src/validators/              WotsC, Ecdsa (protocol verifier), Erc1271,
                               Multisig, Passkey (P256)
  src/FrameAccount.sol         the reference account (plain + proxy forms)
  yul/                         the verbatim-bearing stubs, compiled by Yul
  test/                        forge tests (write-through fakes on stock revm;
                               real opcodes under the FrameTx-toolkit)
  vectors/                     shared vectors: mode table, mask/route cases
```

### 1.6 Testing strategy (the hard part)

Stock Foundry **cannot** execute `0xaa/0xb0–0xb9` (measured: an `0xaa` call
halts and burns the gas). So the plan is two tiers:

- **Tier 1 — stock foundry, always green**: put every opcode behind a thin
  `IFrameOps` seam (a tiny `FrameOps` precompile-shaped contract). Tests
  deploy a *mock* ops implementation (a contract that records `APPROVE` args,
  returns programmable `TXPARAM`/`FRAMEPARAM` values from storage), and the
  whole flow — mask, route check, mode table, validator selection, revert on
  NONE — runs **unmodified** against the mock. This is where the logic is
  proven; it needs no fork.
- **Tier 2 — real opcodes**: a `frames` foundry profile / CI job against the
  patched FrameTx-toolkit revm (`anvil --enable-frame-transactions`,
  `setFrameTx` cheatcodes, `evm_version = "@future"`), executing real type-0x06
  envelopes: PROOF frames (secp256k1 + WOTS+C via a contract verifier), a
  VERIFY frame calling `verify`, the SENDER frames with and without approval,
  an atomic batch, a skipped batch, a callback-path attempt. Pin the toolkit
  commit in a `VERSIONS.md` like `attest` pins its verifier.

The Yul stubs are compiled separately (pure Yul accepts `verbatim`;
Solidity does not) and embedded as `bytes` constants, so the Solidity build
never depends on solc's verbatim support.

## 2. Milestones

| id | milestone | deliverable | done when |
|---|---|---|---|
| F-0 | **normative spec** | `spec/SPEC-frames.md`: module interface, shared-library ABI, opcode wrapper semantics, the mode table, the mask/route/refuse rules, vectors | an implementer can reimplement the library from the spec alone (hydra-compartment property) |
| F-1 | **opcode layer** | `FrameIntrospection.sol`, `FrameApprove.sol` compiled from Yul stubs, embedded as bytes; `IFrameOps` seam + mock | tier-1 tests exercising every wrapper against the mock; every wrapper's Yul source round-trips through `solc --strict-assembly` |
| F-2 | **module interface** | `IFrameAccount`/`IFrameValidator` + `FrameValidatorBase` (ERC-7579 type 11) | a trivial "always approve-none" validator and a "always approve-payment" validator install and uninstall through ERC-7579 lifecycle on the reference account |
| F-3 | **shared library** | `FrameAccountLib` delegatecall target: read frame index + allowed scope, STATICCALL the validator, mask, route+mode check, APPROVE | tier-1 tests: mask, unsupported mode → execution bit cleared, contract-route cross-target → cleared, NONE → revert; one delegatecall, one APPROVE |
| F-4 | **reference account** | `FrameAccount` (plain + ERC-1967 proxy), ERC-8286 adapter, permissionless initialize | the full flow passes against the mock, and `supports*` answers per ERC-8286 |
| F-5 | **validators** | WotsC (rotating, WotsCAccount's successor), Ecdsa (SECP256K1 protocol verifier claim), Erc1271, Multisig, Passkey | each has vectors and a tier-1 accept/refuse pair; WotsC validator proves a claim + pins the next key in a SENDER frame |
| F-6 | **tier-2 real execution** | FrameTx-toolkit pinned; type-0x06 envelope builder (Yul-free, in JS); the real-opcode suite | a real type-0x06 tx: PROOF + VERIFY(verify) + SENDER accepted; wrong signature refused; VERIFY revert invalidates; DEFAULT-frame caller cannot approve |
| F-7 | **link integration** | registry-pinned shared library address (WotsCRegistry), floret `txtx` route kind `frames`, floret module builder | end-to-end: floret builds a frame tx, the account validates it, the shared library is the same address on both sides of the link |
| F-8 | **the account graph** | `WotsCAccount`, sphinc `Wallet`, a 7702 delegate, and the default-code keyed account all share one library | a single test matrix drives the same vector set against every account kind |

Order: F-0 → F-1 → F-2 → F-3 → F-4 → F-5 → F-6 → F-7 → F-8. F-0 and F-1
are the only ones that must be perfect before code depends on them.

## 3. Risks and open questions

- **The spec is a moving draft.** `fees` changed shape in December, the
  signature hash went 32→40-byte SHAKE256, `ELIDED_FLAG` and `SIGDATACOPY`
  are new, `DEFAULT_ACCOUNT`/verifier addresses are provisional devnet
  assignments. Every constant the package hardcodes must be cited to a pinned
  EIP revision in the spec, and a drift check (like `attest`'s vectors) should
  fail the build when the upstream changes.
- **Mempool vs. validity.** The public-mempool rules (only protocol verifiers,
  only `0x3` VERIFY, `MAX_VERIFY_GAS = 100,000`) mean a contract-verifier
  account (WOTS+C, SLH-DSA, ERC-1271) may not be publicly relayable as-is
  after the Dec-2026 cut. Design so that the module is valid per the
  consensus rules first, and treat "public pool admission" as a separate,
  policy-driven toggle; do not assume a bundler is the only off-ramp.
- **VERIFY frames are static.** The rotating-key WOTS+C flow cannot rotate
  inside VERIFY; it must rotate in a SENDER frame (or the claim mechanism),
  which changes the WotsCAccount model. F-5 pins this down.
- **`msg.sender == ENTRY_POINT` is not auth** (§0.4). The library must never
  treat it as authorization; the account must check its VERIFY frame via
  `FRAMEPARAM` first, and `execute` must not be callable by caller identity
  alone.
- **Toolkit dependency.** Tier 2 needs a patched revm/Foundry/solc that is
  not upstream. Until solc emits the opcodes, the package ships Yul-compiled
  bytes; that is acceptable for a compartment, but it means the Solidity test
  build and the real-opcode test build are different toolchains.
- **Who pays.** `APPROVE_PAYMENT` sets `payer`; sponsorship is a VERIFY-frame
  decision. Keep the payment policy a separate module (a paymaster-style
  validator) rather than baking it into the account.
- **Open:** should the shared library be an ERC-1967 implementation (upgrade
  by proxy) or an immutable deployment with a registry pointer? The plan
  leans **immutable + registry pointer** (matches `WotsCRegistry`), with the
  account's own proxy controlling its own adapter.

## 4. Non-goals

- Not implementing the default code (protocol-owned) — only *using* it / its
  claim format.
- Not building a bundler or a relayer. Frame txs are self-submitted or
  relayed by a sponsor's VERIFY frame; the package only builds them.
- Not a new module system: ERC-7579 + ERC-8286 type 11 are the module
  surface; nothing here redefines install/uninstall.
