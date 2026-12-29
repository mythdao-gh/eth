# PLAN: one canonical deployment per stateless third-party contract

Status: **READY, awaiting the broadcast — C-1 landed; C-2 build + rehearsal + precompute DONE; C-3 wired counterfactually in attest and mythos (address pinned, guards in place, check fails closed). The six-chain broadcast (a funded signer, ~848M gas) is the only open item and nothing waits on it.**

Open action for the user: the broadcast — 240 txs, ~848M gas across 1/8453/42161/11155111/84532/421614, from a funded signer. Everything else is ready and verified. Command:
`node src/canonical-deploy.js canonical-plan-5f6b89a.json --build "/Volumes/Large Files/ziren-build/canonical-profile-5f6b89a/build" --chain <id>` (per chain), then write the registry entry from `registryEntryFromPlan`. · 2026-12-28 · scope: `eth/deploy` (a registry of
canonical deployments), the link's deploy specs, and the research record
(incorporated: mythos + blobvernance review, and Tacit's deployment — §4.3)

Two asks:

1. **Unify common deployments** — one canonical deployment per stateless,
   third-party contract (the Ziren hash-based verifier first), instead of a copy
   per project/chain-state.
2. **Research whether an existing deterministic deployment of anything
   third-party can be used instead** — so we do not deploy a copy of what is
   already canonically deployed on the chains we use.

The result: the link references a **registry of canonical deployments** (one
address per contract per chain, or one address per contract on every chain),
never a per-project redeploy of a stateless verifier.

---

## 1. Why this matters (measured)

- **The Ziren compact-shrink verifier is expensive to deploy and stateless.**
  Measured 2026-12-25 (`eth/attest/README.md`): **43 contracts**, deployment
  **141,407,940 gas**; a verify is 15,315,571 gas (91.3% of the 16,777,216 cap).
  Deploying it once per project (or per chain, per project) multiplies a 141M-gas
  cost by the number of consumers — and it has no per-consumer state: the
  verifier is a pure function of `(programVKey, proofPacket, expectedOutputDigest)`.
- **Two copies in the link already (one of them not a real adapter).** `attest` has
  `ZirenCompactShrinkAttestationVerifier` (a 48-line adapter calling an
  `IZirenCompactShrinkTerminal` at an address supplied at construction, and
  re-doing the `sha256` + selector check the terminal already does) and `mythos`
  has `src/ZirenShrinkVerifier.sol` — *not* a production adapter but a compile/test
  shim for the vendored reference interpreter (`ShrinkReferenceVerifier`),
  because mythos had no generated profile — plus a vendored copy of the upstream
  sources in `vendor/ziren-shrink-verifier/` (20 files, 2,953 lines). Neither
  pins a shared address today.
- **The deploy tool already has the determinism to make one address work on every
  chain**: EIP-7997 factory `0x4e59…956C`, CREATE2 for chain-independent initcode,
  CREATE3 for per-chain args (`eth/deploy`; `deploy check` fails closed on a
  factory whose runtime isn't the canonical 69 bytes).

---

## 2. What is a "canonical deployment"

A contract *instance* the link treats as **the** address for a (contract, chain)
pair: its address is a fixed, public constant in code (not a per-project
parameter), its code is pinned by a hash, and it is deployed once (by us, or by
an upstream we can point at).

The registry record (in `eth/deploy`, `canonical.json`, one file checked in):

```json
{
  "schema": "mythdao-deploy.canonical.v1",
  "contracts": {
    "ziren.compactShrink.keccak": {
      "address": "0x…",                      // same on every chain where deployed
      "chainIds": [1, 8453, 42161, 11155111, 84532, 421614],
      "codeHash": "0x…",                     // keccak256(runtime) — the trust anchor
      "setRoot": "0x…",                      // keccak256 over the sorted (address, codeHash) pairs of the module set
      "setModules": [                        // the 43 modules, in the terminal's kernelTable order
        { "index": 0, "address": "0x…", "codeHash": "0x…" }
      ],
      "kernelCount": 43,                     // terminal's own kernelCount() (read, not trusted from a list)
      "verifierHash": "0x…",                 // bytes4(VERIFIER_HASH) — the selector proofBytes must start with
      "profile": "compact_shrink_vk_<….bin>", // the build profile (a Ziren version, not a program)
      "upstreamRev": "5f6b89a",              // the pinned Ziren COMMIT (not the version string — see rule 4)
      "recursionRoot": "0x00e57ad0…3cd5",    // vk_root baked into the verifier — identifies the profile
      "source": "ziren-shrink-verifier@a9322c2",
      "license": "MIT",
      "stateless": true,
      "deployer": "mythdao"                  // or "third-party:<name>"
    }
  }
}
```

Rules:

1. **One address per contract** on every chain (CREATE2 from chain-independent
   initcode, or CREATE3 when constructor args differ per chain — then the
   registry records the per-chain address). The registry is the single source of
   truth; consumers pin the address, never a per-project deploy.
2. **Pinned by code hash.** `canonical check` verifies `keccak256(runtime)` at the
   registry address equals `codeHash`; a mismatch is `drifted (canonical code)`.
   A verifier is authorization-critical: its code hash *is* the trust anchor
   (the same property `tacit`'s `ZirenBlockVerifier` uses: the chain checks the
   verifier's code hash). **Plus two structural assertions** (taken from Tacit's
   `ZirenBlockVerifier` constructor, §4.3): the entry's code must not start with
   `0xef` (an EIP-7702 delegation, whose account could point the code elsewhere)
   and must contain no DELEGATECALL / CALLCODE / SELFDESTRUCT — so no proxy can
   swap what it runs and it cannot remove itself.
3. **A set is pinned as a set of (address, codeHash) pairs** (mythos review,
   2026-12-28, second round). `codeHash` pins only the terminal;
   `NativeTerminalVerifier` loads immutable-deployed kernel modules through its
   `kernelTable` (`address public immutable kernelTable`, built in its
   constructor from `address[] modules` — a swapped kernel under a pinned
   terminal would pass a single-contract pin). **Pinning code hashes alone is not
   enough**: a kernel's address is a function of salt + initcode, so an
   attacker could deploy the *same* module code at a different address (a shadow
   set) and a hash-only pin would accept it; and the terminal's constructor
   stores the addresses it was given, so what must be pinned is *which* modules
   the `kernelTable` points at. Therefore:
   `setRoot = keccak256(abi.encode(sorted (address, codeHash) pairs))`, plus the
   explicit `setModules` list (`{index, address, codeHash}` in kernelTable order),
   and `canonical check` **reads the terminal's own getters** — `kernelCount()`,
   `kernelTable()`, and `kernels(i) returns (address)` — then asserts each
   returned address's `codehash` equals the recorded `codeHash` for that index
   and that `kernelCount()` matches. (Verified available on a real deployment:
   `kernels(uint256)` selector `0xd4f6ab79`, `kernelCount()` `0xc087af2a`,
   `kernelTable()` `0x84d2e6fc` — on Tacit's mainnet entry `kernelCount() = 36`,
   `kernels(0) = 0xF4f38Ff3…1799`, 2,707 bytes, code hash `0x17b91655…7828`.)
   `NativeTerminalVerifier`'s own constructor already does the hash-only half
   (`keccak256` over `modules[i].codehash` == `approvedCommitment`); the
   registry adds the address binding and the live check. **Precedent:** Tacit's
   `programs/pins.json` `code.ziren_kernels_hash` is a hash over the
   `(address, code hash)` list (§4.3) — use that shape, not a code-hash-only list.
   `VERIFIER_HASH` is *not* readable on the deployed base contract (it is a
   subclass immutable; the base has no getter — checked: the call reverts), so
   `verifierHash` is recorded from the build, not read.
4. **The profile is a field, not a program** (mythos review). The verifier is
   built for a Ziren *version*, not a program: `programVKey` is a *call
   argument*, and one terminal serves many programs of that version. Record
   `upstreamRev`, `profile` and `verifierHash` (the 4-byte selector proofBytes
   must start with — `WrongVerifierSelector` otherwise). **`programVKey` is
   per-consumer and is never a registry field** (attest's aggregator vkey
   `0x00a7da81…1e70` and mythos's guest vkey are different, and both stay in
   their own repos).

   **Record the Ziren COMMIT and the RECURSION ROOT, not the version string**
   (mythos review, second round, verified 2026-12-28). `ZKM_CIRCUIT_VERSION`
   stayed `v2.2.0` across the commits that changed the recursion root
   (`crates/core/machine/src/lib.rs` line 50 reads it from `CARGO_PKG_VERSION`),
   so the version string does **not** identify the profile.
   `compile-machine.py` compiles the recursion root in as a constant
   (`for i,x in enumerate(b['recursion_root']): c.equal(pv[b['root_offset']+i], x)`),
   and `crates/verifier/bn254-vk/vk_root.bin` is what it comes from:

   | Ziren commit | `vk_root` (= recursion root) |
   | --- | --- |
   | `a9322c2` (attest pins this; 2.2.0) | `0x00ca66dc85e10a08ab54aec54f106e7b4ce30fb2e82f5f410b83fdc214fa28ac` |
   | `7ab6a33` / `5f6b89a` (mythos pins `5f6b89a`) / `9015928` (v2.2.1) | `0x00e57ad05d9590202a6fad7018ae6b2a7a596262474ed35f60969bc842013cd5` |

   The change is `6e3d303` "feat: prove Keccak-f by layered sumchecks (#646)".
   A verifier built from one root **rejects** proofs produced under the other
   (`WrongProgramVKey`-shaped), so `recursionRoot` is the registry field that
   makes the profile identity checkable, not just declarative.
   `verifierHash` = `keccak256(abi.encode(keccak256("ZIREN_COMPACT_SHRINK_KECCAK256_V2"),
   verifierProgramHash))` also changes with the build; both are recorded.
5. **`chainIds` means "usable there", not merely "deployed there"**
   (blobvernance review). A precompile-gated contract is plain bytecode and can
   be deployed on any EVM chain, but every call reverts where its precompile is
   absent (`KzgBlobScheme` needs Cancun 0x0a point evaluation and `blobhash`;
   `MerkleCommitment` is pure sha256 and genuinely chain-agnostic). So an entry
   that needs a precompile carries a `requires` field (e.g.
   `[{ "precompile": "0x0a", "since": "cancun" }, { "opcode": "0x49", "since": "cancun" }]`)
   and `canonical check` reports `usable: false` on a chain that lacks it, rather
   than passing on an address whose every call reverts.
6. **One canonical deployment covers the link.** A consumer references it; it
   does not deploy its own. If a consumer needs a *different* profile (another
   program, another proof system), that is a different contract, not a second
   copy of the same one.
7. **A canonical address must be at a permissionless place** (mythos review,
   2026-12-28). Otherwise the registry would be pinning a single deployer's key
   as a trust assumption: a `msg.sender`-prefixed CreateX salt is reachable only
   by that sender (§4.3 table), so the address is not reproducible by anyone
   else. `canonical.json` carries the `salt` (so the derivation is auditable) and
   `canonical check` (or the manifest review) refuses to record an entry whose
   salt form is not permissionless — for CreateX that is **byte 21 = `0x00` with
   a random 20-byte prefix** (or our EIP-7997 `mythdao.deploy.v1` derivation,
   which is already permissionless). Third-party entries are exempt only by being
   recorded as `deployer: "third-party:<name>"` with their own place (e.g.
   Multicall3, EntryPoint — deployed by others, used as-is).

---

## 3. Unify: the Ziren hash-based verifier (first, and the pattern)

**Target.** The upstream Ziren compact-shrink verifier is a stateless verifier
of `(programVKey, proofPacket, expectedOutputDigest)`; the generated profile
(`NativeTerminalVerifier` + immutable Yul kernels) is 43 contracts, deployed as a
set. One such set, deployed once by CREATE2 from its (chain-independent) build,
is the canonical instance; `attest`'s adapter and mythos's `ZkHandler` both
point at it.

Three things to reconcile (they are the reason there are two copies today):

1. **The generated terminal *is already* the interface — no adapter for mythos,
   one thin adapter for attest** (mythos review, 2026-12-28, verified against
   `NativeTerminalVerifier.sol:117-131` and `ZkHandler.sol:101,162`).
   `NativeTerminalVerifier` exposes `verifyProof(bytes32 programVKey, bytes
   calldata publicValues, bytes calldata proofBytes) external view`, which is
   exactly `IZkVerifier` — the signature `ZkHandler` calls, including the 4-byte
   selector check (`bytes4(proofBytes[:4]) == bytes4(VERIFIER_HASH)`, reverting
   `WrongVerifierSelector`) and `sha256(publicValues)`. So for mythos the change
   is **a constructor argument** (`ZkHandler`'s `IZkVerifier _verifier` = the
   registry address), not contract source. `mythos/src/ZirenShrinkVerifier.sol`
   is **not** a production adapter: it exists only because mythos vendors the
   reference interpreter (`ShrinkReferenceVerifier`) and has no generated
   profile; it stays as the compile/test shim for the vendored sources (its own
   docstring: "swapping this adapter for the generated profile is a
   constructor-argument change only").

   For `attest`: `ZirenCompactShrinkAttestationVerifier` is the one thin adapter
   in the deploy path. It currently re-does what the terminal does — computes
   `sha256(batchDigest)` and strips the selector itself. It should instead call
   `verifyProof(programVKey, publicValues, proofBytes)` and drop the duplicate
   digest/selector logic; `sha256(batchDigest)` *is* `sha256(publicValues)`.
   **One signature for both consumers: `verifyProof`.** (§8's open question is
   settled by upstream.)
2. **The two copies of the vendored sources.** `mythos` vendors the upstream
   (`vendor/ziren-shrink-verifier/`, 20 files) and `attest` calls a terminal
   built from it. The vendored copy stays (it is the audit artifact); the
   *deployment* is one.
3. **The deployment procedure is 43 transactions, not one** (mythos review). The
   set is ~141M gas and the EIP-7825 per-tx cap is 16,777,216 on every target
   chain, so the set cannot be one transaction: `canonical deploy` is a
   deterministic series of 43 CREATE2 txs (one per module, then the terminal),
   each from chain-independent initcode → the same addresses on every chain.
   A verify is 15,315,571 gas (91.3% of the cap) — so the canonical instance
   requires a chain whose block gas limit is **≥ ~16M** (mainnet's 30M and the
   L2s' 16.7M both qualify, but only just; note this in the entry's `requires`).
   `scripts/build-native.py` + `compile-machine.py` produce the set per profile;
   `eth/attest`'s README records the measured gas and attest's aggregator
   `programVKey` `0x00a7da8129a96e35b4dc920850114baed780d22f19b890a1717cb6f0edeb1e70`.

### 3.1 Alignment blocker: two consumers, two recursion roots (found 2026-12-28)

One canonical Ziren instance serves both consumers only if they are on the same
Ziren build. Today they are not:

| | Ziren pin | recursion root | where |
| --- | --- | --- | --- |
| `eth/attest` | `a9322c2` (2.2.0) | `0x00ca66dc…28ac` | 3 Cargo manifests (`attest-ziren-guest`, `attest-ziren-host` ×2, `attest-ziren-inner-guest`) |
| `mythos` | `5f6b89a` (2.2.1) | `0x00e57ad0…3cd5` | `guest/host/Cargo.toml`; the guest crate is a **path** dep to `~/Code/3rdparty/Ziren` (checkout `9015928`) |
| upstream `zkOP` (holds `compile-machine.py`) | `v2.2.1` tag = `2beec36` | `0x00e57ad0…3cd5` | `Cargo.toml` `zkm-* = tag "v2.2.1"` |

**Verified on disk**: both roots are exactly as above (`git show <rev>:crates/verifier/bn254-vk/vk_root.bin`), the change is `6e3d303`, and the version string did not move.

**The asymmetry**: the upstream generator matches the `5f6b89a` group, not
attest's `a9322c2`. So building from the zkOP pin as-is produces a verifier that
accepts **mythos** proofs and rejects **attest**'s (including the
398,054-byte packet in `eth/attest/vectors/aggregate_shrink.bin`, and its
measured 15.3M rigorous figure would not reproduce).

**Options** (a single canonical instance requires picking one):

- **(a) align on `5f6b89a` / `v2.2.1` — recommended.** mythos already there
  (modulo pinning its path dep to a rev and recomputing its guest vkey; the
  `zkm-zkvm` API is unchanged so no guest source change), the upstream generator
  matches, and attest re-pins its three `zkm-*` deps (`a9322c2 → 5f6b89a`) and
  re-measures its verify gas (15.3M was `a9322c2`; expect a small shift — still
  needs to fit the 16.7M one-tx cap, must be measured).
- **(b) align on `a9322c2`** — attest unchanged, mythos downgrades guest+host.
  Worse: `5f6b89a` is newer and mythos's guest builds cleanly today.
- **If both must live for a while**: **two canonical instances** — two entries
  (`…@a9322c2`, `…@5f6b89a`) with different `codeHash`es, different
  `recursionRoot` and different `verifierHash`; the registry already supports
  multiple entries. That is a plan edit, not a blocker. It costs a second 141M-gas
  set and the plan's "one copy" rule becomes "one per (Ziren build, chain)".

**Decision needed before C-2's build starts** (the build is per profile: the 43
run times and the root come out of one Ziren build).

**Deliverable.** A canonical Ziren instance address in `eth/deploy/canonical.json`
(with the (address, codeHash) `setRoot`/`setModules`/`kernelCount`/`verifierHash`/
`profile` fields above),
`attest`'s adapter collapsed onto `verifyProof` and pointed at the registry
address, mythos's `ZkHandler` verifier arg = the registry address (no source
change), and `canonical check` asserting the terminal code hash *and* every
module hash.

---

## 4. Research: existing third-party deterministic deployments we can use

Research date 2026-12-28. For each candidate: what it is, whether it is already
deployed at the same address across the chains we use, and whether we can point
at it instead of deploying our own.

### 4.1 Deployment factories (no need to deploy a factory)

| candidate | address | state | verdict |
| --- | --- | --- | --- |
| **EIP-7997 deterministic factory** (Arachnid proxy) | `0x4e59b44847b379578588920cA78FbF26c0B4956C` | 69-byte runtime, same on every EVM chain; already our factory | **use it** (already is); `deploy` checks its runtime fail-closed |
| **CreateX** | `0xba5Ed099633D3B313e4D5F7bdc1305d3c28ba5Ed` | **verified identical on all six of our chains** (1, 8453, 42161, 11155111, 84532, 421614): same 11,838-byte runtime, sha256 `fa1034b5…`. CREATE2/CREATE3 with a salt guard (`_guard`/`_parseSalt`): a `msg.sender`-prefixed salt is a **permissioned** place, a random-20-byte salt is permissionless and chain-independent (§4.3 table) | **adopt for the canonical set** — it gives a public `computeCreate3Address(salt)` view, one factory everywhere, and is what Tacit's place-file pattern is built on; we deploy at a *permissionless* salt, unlike Tacit. Our EIP-7997 factory + halmos-proven `Batcher` stay for the existing deploy path |
| **Safe singleton factory** | `0x914d7Fec6aaC8cd542e72Bca78B30650d45643d71` | multi-chain; **upstream marks it deprecated** (the signer key is secp256k1, and Safe is migrating to EIP-7997) | **do not adopt**; superseded by EIP-7997 |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` | canonical, same address everywhere; `autolift`'s `Cell` already delegatecalls it | **already using it** — record in the registry, do not redeploy |
| EntryPoint v0.7 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` | canonical ERC-4337 singleton; `wallitify`'s plan references it | **already canonical** — record it, do not redeploy |
| Permit2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` | canonical across chains | **record** if/when a consumer uses it (no consumer today) |

### 4.2 Verifiers (the actual ask — can we point at an existing one?)

| candidate | verdict |
| --- | --- |
| **RISC Zero verifier router** | **A canonical router exists** (RISC Zero deploys and manages `RiscZeroVerifierRouter` per chain, e.g. `0x8EaB2D97Dfce405A1692a21b3ff3A172d593D319` on Ethereum mainnet, with versioned Groth16 verifiers behind it; `deployment.toml` in risc0-ethereum is the source). **But it is pairing-based (Groth16) and its versions are added/removed by RISC Zero governance** — our design rule (2026-12-25) is hash-based only, no Groth16/PLONK wrappers anywhere in the proof path. **Do not adopt** for the batching/attestation path. (It is worth recording as "exists, and why we do not use it".) |
| **Ziren verifier gateway** (`ProjectZKM/zkm-contracts`) | A canonical gateway exists, but **only on Sepolia (11155111)** at `0xF43494aaBF009DA5b92Cc7Ef45530377d099b5ED` (the repo's `contracts/deployments/` has only `11155111.json`); it routes **Groth16 and Plonk** proofs by selector — pairing-based again. **Do not adopt**; `attest`'s README already records the pairing-free rule. |
| **Ziren compact-shrink (hash-based) verifier** | **No canonical third-party deployment exists.** `ProjectZKM/zkOP`'s `contracts/ziren-shrink-verifier/` ships sources and the generated profile is built per proof profile (`build-native.py`), not published as an address; its own README notes "these figures have not been repeated on a public-network fork". So **we deploy it** — once, as the canonical instance (§3). This is exactly the contract the plan unifies. |
| **tacit's `ZirenBlockVerifier`** | Third-party, checks a Ziren verifier **by code hash** — a useful precedent for the code-hash pin, not a deployment we can reuse (`z0r0z/tacit`, unrelated program). **See §4.3**: Tacit's Ziren set is on mainnet and is a real deterministic deployment, but it is not pointable-at for our proofs. |
| **drand/BLS preinstalls (MegaETH), vlayer, stellar-risc0** | chain-specific or unrelated; not reusable as a canonical *EVM* verifier. |

### 4.3 Tacit's Ziren set — a real deterministic deployment, verified on-chain, and why it is not reusable

Researched 2026-12-28 from `github.com/z0r0z/tacit` (MIT) and verified against
mainnet RPC.

**What is there.** `contracts/starfish/script/create3.json` is a place-file of
CreateX CREATE3 addresses for a 41-contract Ziren set: the streaming entry
`ZirenShrinkVerifier` `0x000000000001a133bb85ca514d60ef5a62acbeea`, `ZirenWhirTail`
`0x957bd8bba24a7deaccdfeed898a5eef299e909e4`, `ZirenClosing`
`0xb94e9fa560a219b0d607c5dcd8eb6927c879fc99`, and `ZirenKernel00..35` (36 kernels).
On-chain check: the entry has 12,455 bytes of code and
`keccak256(runtime) == 0x1d831543c2e89f721e87e93e5c22a50377c7b40db86c7c1e19812c3abf1322de`,
which is exactly `ziren.entry_codehash` in their `programs/pins.json`. The tail,
closing and kernels are deployed too. **It is mainnet-only**: zero code at those
addresses on 8453, 42161 and 11155111 (checked).

**It is not permissionless at those addresses — "anyone can deploy" does not
hold.** Their salts are `deployer(20) || 0x00 || random(11)` with
deployer `0x68575B073DE49a94e3E3ACf6F3A0d6E3b66267C7`. In CreateX's `_parseSalt` that is
`SenderBytes.MsgSender + RedeployProtectionFlag.False`, so `_guard` returns
`keccak256(abi.encode(bytes32(uint160(msg.sender)), salt))`: only that
`msg.sender` reaches the address. Verified numerically — the deployer path gives
`0x000000000001a133bB85ca514d60EF5A62ACbeEa` (matches), any third party gives
`0x47158cbCCd22cFc010EC166Fd0801393B11d00FA` (does not). What the scheme *does*
give is chain-independence for the same deployer: `RedeployProtectionFlag.False`
puts no `block.chainid` in the guarded salt, so those places are the same on any
chain Tacit redeploys from that account. **Reproducible ≠ anyone-can-deploy.**

**Recorded for the registry rule** (mythos review, 2026-12-28): because their place
is deployer-bound, their address must **not** be treated as a canonical place we
could ever deploy at or recommend; and our own `canonical deploy` must use the
permissionless form so the registry never pins a single deployer's key as a trust
assumption (§2 rule 7, §5).

**What "anyone can deploy" would require (CreateX salt forms).** CreateX's
`_guard` reads the salt's first 20 bytes as the sender class and byte 21 as the
redeploy flag:

| salt form | guarded salt | who can deploy | chain-independent |
| --- | --- | --- | --- |
| `msg.sender(20) ‖ 0x00 ‖ rand(11)` (Tacit's) | `keccak256(abi.encode(bytes32(uint160(msg.sender)), salt))` | only that sender | yes |
| `msg.sender(20) ‖ 0x01 ‖ rand(11)` | `keccak256(abi.encode(msg.sender, block.chainid, salt))` | only that sender | no |
| `0x00…00 ‖ 0x01 ‖ rand(11)` | `keccak256(abi.encode(block.chainid, salt))` | anyone | no |
| **random 20 ‖ 0x00 ‖ rand(11)** | `keccak256(abi.encode(salt))` | **anyone** | **yes** |

So a permissionless, chain-independent CreateX place is available (random 20
bytes, byte 21 = `0x00`) — it is simply not the form Tacit used. Our own
`mythdao.deploy.v1` salt derivation (EIP-7997 factory) is already permissionless
and chain-independent; the CreateX route buys a public
`computeCreate3Address(salt)` view and ubiquity, at the price of choosing the
salt form deliberately (§8).

**What *is* reusable from Tacit regardless:** the code. It is MIT-licensed and
the build is reproducible — `programs/pins.sh ziren` rebuilds the guest and
`programs/ziren-entry.sh` rebuilds the entry twice and requires the two builds'
creation code to be byte-identical. So anyone can build the same set and deploy
it at *their own* permissionless place; what they cannot do is reach Tacit's
address, and what they cannot do with Tacit's entry is verify a *different*
program (below).

**It is not pointable-at for our proofs.** Tacit's entry is the *streaming*
shape (their generator's `--two-step --dfs-merkle --merge-first-step`): its ABI is
`begin(wire, digest, chunk)` / `step(index, state, chunk)` / `verify(proofPacket,
digest)` — **no `programVKey` argument**. Their `pins.json` records
`ziren.entry_application` (`0x00f874be…3b28`, their block program's key) and
`ziren.entry_recursion_root` as values the generator **baked into the entry**
(their docs: "the entry exposes no key"), and the deploy script requires
`entry_application == ziren.program_vkey`. So the entry verifies only proofs of
*their* block program under *their* recursion root. Our keys differ: attest's
aggregator vkey is `0x00a7da81…1e70` and mythos's guest vkey is another. Pointing
at their entry would reject every proof we produce. **Confirmed from the deployed
bytecode's selector set** (`cast selectors` on the mainnet code): it exposes
`verify(bytes,bytes32)` `0x6b406341`, `begin(bytes,bytes32,bytes)` `0x75f9411b`,
`step(uint256,bytes,bytes)` `0xe8281a1a` — and **not**
`verifyProof(bytes32,bytes,bytes)` `0x41493c60` nor
`verify(bytes32,bytes,bytes32)` `0xdb8f57b3`, i.e. no entry point that takes a
program key.

**What we *can* take from it — three concrete things:**

1. **The registry shape is already proven in the field.** Their `create3.json`
   (per-contract `salt` + `address` + a `deployer`) plus `programs/pins.json`
   (each contract's creation-code hash, `ziren.entry_codehash`,
   `ziren.entry_application`, `ziren_zk.vk_root`, and
   `code.ziren_kernels_hash`) is the same idea as our `canonical.json`. In
   particular `code.ziren_kernels_hash` (`0x5bf1d064…`) is **the hash over the
   (address, code hash) list of the kernel contracts** — a direct precedent for
   mythos's `setRoot` over the module set (§2 rule 3) — and note theirs is over
   **(address, code hash) pairs**, which is the shape we adopt (addresses, not
   just hashes: a hash-only pin would accept a shadow set at other addresses).
   They also ship
   `script/verify-pins.sh` (compare pins with what is deployed) and a
   `check()` that reruns post-deploy checks sending nothing — the same job as
   our `canonical check`.
2. **Two extra assertions for an authorization-critical verifier.** Their
   `ZirenBlockVerifier` constructor refuses an entry whose code is empty, whose
   first byte is `0xef` (an **EIP-7702 delegation** — the account could point
   elsewhere), or whose code contains any **DELEGATECALL / CALLCODE /
   SELFDESTRUCT** (so no proxy can swap what it runs and it cannot remove
   itself). `canonical check` should assert the same on every entry marked
   `stateless: true` / authorization-critical.
3. **The streaming shape is the answer if a one-transaction verify stops
   fitting.** Their pinned Ziren needs `begin` + `step…` + `verify` because a
   one-transaction verifier for *their* profile is past the 16,777,216 cap;
   our attest profile measured 15,315,571 gas one-transaction (91.3% of the cap,
   fits). So: adopt the streaming ABI only if a future pinned profile overflows
   — and note that **the streaming shape bakes the program key** (above), so it
   is one entry per program, not one per Ziren version. That is a design
   consequence for the registry's `profile` field and for the adapter
   interface: today `verifyProof(programVKey, publicValues, proofBytes)`
   (one entry serves many programs); streaming would mean a per-program entry.

Their profile differs from ours (36 kernels vs attest's 37; Ziren fork
`9dad0989` on base `d991994c` vs attest's `a9322c2`), which is exactly why a
`profile` + `upstreamRev` field is required (§2 rule 4) and why one canonical
instance per (profile, chain) — not per program — is the right granularity.

**Conclusion of the research:** the only hash-based Ziren verifier live anywhere
is **Tacit's mainnet set** — real, deterministic, MIT, code-hash-pinned — but it
cannot verify our proofs (their program key and recursion root are baked into
the entry, which takes no `programVKey`), it exists only on chain 1, and its
addresses are deployer-bound (`msg.sender`-prefixed CreateX salts), so we cannot
deploy there either. The pairing-based gateways (RISC Zero router, Ziren
gateway) are excluded by the hash-based rule, and Ziren's is Sepolia-only. So we
still deploy the compact-shrink verifier ourselves — at a **permissionless**
CreateX place or via EIP-7997 — and adopt Tacit's place-file/pins pattern, its
`0xef`-delegation and DELEGATECALL/CALLCODE/SELFDESTRUCT checks, and its
streaming ABI only if a future profile overflows. What we *can* reuse outright
are the **factories** (EIP-7997 — already ours; CreateX, verified identical on
all six chains) and the **canonical singletons** the link already references
(Multicall3, EntryPoint v0.7, Permit2 if used). So:

- record the reused ones in the registry (do not redeploy),
- deploy the Ziren compact-shrink verifier **once** and point attest's adapter and
  mythos's `ZkHandler` at it,
- adopt from Tacit's deployment the place-file + pins pattern, the
  `0xef`/DELEGATECALL/CALLCODE/SELFDESTRUCT assertions in `canonical check`, and
  the `kernels_hash` set-pin construction (§4.3),
- refuse the Groth16/Plonk gateways explicitly (the hash-based rule), recorded so
  the question is not reopened.

---

## 5. The registry + check (in `eth/deploy`)

- `canonical.json` (`mythdao-deploy.canonical.v1`) — the record (`address`,
  `chainIds`, `codeHash`, `setRoot` over the **(address, codeHash)** pairs +
  `setModules` list + `kernelCount`, `verifierHash`, `profile`, `upstreamRev`,
  `source`, `license`, `stateless`, `deployer`, `requires`, and the
  per-contract `salt` + `deployer` from Tacit's place-file pattern so a
  deployment can be replayed and verified — §4.3).
- `canonical check` — a new CLI verb: for each entry and each chain in
  `chainIds`, read `eth_getCode` at `address`, assert `keccak256(runtime)` equals
  the recorded `codeHash`; **for a set entry, call the terminal's own getters**
  (`kernelCount()`, `kernels(i) returns (address)`) and assert each returned
  address's `codehash` equals the recorded `codeHash` at that index and that
  `kernelCount()` matches — so the check verifies *which* modules the
  `kernelTable` actually points at, not a manifest list; assert the code is not
  an `0xef` delegation and contains no DELEGATECALL / CALLCODE / SELFDESTRUCT
  (authorization-critical entries); a chain where the address has no code prints
  `missing on <chainId>` (fail closed if the manifest says it should be there);
  an entry with `requires` prints `usable: false on <chainId>` where the
  precompile/gas limit is absent. (Reuses the same fail-closed `deploy check`
  pattern as the factory check; Tacit's `verify-pins.sh` is the same idea.)
- `canonical deploy` — the deterministic series for a set (Ziren: 43 txs, one per
  module then the terminal, same addresses on every chain), **using a
  permissionless chain-independent salt** (CreateX: byte 21 = `0x00`, random
  20-byte prefix; or our EIP-7997 `mythdao.deploy.v1` — §2 rule 7), writing the
  address, code hash, `setRoot` over the (address, codeHash) pairs and
  `verifierHash` into `canonical.json`. Refuses to write an entry whose salt
  form is deployer-bound.
- Consumers (`attest`'s adapter's `terminal` default, mythos's `ZkHandler`
  `_verifier` constructor arg) take the registry address, so a new deployment of
  a consumer does not redeploy the verifier.

## 6. Per-repo dispositions

| repo | change |
| --- | --- |
| `eth/deploy` | `canonical.json`, `canonical check`, `canonical deploy`; `deploy check` gains a code-hash assertion for a contract whose manifest names a canonical entry |
| `eth/attest` | `ZirenCompactShrinkAttestationVerifier`: call `verifyProof(programVKey, publicValues, proofBytes)` (drop the duplicate `sha256`/selector logic) and default `terminal` to the registry address; its `programVKey` stays the aggregator guest's vkey; no redeploy of the verifier |
| `mythos` | **no contract source change**: `ZkHandler`'s `_verifier` constructor arg = the registry address (`NativeTerminalVerifier` is already `IZkVerifier`); `ZirenShrinkVerifier.sol` stays only as the compile/test shim for the vendored reference sources; docs + fixtures get the registry pointer |
| `eth/autolift` | Multicall3 entry recorded (already delegatecalls `0xcA11…CA11`); no change |
| `eth/wallitify` | EntryPoint v0.7 entry recorded; no change |
| `blobvernance` | no verifier consumed (precompiles only: 0x05, 0x0a). Optional registry entries `KzgBlobScheme` (chainIds = *usable*, needs Cancun 0x0a + `blobhash`) and `MerkleCommitment` (pure sha256, chain-agnostic); no gas argument, address not load-bearing (consumers resolve by `schemeId`) — record only if the registry should be the one place that answers "where is the blobs scheme" |
| `eth/deploy` chainIds (Ziren) | `[1, 8453, 42161, 11155111, 84532, 421614]` — mythos's zkVM set (`docs/zkvm-plan.md:248`); attest's hub chain is separate, add when known |
| consumers of the Groth16/Plonk gateways | **none** — `deploy`'s own rule (PLAN-deploy R-4: no RAILGUN, hash-based only) already excludes them; recorded (blobvernance confirms its path is precompile-only, no pairing) |
| `tacit` (external) | **nothing to consume, three things to copy** (§4.3): their Ziren set is mainnet-only and bakes their own program key into the entry, so it cannot verify our proofs; reused instead are the place-file + pins pattern, the `0xef`/DELEGATECALL/CALLCODE/SELFDESTRUCT assertions, and the `kernels_hash` set-pin construction |

## 7. Milestones

| id | milestone | done when |
| --- | --- | --- |
| C-1 | **the registry** — `eth/deploy/canonical.json` (schema + the reused singletons: Multicall3, EntryPoint v0.7; the `setRoot`/`setModules`/`kernelCount`/`requires`/`chainIds`-semantics fields; per-contract `salt` + `deployer`), `canonical check` (code-hash assertion per chain **plus read the terminal's `kernelCount()`/`kernels(i)` getters and assert each address's codehash**; the `0xef`/DELEGATECALL/CALLCODE/SELFDESTRUCT assertions; `usable` per `requires`; refuse a deployer-bound salt form; fail closed), node tests | `canonical check` passes against the chains where the singletons are live; a wrong code hash, a swapped module, or a kernel at a different address fails; a chain lacking a required precompile reports `usable: false`; an `0xef`-delegated, delegatecall-bearing or deployer-salt entry is refused |
| C-2 | **the canonical Ziren instance** — build the 43-contract set from a pinned upstream rev, deploy the series of 43 txs once at a **permissionless** salt (addresses recorded), `canonical deploy` + the code-hash / (address, codeHash) `setRoot` pin over all six chains | the address + `setRoot` in `canonical.json`; `canonical check` green on the six chains (getters read, kernel addresses matched); `eth/attest`'s measured verify (15.3M) reproduced through the registry address |
| C-3 | **point the consumers at it** — `attest`'s `ZirenCompactShrinkAttestationVerifier` collapsed onto `verifyProof` with `terminal` = the registry address; mythos's `ZkHandler` `_verifier` arg = the registry address (no source change) | both repos' tests green with the registry address; no per-project verifier deploy remains |
| C-4 | **the research record** — `eth/PLAN-canonical-deployments.md` §4 (this doc) + the "why not RISC Zero router / Ziren gateway" note in `eth/deploy`'s README | recorded, so the question is not reopened |

## 8. Open questions / resolved

Resolved by review (2026-12-28):

- **Signature** — `verifyProof(bytes32,bytes,bytes)`; `NativeTerminalVerifier` is
  already `IZkVerifier` and `ZkHandler` calls it unchanged; attest's adapter
  collapses to it.
- **Chains (mythos)** — `[1, 8453, 42161, 11155111, 84532, 421614]`. A CREATE2
  set from chain-independent initcode gives the same addresses on any chain added
  later; no redeploy of the *set* (a fresh CREATE2 series at the same addresses).
- **`programVKey`** — per-consumer, never a registry field.

Still open:

- **attest's hub chains** — mythos's six are the zkVM set; attest's hub chain
  list is separate and should be added to `chainIds` when known (the two
  consumers may differ; the set is the same).
- **Reproducibility of the 43-module build** — confirm `compile-machine.py` +
  `build-native.py` with the pinned solc produce byte-identical runtimes across
  machines, so `setRoot` matches (this is what makes the set pin meaningful).
- **Whether to record the optional blobvernance entries** (`KzgBlobScheme`,
  `MerkleCommitment`) — no gas argument, address not load-bearing; record only
  if the registry should answer "where is the blobs scheme".
- **`requires` shape** — precompiles/opcodes/gas limits as a small struct list
  (e.g. `{precompile:"0x0a", since:"cancun"}`); confirm the field names before
  C-1 writes them.
- **`canonical check` extra assertions** (from Tacit, §4.3): refuse code
  starting `0xef` (EIP-7702 delegation) and code containing DELEGATECALL /
  CALLCODE / SELFDESTRUCT for an authorization-critical entry.
- **`canonical deploy` vs a foundry script**: a forge script with the deploy
  tool's state file is the existing pattern; the registry write is the new part.
- **CreateX CREATE3 vs our Batcher for the canonical set** — CreateX is verified
  identical on all six chains (11,838 bytes, sha256 `fa1034b5…`) and is what
  Tacit's place-file pattern is built on; our Batcher is halmos-proven and
  already wired. Pick one before C-2 (the registry records salts either way).
  **If CreateX: pick the permissionless chain-independent salt form** — random 20
  bytes + byte 21 = `0x00` (§4.3 table); the `msg.sender`-prefixed form would
  bind our canonical addresses to one deployer key (Tacit's mistake, or a
  deliberate choice if we only ever deploy from one account). **Decided**
  (mythos review, 2026-12-28): the canonical set uses the permissionless form,
  and `canonical check` refuses a deployer-bound salt as a trust assumption
  (§2 rule 7) — a `msg.sender`-prefixed place would mean only that key could
  ever reach the address.
- **Whether to adopt Tacit's streaming ABI now or only if forced** — our
  measured one-tx verify fits (15.3M < 16.7M), but a future profile may not; and
  streaming bakes the program key, so it would change the entry-per-program
  granularity (see §4.3).

---

## 9. Implementation log

### C-1 — the registry + check (landed 2026-12-28, `mythdao-gh/deploy` @ `d5a03d9`)

- `src/canonical.js` — the registry module: load/save (`canonical.json`,
  `mythdao-deploy.canonical.v1`), `classifyCreateXSalt` / `isPermissionlessSalt`
  (mirrors CreateX `_parseSalt`/`_guard`), `predictCreateXCreate3`,
  `setRootOf` (keccak256 over `abi.encode(address, codeHash)` pairs),
  `runsOnlyItself` (the EIP-7702 `0xef` + reachable
  DELEGATECALL/CALLCODE/SELFDESTRUCT scan, following the EVM's reachability rule
  through STOP), `stripMetadata`, `expectedCodeHash` (per-chain override),
  `checkEntry` / `checkCanonical`, `usableOnChain` + `PRECOMPILE_CHAINS`,
  `providerFor` (RPC fallback — `eth.llamarpc.com` began answering with a
  Cloudflare challenge on 2026-12-29, the second URL in the chain table works).
- `canonical.json` — four entries, all six chains, every value read from chain:
  `multicall3` `0xcA11…CA11` (3808 B; **two** code hashes — Arbitrum Sepolia has a
  different CBOR metadata trailer, per-chain `codeHashes`), `entrypoint.v0.7`
  `0x0000000071727De22E5E9d8BAf0edAc6f37da032` (16035 B; `plainCode: false` — it
  legitimately DELEGATECALLs), `factory.eip7997` `0x4e59…956C` (69 B),
  `createx` `0xba5E…a5Ed` (11838 B, identical on all six).
  Not recorded: Permit2 — six distinct runtimes (diff is not metadata), no
  consumer today.
- `canonical check` / `canonical list` CLI verbs; `node --test test/` = 40 passing
  (17 new canonical tests, 23 existing).
- **Cross-repo pins reproduced**: `setRootOf` on Tacit's mainnet kernel table
  reproduces their pinned `code.ziren_kernels_hash`
  `0x5bf1d0649598b8587c1782e670b180e75567dbee05f93dc8c9ac1c3f03d00528`, and the
  CreateX salt classification reproduces their entry address
  `0x000000000001a133bb85ca514d60ef5a62acbeea` from their salt — the construction
  is validated against a real deployment, not just asserted.
- Live result: `canonical check` = 24/24 rows `ok` across the six chains.
- Also implemented ahead of C-2: the permissionless-salt refusal (`refused
  (deployer-bound salt…)`), the set verification reading `kernelCount()` /
  `kernels(i)` from the terminal itself and asserting each module's code hash at
  that address, and `requires`/`usable`.

### C-2 — the canonical Ziren instance: code side landed, deployment blocked

**Landed (deploy @ `7bcc601`)**: `permissionlessSaltFor(label)` mines a CreateX
salt that is a permissionless place (random 20-byte prefix, byte 21 = `0x00`, so
permissionless *and* chain-independent — the same address on every chain);
`planCreateXSet` turns a build's artifacts into the ordered CREATE3
`deployCreate3(bytes32,bytes)` txs (`0x9c36a286`) at those places. Validated: the
address prediction reproduces Tacit's mainnet entry
(`0x000000000001a133bb85ca514d60ef5a62acbeea`) from their salt+sender, which is
the `_guard` path CreateX's own `computeCreate3Address(salt)` view does *not*
model (it ignores `_guard`, and returned a different address — so the mirror is
the correct one).

**Blocked: the 43-contract build needs a Ziren profile, which is not buildable
here.** The generated set is per proof profile and comes from the OPSuccinct
generator: `compile-machine.py` reads `machine.json` + `marker.json` +
`marker_shift.json` (a machine profile captured from a Ziren run via the
`zkm-pcs` export hook: `ZIREN_WHIR_EXPORT_DIR` → `whir-input.json` →
`capture-to-whir-input.py`). Those inputs are host/toolchain artifacts
(`zkmup` release 20260917 + the OPSuccinct checkout at `a9322c2`), not in the
repo; attest's README records the recipe (`scripts/build-native.py --solc
0.8.30`). So the 43 runtimes, their `setRoot` and the terminal's `verifierHash`
must be produced where that toolchain lives, then recorded into `canonical.json`
with `canonical deploy`.

**Also needed for the broadcast**: a funded signer on each of the six chains
(the 141M-gas set = 43 txs of ~3.3M gas each). The plan's `canonical deploy`
will refuse any salt that is not a permissionless place, and `canonical check`
refuses a deployer-bound salt — so the addresses are reproducible by anyone and
pin no key.

Next: produce the profile build (OPSuccinct + `zkmup` toolchain), run
`planCreateXSet` over its 43 artifacts, broadcast on the six chains, write the
entry (address, `codeHash`, `setRoot` over the 43 `(address, codeHash)` pairs,
`setModules`, `kernelCount`, `verifierHash`, `profile`, `upstreamRev`) into
`canonical.json`, then C-3 (attest adapter → `verifyProof`, mythos `ZkHandler`
arg = the registry address).

### C-2 — the alignment decision and the profile pin (2026-12-28, deploy @ `05ad2bc`)

mythos answered: it has **no** generator inputs (`machine.json` / `marker*.json` /
`whir-input.json` / `native.json` are nowhere on disk; only the guest ELF), so
this side drives the whole `export_fixture prove` → `compile-machine.py` →
`build-native.py` chain. The `zkmup` toolchain is present on this machine
(`~/.zkm-toolchain`, 28 cores / 96 GiB).

**The blocker is a revision split, not a build input** (§3.1). `attest` is on
Ziren `a9322c2` (root `0x00ca66dc…`), `mythos` on `5f6b89a` (root
`0x00e57ad0…`), and the upstream zkOP generator is on `v2.2.1` (= the `5f6b89a`
group). Building from the pin that is actually on disk would produce a verifier
that accepts mythos's proofs and rejects attest's. **A decision is needed**
(recommendation: align on `5f6b89a` / `v2.2.1`; attest re-pins 3 deps and
re-measures; mythos pins its path dep to a rev and recomputes the guest vkey).

**Landed this round (`05ad2bc`)**:
- the registry records the **Ziren commit** and `recursionRoot`; §2 rule 4 now
  explains that the version string does not identify the profile
  (`ZKM_CIRCUIT_VERSION` stayed `v2.2.0` across `6e3d303`);
- **the profile is now checkable on chain**: `verifierProgramHash()` is readable,
  so a set entry records it and `canonical check` asserts it (verified against
  Tacit's entry: `0xb196a098…c4d13a3`). `VERIFIER_HASH` itself has no getter on
  the compiled base (call reverts), so it stays build-recorded — with the
  derivation recorded: `keccak256(abi.encode(keccak256("ZIREN_COMPACT_SHRINK_KECCAK256_V2"), verifierProgramHash))`.

**Still needed before C-2 completes**: the alignment decision, then the build (one
profile), `planCreateXSet` over the 43 artifacts, six-chain broadcast, and the
registry entry. Nothing in C-1 changes.

### C-2 — the build in progress: rev mismatch found and fixed (2026-12-28)

Alignment decided: **Ziren `5f6b89a` (v2.2.1)**. mythos pinned its guest to a git
dep at `5f6b89a` (mythos @ `a4a7561`) and published the two program keys (both on
the same rev, so **one** profile serves both):
`mythos-guest` `0x009bc9f41223121d62760659639811ecf8c90775af34261f6ac8ed47459e84c4`,
`batch` `0x005ae3ee348850071ae4c39faf45ed35cd63cb84a12161d9ca6390cc4a32ff22`.
They stay per-consumer and are never registry fields.

The build chain, driven here (toolchain `~/.zkm-toolchain` present; the
`ziren-metis` target dir lives on the external volume — `CARGO_TARGET_DIR`, 132
GiB free — because the root volume has ~10 GiB):

1. **fixture**: mythos ships no `program/regs/witness` files, so a test in
   mythos's crate emits a minimal valid triple (`emit_guest_fixture`, an empty
   program — the guest executes it in 346,263 cycles); mythos @ `1511a24`.
2. **compressed proof**: mythos's host gained an `export` mode writing
   `proof.bin` (270,919 B) + `public_values.bin` (416 B) in the layout
   `export_fixture shrink` reads — before, its `prove` mode wrote only a
   `proof.bin` in SDK form and printed the public values.
3. **shrink**: `export_fixture shrink` from a zkOP checkout.

**Found and fixed**: that checkout pins Ziren `7ab6a33` (its `Cargo.toml`), which
is *not* `5f6b89a` — and the two differ in the core machine
(`crates/core/machine/src/lib.rs`, `memory/global.rs` 204 lines,
`programs.rs`), i.e. a vk-changing difference. The shrink under `7ab6a33` thus
produced a proof the native verifier rejected: `Invalid public values: shrink
application binding` (`crates/prover/src/shrink/compact.rs:305`, comparing
`pv.zkm_vk_digest != application_vk.hash_koalabear()`), after 45 min of work.

Fixed by building `ziren-shrink-export` at `5f6b89a`: a copy of the checkout with
every `Cargo.toml` rev swapped and the lock regenerated (the two revs also differ
in crate version 2.2.0 vs 2.2.1, so a stale lock fails with a `links =
"zkm-core-machine-sys"` conflict — the lock must be dropped and rebuilt).

### C-2 — the build succeeded (2026-12-29)

The full chain ran on Ziren `5f6b89a`:
`emit_guest_fixture` (mythos) → `mythos-guest-host export` (compressed proof
270,919 B) → `export_fixture shrink` at `5f6b89a` → `compile-machine.py`
(712 registers, 28,192 ops) → `build-native.py --solc 0.8.30` (**37 kernels**,
entry, whir tail, closing module, native closing driver, proof-cache module).

**The build's own acceptance passes on a local Osaka node** (`measure.py
--capped-osaka`): `complete_verification_succeeded: true`,
**verify 15,318,245 gas** (fits the 16,777,216 cap), **deploy 141,407,952 gas**
— reproducing attest's earlier figures (15,315,571 / 141,407,940) on the aligned
revision.

Profile identity produced by the build:
- `program_vkey` (mythos-guest) `0x009bc9f41223121d62760659639811ecf8c90775af34261f6ac8ed47459e84c4`
- `profile_id` `0x6d2c14aacc9022479d6cab78ff1b14fc4650df5e9dd108976730509db97aafc8`
- `output_digest` `0x442f80d237b6cd71fa6716f03489d4c3a4936798ad6fdafa152e7d778bfbfcd5`
- `source_program_hash` `0x4ccbd8f37bcf07912a024210c2036dfb9e22a086122d1a75a06ed8fea969f960`
- `entry_creation_hash` `0x20d43c1d0f79ccf2d13fc7567a51646b91e1d89671d51129311b143f6cf0661b`
- kernel count 37, packet 246,750 bytes (204,542 depth-first; 85,316 + 121,758
  in two packets)

Notable: the earlier `a9322c2` figure for attest came from a 37-kernel build too,
so the aligned `5f6b89a` build lands at the same shape — the `6e3d303` Keccak
change did not move the gas materially.

**Remaining for C-2**: broadcast the set on the six chains from a funded signer
(43 txs), then write the registry entry (address, codeHash, setRoot over the 37
`(address, codeHash)` pairs, setModules, kernelCount, verifierProgramHash,
verifierHash, profile, upstreamRev, recursionRoot). The measured `verifierHash`
and `verifierProgramHash` come from `native.json`/the entry artifact.

### C-2 — the check validated against the real generated set (2026-12-29)

The local Osaka deployment (anvil 18601) is a real 37-kernel set, so the
registry's set verification was exercised against it, not just against Tacit's:
`kernelCount()` = 37, `verifierProgramHash()` = `0x4ccbd8f3…f960` (= the build's
`source_program_hash`), the entry runtime is 12,061 bytes with
`keccak256(runtime)` `0xefcffa5013f0e670735dbd3eddcb69f7e64f4d8f4755831d557c04025421b563`,
and `setRootOf` over the 37 `(address, codeHash)` pairs read from `kernels(i)`
is `0xb315dc542feaf16cd9d472c8d0f7a7a17918b45c5c3cf7a6a1911f888fb116ea`.
`checkEntry` on that entry returns **`ok`** — the check (getters + per-module
code hash at that address + setRoot + plainCode scan + verifierProgramHash)
works on a real generated terminal.

Artifacts preserved: `/Volumes/Large Files/ziren-build/canonical-profile-5f6b89a/`
(`build/` 12 MB, `proof/` 8.5 MB, `verification.json`).

**The only remaining blocker for C-2 is the broadcast**: 43 txs (~141.4M gas) on
each of the six chains from a funded signer. No deployer key is present in the
environment and no `deploy-state` exists anywhere in the workspace, so the
deploy cannot start until a signer is provided (the plan's `planCreateXSet` +
`canonical deploy` are ready; addresses are permissionless and deterministic
once the salt set is fixed).

### C-2 — the signer-free plan, verified (2026-12-29, deploy @ `277b314`)

No funded deployer exists on the mythos side either (checked: no `DEPLOY_KEY` /
`PRIVATE_KEY` / `DEPLOY_MNEMONIC`, empty `~/.foundry/keystores`, no `.env`, no
`deploy-state/` anywhere). The broadcast is therefore a user decision — and the
scale is real: **40 external txs per chain × 6 chains = 240 txs**, ~141.4M gas
per chain (~848M gas total).

**The signer-free half is done**: `canonical-plan-5f6b89a.json`, produced by
`src/canonical-plan.js` from the build output, holds the deterministic plan —
one row per CreateX CREATE3 deployment (`name`, profile-scoped `label`,
permissionless `salt`, `predicted`), the entry's initcode hash and size, and the
two set roots. Verified independently here:

| item | value | check |
| --- | --- | --- |
| salt form | every one of 40 rows | `isPermissionlessSalt` true; `predictCreateXCreate3` reproduces each `predicted` (0 mismatches) |
| chain independence | entry `0x0938CBe39656a4589C1Ae9186cf39f2354F8c956` | same on chain 1 and 42161 |
| entry initcode | 15,771 B | rebuilt from `entry-creation.bin` + `abi.encode(address[],address,address)` matches the plan's size exactly (≤ EIP-3860 49,152) |
| ctor ABI | `CompiledTerminalVerifier(address[] modules, address whir, address closing)` | read from the generated source: matches; args rebuild + decode round-trips (37 kernels, whir, closing) |
| setRootKernels | `0x2e0154f3e52c89639dc8f84c0ad64e7b5165df9eb42ed8017a343fbb9ccf08da` | recomputed from `native.json` code hashes + predicted addresses = match |
| whir / closing runtime | `0x52ff7d96…91f1` / `0xf8f6475c…7ca2` | keccak of the artifact runtimes = `native.json`'s `approved_whir_runtime_hash` / `closing_module_runtime_hash` |

`40` external creations are the 37 kernels + WHIR tail + closing + entry; the
other 3 of `measure.py`'s 43 (kernel table, proof-cache module, native closing
driver) are created inside the entry/closing constructors, so they are not
separate txs.

**Two design points settled by this round**:
1. **Salt labels are profile-scoped** (`ziren@5f6b89a:<name>`), not the bare
   contract name — a bare name would let a second profile's module of the same
   name derive the same salt and hit the same address, where CreateX refuses to
   deploy twice. `permissionlessSaltFor` now derives from
   `keccak256("mythdao.deploy.canonical.v1:<label>:<i>")` with a label that
   includes the rev, and a test asserts two revs give different salts. This
   **changed every address** relative to the earlier plan (the entry moved
   `0xe38d6217…a0` → `0x0938CBe3…56`), which is why it had to be decided now.
2. **The entry's ctor encoding is the ABI-standard one** —
   `AbiCoder.encode(["address[]","address","address"], [kernels, whir, closing])`
   — confirmed against the generated `CompiledTerminalVerifier.sol` (the ctor
   takes exactly those three) and the actual local deployment (measure.py
   deployed the same shape successfully).

The broadcast when a signer is provided: 40 `CreateX.deployCreate3` txs per
chain in plan order (kernels → whir → closing → entry), then the registry entry.

### C-2 — the broadcast rehearsed end to end on anvil (2026-12-29, deploy @ `29f03af`)

`deployCanonicalPlan` (new) is the executable broadcast: 40 `CreateX.deployCreate3`
txs in plan order, with
- fail-closed preconditions: every salt permissionless, `predictCreateXCreate3`
  matching the plan, and the chain's CreateX runtime equal to the canonical hash
  (`0xbd8a7ea8…eb53f`), else abort;
- resume: an address that already has code is skipped, and if the plan has a
  `codeHash` it is asserted;
- local nonce tracking with a nonce-error retry (a per-tx
  `getTransactionCount` raced the provider and ethers reused a nonce — the same
  class of bug the `deploy check` "latest lag" fix addressed);
- code read at the receipt's own block, not `"latest"` (a lagging RPC otherwise
  reports no code for a contract that is deployed).

**Rehearsed for real** — anvil with the real CreateX runtime installed at the
canonical address, then the **real 40-row plan**: all 40 deployed at exactly the
predicted addresses (entry `0x0938CBe39656a4589C1Ae9186cf39f2354F8c956`), and on
the deployed entry:
- `kernelCount()` = 37, `verifierProgramHash()` = `0x4ccbd8f3…f960`
  (= `sourceProgramHash`), entry runtime 12,061 B;
- **the real proof verifies**: `verify(program_vkey, depth-first.bin,
  output_digest)` returns `1` on the 204,542-byte packet
  (`program_vkey` `0x009bc9f4…84c4`, digest `0x442f80d2…fcd5`);
- `canonical check` returns **`ok`** with `setRoot` equal to the plan's
  `setRootKernels` (`0x2e0154f3…08da`).

So the entire path is proven on a real CreateX deployment: plan → 40 txs →
predicted addresses → registry entry → proof accepted. **The only thing that
remains is the same broadcast on the six real chains, which needs a funded
signer** (no key anywhere; 240 txs / ~848M gas).

### State at hand-off (2026-12-29)

| repo | HEAD | state |
| --- | --- | --- |
| `mythdao-gh/deploy` | `29f03af` | C-1 registry + check; the profile plan; the executor; rehearsal green |
| `eth` (myth plan) | `05a0942` | this document |
| `mythos` | `19464ad` | docs record the canonical entry + the one-line `ZkHandler` wiring |

Verified artifacts: `/Volumes/Large Files/ziren-build/canonical-profile-5f6b89a/`
(`build/`, `proof/`, `verification.json`). The plan's addresses are
chain-independent (permissionless CreateX salts, profile-scoped labels), so the
entry will be `0x0938CBe39656a4589C1Ae9186cf39f2354F8c956` on every chain.

Nothing technical remains. The single open item is the broadcast from a funded
signer (a user decision: 240 txs, ~848M gas across the six chains). When the
address is live: write the registry entry (`registryEntryFromPlan`), then C-3 —
`attest`'s `ZirenCompactShrinkAttestationVerifier` collapses onto `verifyProof`
with `terminal` = the registry address, and mythos's `ZkHandler` `_verifier` arg
= the same (the generated terminal is already `IZkVerifier`; the two consumer
vkeys stay per-consumer).

### C-2/C-3 — the precomputed address plumbed counterfactually (2026-12-29)

The broadcast is deferred (800M gas), so the address is recorded and wired
**before** it exists, guarded so nothing can accept a proof through a codeless
address.

**Deploy repo (`00d09dd`)**:
- `precomputeEntry(plan)`: the entry's `pending: true` record — `address`
  `0x0938CBe39656a4589C1Ae9186cf39f2354F8c956`, `kernelCount` 37, `setModules`
  (37 `(address, codeHash)`), `setRoot` `0x2e0154f3…08da`, `setRootAll`,
  `verifierProgramHash` `0x4ccbd8f3…f960`, `recursionRoot` `0x00e57ad0…3cd5`,
  `upstreamRev` `5f6b89a`, `profile` `ziren@5f6b89a`, and the **sub-contracts**
  the entry/closing ctors create (`predictedChildren`: `kernelTable`
  `0x20F01b67…3f3D`, `proofCacheModule` `0x4321D7Df…95A6`, `nativeClosingDriver`
  `0xf43D8254…0FCF`). All three sub-contract predictions were checked against the
  real anvil deployment — addresses **and** code hashes match
  (`kernelTable()` returned `0x20F01b67…3f3D`, the cache `0xec285407…be4f`, the
  driver `0x825cf785…b511`).
- the entry is in `canonical.json` as `ziren.compactShrink.keccak@5f6b89a`,
  `pending: true`; `canonical check` reports `pending (not yet deployed)` and
  **fails closed** (exit 1). Once the broadcast lands it turns `ok` with no edit.
- 47 tests.

**Attest (`3c83ece`, 36 tests)**: `src/CanonicalDeployments.sol` pins the
address and the profile hashes; `ZirenCompactShrinkAttestationVerifier` now takes
`address(0)` as "use the canonical terminal", and `verify` calls the terminal's
own `verifyProof(programVKey, publicValues, proofBytes)` (the duplicate
`sha256`/selector logic is gone); a revert (wrong key, bad selector, invalid
proof) is a rejection, not a bubble.

**Mythos (`a1edc5c`, 98 tests)**: `src/CanonicalDeployments.sol` (same constants);
and a **security fix that the counterfactual made necessary**:
`ZkHandler` now requires `address(verifier).code.length != 0` before
`verifyProof`. In the EVM a call to an address with no code **succeeds**, so a
verifier pointer at the still-pending canonical address (or an unset verifier)
would have made `verifyProof` a no-op and accepted every proof. Test:
`test_zkhandler_rejects_a_verifier_with_no_code`.

**What the broadcast changes, when it happens**: nothing in the wiring. The plan
is fixed, the addresses are fixed (permissionless salts), and the only state
change is `pending → ok` in `canonical check`. The remaining step is the
mechanical broadcast itself (`deployCanonicalPlan`, rehearsed on anvil).

### C-3 — the codeless-verifier guard: corrected rationale (2026-12-29)

Mythos reviewed `a1edc5c` and challenged my claim that "a call to an address
with no code succeeds". Verified empirically (solc 0.8.37, a scratch forge
project):

| shape | codeless target |
| --- | --- |
| high-level `IVoid(a).ping()` | **reverts** (solc emits EXTCODESIZE) |
| `try IVoid(a).ping() {} catch {}` | **reverts outside the catch** — the try site reverts, `catch` does not run |
| `bool ok; (ok,) = a.staticcall(...)` | **`ok == true`** (succeeds) |

So the guard is:
- in **mythos** `ZkHandler`: defence-in-depth — the high-level call already
  reverts, but the requirement should not rest on the compiler's call lowering
  (a future low-level refactor would make `verifyProof` a silent no-op).
  Comment corrected; guard kept.
- in **attest** `ZirenCompactShrinkAttestationVerifier`: **also added
  explicitly** (`if (address(terminal).code.length == 0) return false;`) — that
  is the one place a `try/catch` shape could mis-convert a codeless success, and
  the adapter treats `address(0)` as "canonical terminal", so a deployment
  before the broadcast gets a codeless terminal. Now every `verify` is an
  explicit `false` during the wait rather than a caught revert — same answer,
  stated rather than incidental. Tests added (37 in attest).
- the two consumer docs now say: while the canonical address is pending, every
  attestation returns false — that is the expected state, not a proof bug.

Also confirmed: with solc 0.8.37 the EXTCODESIZE count in the runtime is the same
(2) with and without an explicit code-length check, i.e. canaries against the
compiler's own check cannot be asserted statically; the behaviour tests above are
the evidence.
