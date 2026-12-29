# PLAN: one canonical deployment per stateless third-party contract

Status: **DRAFT v1 for review** · 2026-12-28 · scope: `eth/deploy` (a registry of
canonical deployments), the link's deploy specs, and the research record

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
- **There are two copies in the link already.** `attest` has
  `ZirenCompactShrinkAttestationVerifier` (a 48-line adapter calling an
  `IZirenCompactShrinkTerminal` at an address supplied at construction) and
  `mythos` has `src/ZirenShrinkVerifier.sol` (a 66-line adapter) + a vendored
  copy of the upstream sources in `vendor/ziren-shrink-verifier/` (20 files, 2,953
  lines). Neither pins a shared address today.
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
      "chainIds": [1, 8453, 42161],         // chains where it is live (absent = not deployed there)
      "codeHash": "0x…",                     // keccak256(runtime) — the trust anchor
      "source": "ziren-shrink-verifier@<rev>",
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
2. **Pinned by code hash.** `deploy check` verifies `keccak256(runtime)` at the
   registry address equals `codeHash`; a mismatch is `drifted (canonical code)`.
   A verifier is authorization-critical: its code hash *is* the trust anchor
   (the same property `tacit`'s `ZirenBlockVerifier` uses: the chain checks the
   verifier's code hash).
3. **One canonical deployment covers the link.** A consumer references it; it
   does not deploy its own. If a consumer needs a *different* profile (another
   `programVKey`, another proof system), that is a different contract, not a
   second copy of the same one.

---

## 3. Unify: the Ziren hash-based verifier (first, and the pattern)

**Target.** The upstream Ziren compact-shrink verifier is a stateless verifier
of `(programVKey, proofPacket, expectedOutputDigest)`; the generated profile
(`NativeTerminalVerifier` + immutable Yul kernels) is 43 contracts, deployed as a
set. One such set, deployed once by CREATE2 from its (chain-independent) build,
is the canonical instance; the two adapters (`attest`'s and `mythos`'s) both call
it.

Three things to reconcile (they are the reason there are two copies today):

1. **The two adapters differ in shape, not in verification.** `attest`'s calls an
   `IZirenCompactShrinkTerminal.verify(programVKey, wire, outputDigest)`
   (`view returns bool`); `mythos`'s calls an `IZkVerifier.verifyProof(programVKey,
   publicValues, proofBytes)` (reverts on invalid). The canonical terminal is
   the upstream `verify(bytes32,bytes,bytes32) returns (bool)`; both adapters
   call it with their own argument mapping (both compute `sha256(publicValues)` —
   `attest`'s `sha256(batchDigest)` is exactly that). So unification is: pick
   the terminal's one signature, and let each consumer keep a thin adapter that
   maps to it. **No consumer changes its own interface.**
2. **The two copies of the vendored sources.** `mythos` vendors the upstream
   (`vendor/ziren-shrink-verifier/`, 20 files) and `attest` calls a terminal
   built from it. The vendored copy stays (it is the audit artifact); the
   *deployment* is one.
3. **The deployment procedure.** `scripts/build-native.py` + `compile-machine.py`
   produce the 43 contracts per profile; a single deploy script deploys the set
   via CREATE2 (chain-independent build → same address on every chain), then the
   canonical terminal at a fixed address. `eth/attest`'s README records the
   measured gas (141M deploy / 15.3M verify) and the pinned `programVKey`
   `0x00a7da8129a96e35b4dc920850114baed780d22f19b890a1717cb6f0edeb1e70`.

**Deliverable.** A canonical Ziren instance address in `eth/deploy/canonical.json`,
the two adapters pointed at it (constructor default = the registry address), and a
`deploy check` assertion that `keccak256(runtime)` matches the registry's
`codeHash`.

---

## 4. Research: existing third-party deterministic deployments we can use

Research date 2026-12-28. For each candidate: what it is, whether it is already
deployed at the same address across the chains we use, and whether we can point
at it instead of deploying our own.

### 4.1 Deployment factories (no need to deploy a factory)

| candidate | address | state | verdict |
| --- | --- | --- | --- |
| **EIP-7997 deterministic factory** (Arachnid proxy) | `0x4e59b44847b379578588920cA78FbF26c0B4956C` | 69-byte runtime, same on every EVM chain; already our factory | **use it** (already is); `deploy` checks its runtime fail-closed |
| **CreateX** | `0xba5Ed099633D3B313e4D5F7bdc1305d3c28ba5Ed` | broad chain coverage (createx.rocks); CREATE2/CREATE3 + permissioned deploy guards | **candidate** if we need CREATE3 without our `Batcher`; otherwise redundant (our factory covers CREATE2; the Batcher covers CREATE3 and is assembly + halmos-proven) |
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
| **tacit's `ZirenBlockVerifier`** | Third-party, checks a Ziren verifier **by code hash** — a useful precedent for the code-hash pin, not a deployment we can reuse (`z0r0z/tacit`, unrelated program). |
| **drand/BLS preinstalls (MegaETH), vlayer, stellar-risc0** | chain-specific or unrelated; not reusable as a canonical *EVM* verifier. |

**Conclusion of the research:** among existing third-party deterministic
deployments there is **no** hash-based Ziren verifier we can point at (the
pairing-based gateways exist but are excluded by the hash-based rule, and they
are Sepolia-only for Ziren anyway). What we *can* reuse are the **factories**
(EIP-7997 — already ours) and a handful of **canonical singletons** the link
already references (Multicall3, EntryPoint v0.7, Permit2 if used). So:

- record the reused ones in the registry (do not redeploy),
- deploy the Ziren compact-shrink verifier **once** and point both adapters at it,
- refuse the Groth16/Plonk gateways explicitly (the hash-based rule), recorded so
  the question is not reopened.

---

## 5. The registry + check (in `eth/deploy`)

- `canonical.json` (`mythdao-deploy.canonical.v1`) — the record (`address`,
  `chainIds`, `codeHash`, `source`, `license`, `stateless`, `deployer`).
- `canonical check` — a new CLI verb: for each entry and each chain in
  `chainIds`, read `eth_getCode` at `address`, assert `keccak256(runtime)` equals
  the recorded `codeHash`; a chain where the address has no code prints
  `missing on <chainId>` (fail closed if the manifest says it should be there).
  (Reuses the same fail-closed `deploy check` pattern as the factory check.)
- `canonical deploy` — the one-time CREATE2 deployment of a set from its
  chain-independent build (Ziren: 43 contracts), writing the address + code hash
  into `canonical.json`.
- Consumers (`attest`'s adapter, `mythos`'s adapter) take the registry address as
  their default constructor arg, so a new deployment of a consumer does not
  redeploy the verifier.

## 6. Per-repo dispositions

| repo | change |
| --- | --- |
| `eth/deploy` | `canonical.json`, `canonical check`, `canonical deploy`; `deploy check` gains a code-hash assertion for a contract whose manifest names a canonical entry |
| `eth/attest` | `ZirenCompactShrinkAttestationVerifier`'s `terminal` defaults to the registry address; its `programVKey` stays the aggregator guest's vkey; no redeploy of the verifier |
| `mythos` | `ZirenShrinkVerifier` / `ZkHandler`'s verifier default to the registry address; the vendored sources stay the audit artifact |
| `eth/autolift` | Multicall3 entry recorded (already delegatecalls `0xcA11…CA11`); no change |
| `eth/wallitify` | EntryPoint v0.7 entry recorded; no change |
| consumers of the Groth16/Plonk gateways | **none** — `deploy`'s own rule (PLAN-deploy R-4: no RAILGUN, hash-based only) already excludes them; recorded |

## 7. Milestones

| id | milestone | done when |
| --- | --- | --- |
| C-1 | **the registry** — `eth/deploy/canonical.json` (schema + the reused singletons: Multicall3, EntryPoint v0.7), `canonical check` (code-hash assertion per chain, fail closed), node tests | `canonical check` passes against the chains where the singletons are live; a wrong code hash fails |
| C-2 | **the canonical Ziren instance** — build the 43-contract set from a pinned upstream rev, CREATE2-deploy it once (address recorded), `canonical deploy` + the code-hash pin | the address in `canonical.json`; `canonical check` green; `eth/attest`'s measured verify (15.3M) reproduced through the registry address |
| C-3 | **point the two adapters at it** — `attest`'s `ZirenCompactShrinkAttestationVerifier` and `mythos`'s `ZirenShrinkVerifier` default to the registry address | both repos' tests green with the registry address; no per-project verifier deploy remains |
| C-4 | **the research record** — `eth/PLAN-canonical-deployments.md` §4 (this doc) + the "why not RISC Zero router / Ziren gateway" note in `eth/deploy`'s README | recorded, so the question is not reopened |

## 8. Open questions

- **Which chains does the canonical Ziren instance need?** The registry's
  `chainIds` should be the chains where a consumer (attest hub or mythos core) is
  live; a CREATE2 build from chain-independent initcode gives one address on any
  chain added later without a redeploy of the *set* (the factory makes a fresh
  CREATE2 at the same address).
- **The 43-contract set's address stability.** Each module is immutable and
  deployed by CREATE2 from its own build; the set is deterministic. Confirm the
  build is reproducible (`compile-machine.py` + `build-native.py` with the
  pinned solc) so the code hash matches across machines.
- **Whether `NativeTerminalVerifier` (the generated entry) is itself the
  canonical terminal, or a tiny wrapper exposing the unified `verify(bytes32,
  bytes, bytes32)`** — the upstream entry already exposes `verifyProof(programVKey,
  publicValues, proofBytes)`; the adapters map to it.
- **`canonical deploy` vs a foundry script**: a forge script with the deploy
  tool's state file is the existing pattern; the registry write is the new part.
