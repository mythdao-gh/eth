# PLAN: generic proof batching and attestation

Status: **implemented (generic layer) · 2026-12-25**

Built in `eth-utils/attest/`: contracts (hub, gate, Ziren + leanVM adapters),
canonical digest in Solidity/JS/Rust (pinned cross-language vector), and the
Ziren aggregate-proof guest/host (two inner proofs verified through the
deferred-proof syscall; aggregate proof generated and natively verified;
409,379 instructions; committed batch digest matches). The hub-backed
messaging gate is in `@mythdao/messaging` (`hubProofGate`). Also done: the leanVM adapter passes a **real** stage-3 fixture end-to-end
(`relaned/tools/risc0-verify/evm/test/AttestAdapter.t.sol`: real
`Stage3Verifier` + 145 KB `s3_stmt.bin`, accepts the proven statement, refuses
any other). `ZIREN_SHRINK=1` produces, natively verifies, and exports the aggregate's
compact-shrink (Keccak-256/WHIR) proof: 398,338 bytes, ~48 min, public values
exactly the 32-byte batch digest, `sha256(batchDigest) = 0x0f04a712…b7f2195`
(`eth-utils/attest/vectors/aggregate_shrink.bin`). **On-chain verification done (2026-12-25):** built the hash-based terminal
(ProjectZKM/OPSuccinct `ziren-shrink-verifier`, 37 kernels + WHIR tail +
closing, 43 contracts, 141,407,940 gas deployment) at the matching Ziren
`a9322c2` revision and verified the aggregate packet on capped Osaka Anvil:
**15,315,571 gas** one transaction (91.3% of the EIP-7825 cap, fits mainnet,
tx `0x35821a27…bbec`). The terminal's accepted `outputDigest` is exactly
`sha256(batchDigest)` — what the attestation adapter computes. Negative checks
on the same deployment: tampered packet, wrong `programVKey`
(`WrongProgramVKey`), and wrong `outputDigest` all revert.

One generic, messaging-agnostic proof attests a *set of statements*. Each
statement is a claim some proof system has already proven (a Ziren batch
validation, a leanVM-proven risc0 STARK, a K-2 sender proof). A single outer
proof says "all of these statements verify", and an Ethereum contract records
the set as attested. Consumer contracts — including the messaging contracts —
trust the hub. Users submit through one shared batcher, so on-chain observers
see the batcher, not the individual provers: attribution gets harder for free.

## 1. The model

```
                     user A ─┐
                     user B ─┼─►  Batcher (one for every proof type)
                     user C ─┘         │
                                       │ collects statements:
                                       │   statement = (programId, statementDigest)
                                       ▼
                    ┌──────────────────────────────────────────┐
                    │  aggregator guest (pluggable backend)    │
                    │   for each inner proof: verify()          │
                    │   commit: batchDigest = H(ids, sorted)    │
                    └──────────────────────────────────────────┘
                                       │ one outer proof (Ziren compact shrink
                                       │ now; leanVM stage-3 / others later)
                                       ▼
   Ethereum:  AttestationHub.attest(batchDigest, statements, attestation)
                 │  IAttestationVerifier.verify(batchDigest, attestation)
                 │  records each statementId as attested
                 ▼
   consumers:  isAttested(programId, statementDigest)  ── or ──
               AttestationGate._requireAttested(...)
               messaging ProofGate / GroupRegistry (optional)
```

Nothing in this is messaging-specific. Messaging is the first consumer.

## 2. Data model

- **programId** (`bytes32`): identifies the proof backend + program. For Ziren
  it **is** `programVKey` (`vk.bytes32()`, the 8 KoalaBear words of
  `hash_u32()` folded base 2^31) — the same value the on-chain terminal takes,
  so the hub key, the adapter's `programVKey`, and the verifier argument are
  one identifier. (An earlier design used `keccak256("ziren:vk:" || programVKey)`;
  unifying on the vkey removed a translation step and a class of mismatch bugs.)
  For leanVM stage-3, the three fixed roots; any backend defines its own.
- **statementDigest** (`bytes32`): the digest of the statement the inner proof
  attests to. Ziren: `sha256(committed public-values body)`; leanVM: the
  public input's 32-byte digest.
- **statementId** = `keccak256(abi.encode(programId, statementDigest))`.
- **batchDigest** = `keccak256(abi.encode(BATCH_DOMAIN, sorted(unique(statementIds))))`
  with `BATCH_DOMAIN = keccak256("mythdao.attest.batch.v1")`. Sorting and
  deduplication make the digest a set commitment: a batcher may add, drop
  nothing silently (the hub checks the supplied set hashes to the proven
  digest), and two batches over the same set agree.

## 3. Contracts (`eth-utils/attest`)

- `IAttestationVerifier.verify(bytes32 batchDigest, bytes calldata attestation) → bool`
  — the pluggable seam. One deployment per backend; the hub holds one or a
  list keyed by program domain.
- `AttestationHub` — the registry.
  - `attest(bytes32 batchDigest, Statement[] calldata statements, bytes calldata attestation)`:
    verifies through the configured `IAttestationVerifier`, recomputes the batch
    digest from `statements` (so the proven set is exactly what is recorded),
    marks every `statementId` attested with the batch digest and attestor.
  - `isAttested(bytes32 programId, bytes32 statementDigest) → bool`.
  - `verifier` is owner-configurable (a new backend is a config change, as
    with K-4's verifier config).
  - Attestations are append-only and idempotent (re-attesting the same id is a
    no-op write / event only on first).
- `AttestationGate` — a base for consumer contracts:
  `_requireAttested(hub, programId, statementDigest)`.
- Adapters:
  - `ZirenCompactShrinkAttestationVerifier(terminal, aggregatorProgramVKey)` —
    maps `batchDigest` to the aggregator's Ziren public-values digest
    (`sha256(commit_slice(batchDigest))`) and calls
    `terminal.verify(aggregatorProgramVKey, wire, outputDigest)`.
  - `LeanVmStage3AttestationVerifier(verifier, s3Root, s2Root, s1Vk)` — maps
    `batchDigest` to stage-3's two public inputs
    (`pubIn = split(keccak256(iv_sc || pi))` as the relaned agent recorded)
    and calls `verifyStage3(...)`. The vendored leanVMSolidity contracts and
    the prover pipeline stay in `relaned`; this adapter only needs the
    verifier's call surface.

## 4. Aggregator guest (Ziren first)

`eth-utils/attest/rust/attest-ziren-guest`:

1. read `Vec<Statement { program_id: [u8;32], statement_digest: [u8;32] }>`
   and the inner proofs via the deferred-proof stream
   (`zkm_zkvm::lib::verify::verify_zkm_proof` with the `verify` feature; the
   recursion layer checks the carried proofs, the guest syscall folds each
   `(vk_digest, pv_digest)` into `DEFERRED_PROOFS_DIGEST`).
2. canonicalise: sort statement ids, drop duplicates.
3. `commit_slice(&batch_digest)` (raw 32 bytes, no bincode prefix — the
   public-values digest is then `sha256(batch_digest)`).
4. The host builds the stdin with the statement list plus each inner compressed
   proof (`stdin.write_proof(proof, vk)`), executes, and (optionally) proves.

A **pluggable** aggregator means any backend can produce the outer proof as
long as it commits the same 32-byte `batchDigest`: the hub only sees
`IAttestationVerifier`.

## 5. Testing and staging

1. Solidity: hub + canonical digest + adapters against mocks; cross-language
   digest vectors shared with the JS helper and the Rust guest.
2. Rust: guest executes over two inner proofs (deferred verification) and
   commits a batch digest equal to the JS/Solidity vector; prove + verify
   natively.
3. On chain later: compact-shrink the aggregator proof and verify it through
   the measured Ziren terminal on Anvil (same path as K-1).
4. leanVM backend: the relaned agent's stage-3 verifier is the production
   hash-based alternative for `IAttestationVerifier`; the adapter is tested
   with a mock stage-3 until a fixture from the leanVMSolidity prover is
   wired.

## 6. Messaging integration (future config)

- `@mythdao/messaging` `ProofGate` gains a hub-backed implementation: instead
  of verifying a wire directly, it asks `hub.isAttested(programId,
  statementDigest)` where `statementDigest` is the K-4 statement digest
  (`sha256(encodeBatchStatement(...))`). Deployment without a hub keeps today's
  committed-list behavior.
- `GroupRegistry` can gain an optional `(hub, programId)` config so
  `commitFullBatch` requires the K-1 statement attested; zero config keeps
  the current path. This is the "consumers can trust it" step.

## 7. Non-goals

- No messaging-specific logic in the hub or the generic aggregator.
- No new proof system: the aggregator proves in whichever backend is chosen
  (Ziren compact shrink now; leanVM stage-3 verified in relaned).
- No claim of attribution resistance beyond what the batcher gives: users who
  need more can use a larger shared batcher; the design does not pretend to
  hide timing.
