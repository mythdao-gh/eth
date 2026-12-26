# PLAN: frames (EIP-8141) as a pluggable module for all smart accounts

Status: **tier 1 implemented** · 2026-12-26 — package at `eth/utils/account`
(`A-0` spec, `A-1` shell+slot, `A-2` 4337 backend, `A-3` components, `A-4`
ERC-7710 delegation, `A-5` frames backend on the `IFrameOps` mock, `A-6`
validators, `A-7` backend switch; 34 forge tests on stock Foundry). Tier 2
(real `0xaa`/`0xb0` opcodes) needs a frame-tx-capable EVM; the Yul intrinsics
template is at `eth/utils/account/yul/FrameOps.yul`.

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

The account is a **thin, user-mutable shell around pluggable parts**: one
backend slot (Frames or ERC-4337, switchable by the user), plus a set of
ERC-7579 modules and shared libraries for the components every account needs
(validation, execution, delegation, hooks, payment). Nothing is forked per
account kind.

```
                     ┌──────────────────────────────────────────────┐
                     │  Account  (thin, plain + ERC-1967 proxy)     │
                     │   entrypoints are stable selectors:          │
                     │     verify(bytes)            (frames)        │
                     │     validateUserOp(...)      (4337)          │
                     │     execute(...) executeFromExecutor(...)    │
                     │   no owner, no admin                         │
                     └──────────────────────┬───────────────────────┘
                                            │ DELEGATECALL into the
                                            │ user-mutable backend slot
                     ┌──────────────────────▼───────────────────────┐
                     │  validation backend (switchable)             │
                     │    FramesBackend   (EIP-8141 / ERC-8286)     │
                     │    Erc4337Backend  (ERC-4337 EntryPoint)     │
                     │    (future: EIP-7701, …)                     │
                     └───────┬──────────────────────┬───────────────┘
                             │ STATICCALL           │ DELEGATECALL
                     ┌───────▼────────┐    ┌────────▼──────────────────┐
                     │ modules        │    │ shared component libraries│
                     │  type 1/11     │    │  exec · delegation · hooks│
                     │  validators    │    │  nonce · introspection    │
                     │  type 2 exec   │    │  ops seam (IFrameOps)     │
                     │  type 6 fallback│   └───────────────────────────┘
                     │  type 4 hooks  │
                     └────────────────┘
```

### 1.1 The user-mutable backend slot (the delegatecall target)

One storage slot on the account holds an **implementation address**. Every
account entrypoint delegatecalls into it:

- `FramesBackend` implements the ERC-8286 flow: `verify(bytes)` reads the
  frame index and allowed scope by introspection (`TXPARAM`/`FRAMEPARAM`),
  STATICCALLs the selected type-11 validator, masks with the allowed scope,
  checks the SENDER-frame modes and the execution route, reverts on
  `APPROVE_NONE` and otherwise emits `APPROVE` once.
- `Erc4337Backend` implements ERC-4337: `validateUserOp` verifies the
  userOp signature through the same validator set and returns
  `validationData`; `execute` runs the operation through the shared
  execution library.
- Anything else later (EIP-7701 native AA, a next-spec frames version) is
  just another implementation contract.

Why a **mutable** slot, and not "one canonical delegatecall target":

- **Pre-release adoption.** EIP-8141 is a moving draft (fees, signature hash,
  opcodes changed in December). A user can switch the account's backend to a
  new `FramesBackend` revision the day it lands, or back to `Erc4337Backend`
  if the fork slips, with the same account address and state. No migration.
- **Stock-Foundry testability.** The whole account — modules, delegation,
  hooks, execution, ERC-7579 lifecycle — runs on stock Foundry through
  `Erc4337Backend`, and the `FramesBackend` logic runs through an
  `IFrameOps` seam (§1.7). The frames path only needs the patched EVM at the
  last mile (real `APPROVE`/`TXPARAM` execution), not to develop or test the
  account.
- **Same delegatecall semantics.** `DELEGATECALL` preserves `address(this)`,
  so both backends execute *as the account* — which is exactly what
  EIP-8141's `APPROVE` requires (`ADDRESS == resolved_target`) — and the swap
  costs one storage write.

**User-mutable, not owner-mutable.** The slot is written only by an
account-authorized action: in frames mode, a SENDER frame through `execute`
(which itself must have been approved by the current validator); in 4337
mode, a UserOperation validated by the EntryPoint. There is no owner and no
admin setter — the switch is an operation the account signs like any other.
The current backend can require a fresh validation for the switch (no
"switch on behalf of"), and a switch emitted as an event lets indexers
re-derive the account's behaviour.

The implementation address is chosen at `initialize` (permissionless,
validated by the initial signature) and recorded in an ERC-1967-style slot.
A registry (WotsCRegistry-style, §1.5) publishes the canonical backend
addresses so a user can point at an audited one; it is a pointer, never a
gate.

### 1.2 The modular component set (shared across all accounts)

Each component is its own small unit with a spec, an interface, and vectors —
a compartment in the `~/AGENTS.md` sense. An account composes them; a
different account kind only supplies an adapter.

| component | what it is | shared as | consumed by |
|---|---|---|---|
| **validation backend** | `FramesBackend` / `Erc4337Backend` (§1.1) | delegatecall slot | every account |
| **module system** | ERC-7579 install/uninstall/isModuleInstalled, module types 1 (validator), 2 (executor), 4 (hook), 6 (fallback), **11 (frame validator)** | `ModuleManager` library (delegatecall) | every account |
| **validators** | one per scheme: WotsC (rotating), Ecdsa (protocol verifier), Erc1271, Multisig, Passkey (P256), Sphincs (SLH-DSA) | type 1 + type 11 modules | frames + 4337 backends |
| **execution** | ERC-7579 `execute`/`executeFromExecutor`, execution modes, ERC-7821 | `ExecutionLib` (delegatecall) + account selectors | contract-dispatched accounts |
| **ERC-7710 delegation** | account side: grant/register/revoke a bounded delegation (today `sphinc-wallet/…/NativeDelegation`: capped native transfers, expiry, epoch revocation); manager side: redeem | `DelegationLib` (delegatecall) + a `DelegationRegistry`/manager | every account |
| **hooks** | ERC-7579 type 4 pre/post execution hooks | `HookManager` (permissioned delegatecall targets) | execution route |
| **payment** | who pays: `APPROVE_PAYMENT` / paymaster / sponsor | payment module + validator decision | frames + 4337 |
| **nonce / replay** | ERC-7201 nonce manager (4337 keyed nonces; frames `nonce_keys` via EIP-8250) | `NonceLib` (delegatecall) | both backends |
| **opcode seam** | `IFrameOps`: one address field per op family (`approve`, `txparam`, `frameparam`, `framedataload`); intrinsic = the Yul-compiled `0xaa`/`0xb0–0xb4`; mock = storage-backed test target | address slot on the backend (set at deploy; mutable in tests) | `FramesBackend`, validators |
| **introspection wrappers** | typed readers over `TXPARAM`/`FRAMEPARAM`/`FRAMEDATALOAD`/`HASCLAIM` | pure library | validators, backends |

Why modularize the rest as well: today each account re-implements pieces of
this (sphinc's `NativeDelegation` is an ERC-7710 manager glued into one
wallet, WotsCAccount has its own `execute`, both have their own signature
check). Pulling them into shared, spec'd components means a new account is a
thin shell + a backend choice + installed modules. The delegation component
is the clearest win: a bounded-grant manager/account pair that works for
every account kind, with the ERC-7710 surface (`redeemDelegations`) already
specified in `PLAN-wallet-delegation.md`.

### 1.3 The pluggable validator seam

ERC-8286's type **11** (`validateFrame(bytes) → uint8 approvalMode`) is the
frames plug; ERC-7579's type **1** (`validateUserOp`) is the 4337 plug. One
module implements both interfaces and serves both backends, so switching
backends does not re-install validators.

- A **validator** returns an approval mode; it never approves itself.
- The **account** (via the backend) is the only caller of `APPROVE`.
- Protocol-dispatched (`0x00`) accounts keep only a validator and no
  `execute`; contract-dispatched (`0x01`) accounts reuse `execute`.

### 1.4 Cross-account reuse, in the existing stack

| account today | backend today | frame role |
|---|---|---|
| `eth/utils/wots/…/WotsCAccount` (ERC-4337 + 1271, rotating key) | `Erc4337Backend` | switches to `FramesBackend`; the same `WotsCFrameValidator` is its type-11 module; rotation becomes a SENDER frame committing the next key (VERIFY is static) |
| `eth/sphinc-wallet/…/Wallet` (OZ Account + ERC-7821 + SLH-DSA) | `Erc4337Backend` + ERC-7821 | same adapter; `SphincsFrameValidator` (SLH-DSA); its `NativeDelegation` becomes the shared `DelegationLib` + manager |
| a keyed default-code account (`0xef0101 ‖ 0x8141`) | protocol default code | no backend slot (no code); the shared library's flow is what a code-bearing delegate replaces |
| ERC-7702 designee | its code is the account | the same shell; the delegation indicator points at the account implementation, the backend slot lives in the account's own storage |

### 1.5 What "across the link" means for this

1. **The dependency-cycle link** (`WotsCLinkable`, `eth/utils/wots`): a
   canonical deployment whose address is pinned once by a one-time signature
   in a `WotsCRegistry` entry, so every account on every chain binds the same
   audited backend/component addresses without trusting a mutable registry.
   A cycle of account→backend→module adds one edge per hop.
2. **The floret link** (`floret` host transport): the wallet-side builder
   that turns a request into either a UserOperation or a frame transaction is
   a floret module, alongside the existing `userop`/`safe`/`erc8009` `txtx`
   routes — a new `txtx` route kind `frames`, selected by the account's
   current backend.

### 1.6 Where the account code goes

New package `eth/utils/account/` (sibling of `wots/`, same `eth-utils` repo,
same plain+proxy permissionless factory pattern; `frames/` becomes a
subfolder for the frames-specific backend and ops):

```text
eth/utils/account/
  spec/SPEC-account.md            normative: the shell, the backend slot,
                                  the component interfaces, vectors
  src/Account.sol                 the thin shell (plain + proxy forms)
  src/backends/FramesBackend.sol  ERC-8286 flow (delegatecall target)
  src/backends/Erc4337Backend.sol ERC-4337 flow  (delegatecall target)
  src/components/ModuleManager.sol  ERC-7579 install/uninstall/types
  src/components/ExecutionLib.sol   execute/executeFromExecutor, modes
  src/components/HookManager.sol    type-4 pre/post hooks
  src/components/DelegationLib.sol  ERC-7710 grant/revoke (account side)
  src/components/NonceLib.sol       ERC-7201 nonce manager
  src/delegation/DelegationManager.sol  the ERC-7710 redeem side
  src/frame/FrameIntrospection.sol  TXPARAM/FRAMEPARAM wrappers (Yul)
  src/frame/FrameApprove.sol        the APPROVE emitter (Yul)
  src/frame/FrameModes.sol          the SENDER-frame mode table
  src/frame/IFrameOps.sol           the opcode seam (+ MockFrameOps)
  src/IAccount.sol                  the stable entrypoint selectors
  src/validators/                   WotsC, Ecdsa, Erc1271, Multisig,
                                    Passkey, Sphincs (type 1 + 11)
  src/AccountFactory.sol            permissionless deploys
  yul/                              verbatim-bearing stubs (compiled by Yul)
  spec/SPEC-components.md           one section per component
  test/                             tier-1 (stock forge) + tier-2 (toolkit)
  vectors/                          shared vectors: mode table, mask/route
```

### 1.7 Testing strategy (the hard part)

Stock Foundry **cannot** execute `0xaa/0xb0–0xb4` (measured: an `0xaa` call
halts and burns the gas), and stock solc rejects `verbatim` in Solidity
(pure Yul compiles it). So the plan runs everything on stock Foundry and
keeps the patched EVM for the last mile:

- **Tier 1 — stock Foundry, always green.** Every feature is exercised
  through `Erc4337Backend` (which is plain EVM) and through `FramesBackend`
  against `IFrameOps` mocks (a storage-backed target that records `APPROVE`
  args and returns programmable `TXPARAM`/`FRAMEPARAM` values). The entire
  flow — mask, route check, mode table, validator selection, revert on
  NONE, module lifecycle, delegation, hooks, execution — is proven
  **unmodified** here. This is where the logic lives; it needs no fork.
- **Tier 2 — real opcodes.** A `frames` foundry profile / CI job against the
  patched FrameTx-toolkit revm (`anvil --enable-frame-transactions`,
  `setFrameTx` cheatcodes, `evm_version = "@future"`), switching the same
  account's backend slot to the intrinsic `IFrameOps` (the Yul bytecode) and
  executing real type-0x06 envelopes: PROOF frames (secp256k1 + WOTS+C via a
  contract verifier), a VERIFY frame calling `verify`, SENDER frames with
  and without approval, an atomic batch, a skipped batch, a
  callback-path attempt. Pin the toolkit commit in a `VERSIONS.md` like
  `attest` pins its verifier.
- **Backend equivalence.** One vector set (approval mode, mask, route
  decision, refusal) is run against both backends; the frames result must
  equal the 4337 result for the same logical input. That is the guard that
  a backend switch cannot silently change authorization.

The Yul stubs are compiled separately and embedded as `bytes` constants, so
the Solidity build never depends on solc's verbatim support.

## 2. Milestones

| id | milestone | deliverable | done when |
|---|---|---|---|
| A-0 | **normative spec** | `spec/SPEC-account.md`: the shell + entrypoint selectors, the backend slot + switch rule, component interfaces, vectors; `spec/SPEC-components.md`: one section per component | an implementer can reimplement the shell + a backend from the spec alone (hydra-compartment property) |
| A-1 | **thin shell + backend slot** | `Account.sol` (plain + proxy, permissionless initialize), the ERC-1967 backend slot, `IAccount.sol`, `AccountFactory` | an account with the slot set to a dummy backend delegatecalls every entrypoint into it; the slot is only writable through an authorized account action (one test per entrypoint) |
| A-2 | **ERC-4337 backend** | `Erc4337Backend` (delegatecall target): `validateUserOp` through the validator set, `execute` through the execution lib, nonce/replay | stock Foundry: a real EntryPoint-shaped UserOp validates, executes and rejects a replay; the account's state (nonce, storage, funds) is the account's, not the backend's |
| A-3 | **component libraries** | `ModuleManager` (ERC-7579 install/uninstall/types 1/2/4/6/11), `ExecutionLib` (execute/executeFromExecutor + modes), `HookManager`, `NonceLib`, `DelegationLib` (account side) | each library is exercised through the shell on stock Foundry; a component swap (install/uninstall) changes behaviour without touching the shell |
| A-4 | **ERC-7710 delegation component** | `DelegationManager` (redeem side) + `DelegationLib` (grant/revoke), generalizing `sphinc-wallet/…/NativeDelegation` (cap, expiry, epoch revocation) | a grant registered through the shell is redeemed by a session account; over-cap, expired, wrong-caller and revoked grants revert; works against two different account kinds |
| A-5 | **opcode seam + frames backend** | `IFrameOps` + `MockFrameOps` + the Yul `FrameIntrospection`/`FrameApprove`, `FrameModes`, `FramesBackend` (delegatecall target) | on stock Foundry with the mock: mask, unsupported mode → execution bit cleared, contract-route cross-target → cleared, `APPROVE_NONE` → revert, one `APPROVE` emitted; Yul stubs compile via pure Yul and round-trip |
| A-6 | **validators** | WotsC (rotating), Ecdsa (protocol verifier claim), Erc1271, Multisig, Passkey (P256), Sphincs (SLH-DSA); each implements type 1 **and** type 11 | one module serves both backends: the same signature object validates a UserOp (4337) and a VERIFY frame (frames) on the same account |
| A-7 | **backend switch** | switching the slot between `Erc4337Backend` and `FramesBackend` as an account-authorized action | a single account switches both ways in one test: state, modules, delegation and funds survive; a switch attempted by a non-account caller reverts; the event indexes it |
| A-8 | **tier-2 real execution** | FrameTx-toolkit pinned (`VERSIONS.md`), type-0x06 envelope builder, real-opcode suite with `IFrameOps` = the Yul intrinsics | a real type-0x06 tx: PROOF + VERIFY(verify) + SENDER accepted; wrong signature refused; VERIFY revert invalidates; DEFAULT-frame caller cannot approve |
| A-9 | **link integration** | registry-pinned backend/component addresses (`WotsCRegistry`), floret `txtx` route kind `frames` selected by the account's current backend | end-to-end: floret builds a frame tx, the account validates it, the same canonical backend addresses are used on both sides of the link |

Order: A-0 → A-1 → A-2 → A-3 → A-4 → A-5 → A-6 → A-7 → A-8 → A-9.
A-0, A-1 and A-2 first — the shell and the 4337 backend are what make
everything else testable on stock Foundry.

## 3. Risks and open questions

- **The spec is a moving draft.** `fees` changed shape in December, the
  signature hash went 32→40-byte SHAKE256, `ELIDED_FLAG` and `SIGDATACOPY`
  are new, `DEFAULT_ACCOUNT`/verifier addresses are provisional devnet
  assignments. Every constant the package hardcodes must be cited to a pinned
  EIP revision in the spec, and a drift check (like `attest`'s vectors)
  should fail the build when the upstream changes. The mutable backend slot
  is the answer to the churn: a new `FramesBackend` is a new address, not a
  migrate.
- **A user-mutable backend is also a user-mutable attack surface.** The slot
  must be writable only through an account-authorized operation (validated
  by the *current* backend), never by a directly callable setter, and never
  by `msg.sender == ENTRY_POINT` alone. Both backends must reject a switch
  they did not validate. A slot write is one storage write — cheap and
  auditable — but it must be a first-class authenticated operation, not an
  admin function.
- **Backend equivalence is the correctness argument.** Frames and 4337
  authorize through different mechanisms (APPROVE scope vs validationData).
  The shared vector set (§1.7) is what keeps the two answers identical; any
  feature added to one backend must add a vector for the other.
- **Mempool vs. validity.** The public-mempool rules (only protocol
  verifiers, only `0x3` VERIFY, `MAX_VERIFY_GAS = 100,000`) mean a
  contract-verifier account (WOTS+C, SLH-DSA, ERC-1271) may not be publicly
  relayable as-is after the Dec-2026 cut. Design so the module is valid per
  the consensus rules first, and treat "public pool admission" as a separate,
  policy-driven toggle.
- **VERIFY frames are static.** The rotating-key WOTS+C flow cannot rotate
  inside VERIFY; it must rotate in a SENDER frame (or the claim mechanism).
  A-6 pins this down.
- **`msg.sender == ENTRY_POINT` is not auth** (§0.4). Neither backend may
  treat it as authorization; the frames backend must check the VERIFY frame
  via `FRAMEPARAM`, and `execute` must not be callable by caller identity
  alone.
- **Toolkit dependency.** Tier 2 needs a patched revm/Foundry/solc that is
  not upstream. Until solc emits the opcodes the package ships Yul-compiled
  bytes; the Solidity test build and the real-opcode test build are different
  toolchains. Tier 1 is the contract — if tier 2 is unavailable, the account
  still ships and tests through the 4337 backend.
- **Component boundaries.** Each shared component (module manager,
  execution, delegation, hooks, payment, nonce) is its own kind of artifact
  with its own storage namespace (ERC-7201) so a component can be added or
  replaced without colliding with another's slots. That namespace rule is
  part of the spec, not a convention.
- **Who pays.** `APPROVE_PAYMENT` sets `payer`; sponsorship is a VERIFY-frame
  decision. Keep the payment policy a separate module rather than baking it
  into the account.
- **Open:** should the backend slot point at immutable deployments named by
  a registry, or at an upgradeable implementation owned by the account? The
  plan leans **immutable addresses named by `WotsCRegistry`**, with the
  account's own proxy controlling only its own storage — the registry is a
  pointer, never a gate; a user is free to point at any address.

## 4. Non-goals

- Not implementing the default code (protocol-owned) — only *using* it / its
  claim format.
- Not building a bundler or a relayer. Frame txs are self-submitted or
  relayed by a sponsor's VERIFY frame; the package only builds them.
- Not a new module system: ERC-7579 + ERC-8286 type 11 are the module
  surface; nothing here redefines install/uninstall.
