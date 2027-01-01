# PLAN: clear signing — nested preimages, descriptive DSL, on-device interpretation

Status: **DRAFT v1 — for review** · 2026-12-30 · scope: new package `eth/preimage`
(`mythdao-gh/preimage`) + `eth/clearsign` (`mythdao-gh/clearsign`) + interpreters in
Rust/Solidity/Lean + UI integration (floret, pico-evm, the websites' contract pages)

**One-line:** a signer must be able to *see* what it signs. This plan builds the
missing half of that: a **self-describing nested preimage** encoding any data a
signature commits to (a calldata, an EIP-712 message, a flow, a struct), a **DSL
that says what the preimage means** (written by the contract that enforces it and
asserted *by hash* on-chain), an **on-device interpreter** that renders the DSL
against the preimage, and **ERC-7730 / EIP-712 compatibility** so existing
descriptors and typed data work unchanged. The DSL is interpreted by the same
small interpreter implemented in Solidity (for the on-chain assertion), in Rust
(on the device), and modelled in Lean (the proof).

---

## 0. What exists today (measured 2026-12-30)

### 0.1 The signing surfaces and what a signer can currently see

| where | signs | what the signer sees today |
| --- | --- | --- |
| `floret` (`src/modules/eip1193.js`, `ethereum.js`) | `eth_sign`, `personal_sign`, `eth_signTypedData*`, `eth_signTransaction`, `eth_sendTransaction` | the raw hex or the raw EIP-712 JSON — the wallet host signs a **digest** and displays it as a hex blob |
| `floret` `src/txtx` (`SPEC-txtx.md`) | a rewritten tx (`toUserOp`, `toSafeCall`, `viaErc8009`) | the rewrite shape, not the semantics of the inner calldata |
| `floret` `src/runtime/user-activation.js` | (gating) | a user-activation gate, not a meaning check |
| `eth/flow/src/FlowDeflator.sol` | a GKE1-I `InflatedFlow` (typed-data-only) | the flow's *declared types + string values* are on-chain, so `FlowDeflator` re-encodes and executes — but there is no on-device renderer; a wallet shows the 712 JSON |
| `eth/encoding` (`encode.ts`, `inflate.ts`) | GKE1 flows | `inflate` decodes `$abi`/`$bytes` to typed calls and fails on undecodable blobs — the closest thing to "must-review data" today |
| `eth/contract-api/src/core/flow.ts` | GKE1 steps (`call`, `await`, `sign712`) | typed steps; `sign712` shows the raw typed data |
| `eth/refuje/src/RefujeSigner.sol` | WOTS+C preimages `keccak256(abi.encode(priv, i))` | raw hashes; the preimage format is implicit in the contract |
| `pico-evm` (device EVM) | EVM bytecode | the bytecode is the program; it has no notion of a *description* |
| `magma` (`magma2/docs/bytecode-spec.md`, `formal/magma/MagmaSpec/Machine.lean`) | Magma ISA | an op `0x07 HASH` over registers and a Lean model with a `hashParts` extern — a **formal-model precedent** for an interpreter, not a clear-signing system |

### 0.2 What is missing (the gap this closes)

1. **No encoding for "what this hash commits to".** A signature commits to a
   digest; the preimage is an opaque byte blob (calldata) or a JSON message.
   Nothing lets a signer walk a *nested* preimage as a tree.
2. **No on-chain statement of meaning.** Contracts assert digests; nothing
   associates a digest with a *machine-readable description* that a device can
   interpret, and nothing lets the contract state that association in a way the
   device can trust (by hash, not by a mutable registry).
3. **No shared interpreter.** ERC-7730 descriptors exist in the abstract but
   nothing here interprets them on-device, and there is no compact DSL of our
   own that a device (pico-evm, a browser, a chain fallback) can run.
4. **No proofs.** The workspace's formal-methods precedent (`magma2`'s Lean
   `MagmaSpec` + generated `Step.lean` + conformance traces; `pico-evm`'s
   `docs/plans/lean-proof-tasks`) is the template for proving an interpreter
   correct — nothing like it exists for a display/decoding interpreter.

---

## 1. Requirements

- **R-1 — nested preimage encoding (with hash references).** A preimage is a
  **tree** with three node shapes: a *raw bytes* node (initial byte `0x00`, a
  length, then the bytes), a *hash-of-parts* node (any other initial byte, a
  length, then that many nested nodes concatenated), and a *hash reference*
  (`0xFF` then a 32-byte hash whose preimage is supplied as a side preimage set).
  Decoding yields the tree, not a flat blob; hashing a node is defined so the
  digest the chain asserts is a function of the tree. **A path can descend
  through a hash reference** — the interpreter dereferences (verify the looked-up
  preimage hashes to the reference) and continues parsing.
- **R-2 — a DSL that says what it means.** A DSL (a small typed term language)
  describes the meaning of a preimage's nodes in display terms (labels, units,
  intents, interpolations, checks). **The enforcing contract asserts the hash of
  the DSL**; the device interprets the DSL against the preimage. The contract
  does not render anything — it pins the description. **The DSL also carries a
  `descriptorOf` predicate the contract verifies as the transaction runs**: a
  signature made under a *different* (friendlier) descriptor fails, because the
  contract re-checks the descriptor hash on-chain at the entry point, and the
  signed digest covers the descriptor hash.
- **R-3 — ERC-7730 and EIP-712 compatibility.** An existing ERC-7730 descriptor
  (v2: `context`/`metadata`/`display.formats`, path references `#`/`$`/`@`,
  formatters `tokenAmount`, `addressName`, `enum`, `date`, `calldata`…,
  `interpolatedIntent`) must be usable as a DSL *source*: either compiled into
  the DSL or interpreted natively. EIP-712 typed data must be decodable by the
  same preimage tree (struct → hash-of-parts), so `signTypedData` gets a clear
  display from the same machinery.
- **R-4 — interpreters in Rust and Solidity with Lean proofs.** One DSL
  semantics implemented in Rust (the device/interpreter side) and in Solidity
  (the on-chain assertion side), with a Lean model that proves the two agree
  (the `magma2` pattern: DSL → generated opcode table + `step`, hand-written
  machine model, conformance traces replayed in Lean) — and proofs of the
  properties the signer relies on (decoder totality/termination, render soundness,
  no-hash-confusion, preimage-tree injectivity, hash-reference dereference
  soundness, nesting soundness).
- **R-5 — integration.** UIs (floret wallet host, pico-evm when free, in-page
  frontends on the websites contract pages) and contracts (a helper library used
  in every contract here: assert the DSL hash + expose the preimage/DSL pair).

---

## 2. The nested preimage (R-1)

### 2.1 The encoding

A preimage is a byte string decoded into a **tree**:

```text
node :=
  0x00 ‖ len ‖ bytes          -- raw bytes (len = uvarint / u64 LE? see §2.2)
  0xFF ‖ H32                  -- hash reference: an opaque hash, its preimage is NOT here
  b    ‖ len ‖ node_1 … node_n -- b != 0x00, b != 0xFF: hash-of-parts; len = n (segment count)
```

- **First byte `0x00`** ⇒ raw bytes: the following length is the byte count and
  the payload follows verbatim. This is the leaf.
- **First byte `0xFF`** ⇒ a **hash reference**: a 32-byte hash whose preimage is
  supplied elsewhere (a preimage *set* / side table, see §2.4). Its hash **is**
  the value (`hash(hashRef(h)) = h`) — so a payload can commit to a huge or
  recursive structure without inlining it, and a path can descend through the
  reference once the preimage is available.
- **Any other first byte `b`** ⇒ a composite: `b` is the *domain tag* (so
  different kinds of composites can never collide), the length is the **number
  of nested segments**, and the segments are concatenated in order. Each segment
  is itself a node (leaf, hash reference, or composite), so nesting is arbitrary.
- The tag byte is kept in the hash: a leaf and a composite of the same bytes
  hash differently, and two composites with different tags hash differently.

```text
hash(leaf(0x00, bytes))        = H(0x00 ‖ len ‖ bytes)
hash(hashRef(h))               = h
hash(composite(tag=b, parts))  = H(b ‖ len ‖ hash(parts[0]) ‖ … ‖ hash(parts[n-1]))
```

The **digest the chain asserts** is the root hash of the tree. Given the
preimage, the device recomputes it and checks it equals the asserted digest
before interpreting — a wrong preimage is rejected, not rendered.

### 2.2 Length and count encoding (to decide in review)

Two candidates, both unambiguous:

- **A — `uvarint` (LEB128)**: compact, streamable, self-delimiting; a decoder
  must bound the length against the input size (a `len` larger than the
  remaining bytes is invalid, not a large allocation).
- **B — fixed `u64` little-endian**: 8 bytes, simpler to model in Lean and to
  assert in Solidity (no varint loop in the on-chain helper), at +7 bytes per
  node.

**Recommendation: B for the hash (fixed width, cheap in Solidity) and A is
allowed for a *wire* form that is expanded to the tree before hashing.** The
canonical hash form pins one width so no two encodings hash the same tree.

### 2.3 Why this shape serves the rest

- A **calldata** is `composite(tag=0x01, [selector(leaf), args…])`.
- An **EIP-712 struct** is a composite whose parts are its encoded fields (in
  EIP-712 type order), so the same tree holds both.
- A **flow** (GKE1) is a composite of its steps; a **WOTS+C preimage** is a leaf.
- The DSL (§3) addresses nodes by **path** (like ERC-7730's `#.a.b.[0]`), which
  is exactly a walk down the composite's segments.

### 2.4 Hash references: paths dereference a hash and continue

A hash reference (`0xFF ‖ H`) lets a preimage commit to a structure without
inlining it. The interpreter is given a **preimage set** alongside the root
preimage (a map `H → node`), and **a path that descends into a hash reference
dereferences and continues**: `#.a.b` where `a` is a hash reference looks up
`preimages[hash(a)]`, parses `b` inside that subtree, and so on, to any depth.

- **Dereferencing is verified, not trusted.** The looked-up preimage must hash
  to the referenced `H` (`hash(preimages[H]) == H`) or it is a refusal
  (`BadPreimage(H)`), never a render. A preimage set is just a cache; the hash
  is the authority.
- **A missing preimage is a refusal** (`MissingPreimage(H)`) — the device shows
  the digest and says the preimage was not provided; it never guesses or
  fabricates a label. The signer can supply the preimage out-of-band (a
  QR/dedicated fetch) and re-run.
- **Cycles are refused.** A hash reference to a preimage already on the current
  dereference stack is `HashCycle(H)` (the same rule as the wrapper walk in
  `eth/swap`); a repeated non-cyclic reference is fine.
- A **signed payload can therefore commit to a large structure** (a `Step[]`
  route, a flow, a nested struct) by hashing its root and carrying only the
  small outer tree; the display walks into whichever subtree the signer needs.

---

## 3. The DSL: what the preimage means (R-2)

### 3.1 What the DSL is

A small typed term language with one job: **describe how to display the nodes of
a preimage**. It is not a general programming language and cannot compute hashes
or call contracts — it can only **reference** hashes (dereference a verified
preimage, §2.4) and **embed** other descriptors (§3.4).

```text
descriptor :=
  { version: u16
  , root: path                    -- which node the description starts at
  , types: [type]                 -- reusable field descriptions (shared)
  , format: format }              -- the display for the root

format :=
  { intent: text                  -- "Send", "Approve", "Wrap"
  , intentInterpolated: text?     -- "Send {amount} to {to}" (ERC-7730-style)
  , fields: [field] }

field :=
  { path: path                    -- #.to, #.args.[0], @.value, $.meta.const
  , type: typeRef                 -- primitive | token | address | enum | list | struct | descriptor
  , params: { … }                 -- type-specific (ticker, decimals, tokenPath, enum map…)
  , descriptor: nested?           -- when type == descriptor, see §3.4 (nesting)
  , visible: always | optional | hidden }

path := root segment*
root := # | $ | @                 -- structured data | descriptor file | container
segment := . name                -- named struct field
         | . [index]             -- array/segment index (negative from the end)
         | . []                  -- every element (a list)
         | . [start:end]         -- **slice**: byte range of a bytes/string leaf,
                                 --   or a range of a composite (inclusive start,
                                 --   exclusive end, either may be omitted/negative)
```

**Slices are part of the path grammar itself** (not only an ERC-7730
formatter), so every consumer (field path, `params` path such as `tokenPath`, a
predicate's argument path, `descriptorOf`'s scope path) accepts a slice
uniformly. Two things this buys:

- **Accurate byte positions/lengths across differing structures.** A digest or
  an address embedded at byte 12..32 of a 32-byte word is `#.args.[0].[12:32]`;
  the same value inside a differently shaped tuple is reached by a different
  path that ends in the same slice. The interpreter renders the slice (and,
  with the `sliceView` param, the range itself — `bytes 12–32 of arg 0` — so the
  reader sees the position, not only the value).
- **`len(path)`** is a value formatter: the byte length of a leaf or the element
  count of a composite, so a `bytes` field's length can be displayed and
  checked without decoding it.

`typeRef` is a **closed** set (R-4 keeps it small so Solidity can interpret the
same tree): `uint`, `int`, `address`, `bool`, `bytes`, `string`, `token` (with
`decimals`/`ticker`), `date`, `enum`, `amount`, `struct`, `list`, `descriptor`
(the nested form, §3.4). That is a subset of ERC-7730's formatter list (§4
compiles the rest into leaves or rejects).

### 3.4 Nesting: embedding another contract's DSL, even dynamically

A `descriptor`-typed field **embeds another DSL** into an entry. Three forms:

1. **Inline** `nested: descriptor`: a full nested `descriptor` value inside the
   field, interpreted against the node's subtree (or the dereferenced preimage
   when the node is a hash reference) — the root descriptor composes its cell's
   display.
2. **By contract** `nested: descriptorOf(scope)` where `scope` is an address or
   a **path** resolving to one (the same scope rule as §3.2): the nested
   descriptor is that contract's pinned `descriptorHash()` — verified
   `H(nested) == descriptorHash()`, never trusted by who sent it.
3. **Dynamic via data** `nested: descriptorOf(#.target)` or
   `nested: descriptorByHash(#.descriptorHash)`: the **data names** which
   descriptor applies. `descriptorOf(path)` reads the contract `path` resolves
   to and uses its pinned `descriptorHash()`; `descriptorByHash(path)` reads the
   32-byte hash at `path` and requires the interpreter to have the descriptor
   whose `H(dsl)` equals it (from the same preimage-set discipline as §2.4 — a
   missing one is `MissingDescriptor(hash)`, not a guess).

In all three forms the nested interpretation is the **same interpreter
recursively**: a nested descriptor is checked by its own hash (`descriptorOf`
point) and its own predicates, and its fields are drawn from the nested node —
which is how a route step, a flow call, or a contract's calldata embedded in a
larger signed payload gets its own clear display instead of an opaque blob. A
nesting cycle is refused (`DescriptorCycle(scope)`), matching §2.4's hash-cycle
rule. The depth is bounded only by gas (the same "no cap" choice as §2.4) and
by the caller-supplied descriptor availability.

### 3.2 Semantic checks the DSL may state (the "meaning" part)

Beyond labels, the DSL states **predicates the device must show as true or
refuse**:

- `eq(pathA, pathB)` — two nodes must be identical (e.g. `amountOutMinimum` is
  what the user saw);
- `sentinel(path, value)` — a node must equal a constant (e.g. `deadline == 0`
  means "no limit", shown as such);
- `units(path, symbol, decimals)` — display scaling;
- `domain(tagExact = 0x01)` — the root must be this composite kind;
- **`descriptorOf(scope)`** — the descriptor being interpreted must be the one
  the named contract pins. `scope` is **`this`**, a **contract address
  literal**, or — **path-bindable** — a **path** into the data whose node
  resolves to a contract address (the data itself names the contract whose
  descriptor applies, e.g. a route step's target). The predicate does **not**
  carry the hash value; it names the contract and the interpreter looks the
  pinned hash up (`descriptorHash()` on that contract, or the chain-side
  `PreimageLib` constant the contract reads). The check is
  `H(this DSL) == pinnedDescriptorHash`, run **both** on the device (before
  rendering) and in the contract (as the transaction executes, §3.3). A path
  scope that does not resolve to an address is a refusal (`BadScope`), never a
  guess.

  Naming the contract rather than embedding the hash is deliberate: a DSL that
  contained its own hash would have to solve `H(dsl) == hash-in-dsl` (a fixed
  point) — infeasible. Naming the source keeps the descriptor content free and
  the check total.
- **`digestOf(path, what, target)`** — a digest **in the data** must be that of
  a **contract**: `what ∈ { codeHash, descriptorHash }` and `target` is a
  contract address (literal or a path resolving to one). The interpreter reads
  the contract's identity (`codeHash` from the chain, `descriptorHash()` from
  the contract) and checks the digest at `path` equals it, so the signer can
  confirm that the digest the call references is really that contract's — and a
  contract can re-check the same at its entry point (§3.3). This is how a
  signed payload that embeds a target's code hash / descriptor hash is pinned
  to the expected contract rather than trusted as an opaque 32-byte value.

A descriptor whose predicates fail is **not rendered**: the signer sees the raw
digest and a refusal, never a reassuring label.

### 3.3 The contract asserts the DSL hash — and re-checks it as the tx runs

The enforcing contract does not embed the DSL; it pins **its hash**:

```solidity
// IPreimageDescriptor (in eth/clearsign):
interface IPreimageDescriptor {
    /// The descriptor hash this contract pins (no owner, no upgrade path).
    function descriptorHash() external view returns (bytes32);
    /// Optional: the descriptor bytes' discovery hint (IPFS/URL); content is
    /// still verified by `H(dsl) == descriptorHash()`.
    function descriptorURI() external view returns (string memory);
}
```

and the transaction itself carries `(preimage, dsl)` or references them. Two
shapes (both supported):

1. **Inline**: the call includes `preimage` and `dsl` bytes; the contract
   asserts `H(dsl) == descriptorHash()`. The device interprets `dsl` against
   `preimage` and checks the digest; an attacker cannot substitute a friendlier
   DSL because the hash would not match.
2. **Registry-backed**: the contract pins `descriptorHash()`; the device fetches
   the DSL from IPFS/its copy and verifies `H(dsl) == descriptorHash()`; no
   registry is trusted for the content, only for discovery.

**Re-checked on-chain as the transaction goes.** A contract that clear-signs
verifies its descriptor at its entry point, not merely offline:

```solidity
// in the entry point, before the effect:
PreimageLib.requireDescriptorFor(dsl, address(this));         // descriptorOf(this)
PreimageLib.requireDescriptorFor(dsl, otherContract);         // descriptorOf(other)
PreimageLib.requireDescriptorFor(dsl, targetFromPath);        // descriptorOf(path)
PreimageLib.requireContractDigest(preimage, path, what, target); // digestOf(path, what, target)
```

`requireDescriptorFor` reverts `DescriptorMismatch(expected, got)` on a
mismatch and `requireContractDigest` reverts `DigestMismatch(path, expected,
 got)`; both are in the `PreimageLib` helper (§6.1). So a signature produced
under a *wrong* descriptor does not merely look wrong — the contract refuses
the call. And a digest in the data that names a contract must be that
contract's own (code hash or descriptor hash), verified at signing and again at
entry.

Two independent bindings make "signing with the wrong descriptor fails":

- **the signed digest covers the descriptor hash** — the digest the signer
  signs includes `H(dsl)` (the preimage digest binds the descriptor, or the
  EIP-712 domain does), so a substituted descriptor produces a signature the
  contract never accepted; and
- **the entry point re-checks `H(dsl) == descriptorHash()`** — even a validly
  signed `(preimage, otherDsl)` reverts `DescriptorMismatch` because the
  contract pins the one descriptor it will accept.

A **cross-contract** descriptor works the same way: `descriptorOf(other)` names
another contract whose `descriptorHash()` is the pinned one — several contracts
can share one descriptor by each pinning the same hash (or one pinning the
other's), and changing any pin is a new hash, hence a new signed thing.

The **descriptor hash is the whole trust anchor**: no owner, no upgrade path.
Changing a contract's DSL changes the hash it asserts (via a governance
parameter, per the existing `IGovernanceAuthority` seam — which means a new
hash to review, not a silent swap).

---

## 4. ERC-7730 and EIP-712 compatibility (R-3)

- **ERC-7730 v2 → DSL.** A *compiler* (`compiler/erc7730-to-dsl`) reads a
  descriptor (schema `erc7730-v2`), resolves `includes`, matches the function
  signature to a selector, maps paths (`#`, `$`, `@`, slices), maps formatters
  to `typeRef`s: `tokenAmount`→`token`, `addressName`→`address`,
  `enum`→`enum`, `date`→`date`, `calldata`→`struct` (nested descriptor),
  `amount`→`amount`, and compiles `interpolatedIntent` into the DSL's
  `intentInterpolated`. Unsupported formatters are a **compile error**, not a
  raw pass-through — a descriptor that uses a formatter we cannot render is not
  silently half-rendered.
- **The DSL is a superset of what ERC-7730 v2 needs for our contracts**, and
  the compiler is the test gate: the ERC-7730 corpus (the registry's own
  descriptors) must compile and round-trip.
- **EIP-712.** Typed data is converted into the preimage tree: a struct is a
  composite whose parts are the field encodings in `types` order; `bytes`/
  `string` are leaves; arrays are composites of their elements. The 712 domain
  becomes a `@`-rooted part (like ERC-7730's container values). This lets
  `eth_signTypedData*` clear-sign through the same interpreter and the same DSL.
- **Two roots, one interpreter**: `root` is `#` (structured data, ERC-7730) or
  `@` (container: the transaction's `to`/`value`/`chainId`); the DSL's path
  syntax matches ERC-7730's exactly (dot notation, `[index]`/`[start:end]`
  slices).

---

## 5. Interpreters and proofs (R-4)

### 5.1 One semantics, three implementations

A single **DSL-IR** (the compiler's output, a tiny opcode/term table) is the
source of truth — the `magma2` pattern:

| artifact | role |
| --- | --- |
| `spec/dsl.md` + `spec/ir.md` | the normative grammar and the IR opcode table |
| `rust/` (a `no_std` crate, `#![no_std]` so pico-evm can link it) | the device interpreter: decode preimage, verify digest, walk the DSL (hash-reference dereference, slices, nested descriptors), render a display tree |
| `solidity/` (`PreimageLib.sol`, `DslHash.sol`) | the on-chain side: encode/decode the tree, hash a node, assert a DSL hash — the **helper library used in every contract** |
| `lean/` (`DslSpec/`, `DslProofs/`) | the Lean 4 model: machine model hand-written, opcode table + `step` **generated** from the IR, `run` fuel-bounded, conformance traces replayed (`lake exe dsldsl-check traces`) |

The Lean model reuses the `magma2` shape exactly (`MagmaSpec/Machine.lean`
hand-written, `Step.lean` generated, `MagmaProofs/Basic.lean` proved invariants,
`traces/` from the Rust evaluator with the oracle table replayed in Lean). The
`Env` externs abstract the hash (to be modelled as a random oracle in later
proof work, exactly as magma's ADR-1 says) and the **preimage store** (the
hash-reference dereference lookup, plus the descriptor fetch for nesting): the
model takes both as oracle-like externs so the proofs do not depend on how the
bytes are stored, only that a dereferenced preimage is verified by its hash.

### 5.2 What is proved (Lean), and in what order

1. **Decoder totality + termination** — `decode` on any byte string either
   returns a tree that re-encodes to the same bytes (round-trip) or a typed
   error; no unbounded recursion (fuel/structural recursion on remaining input).
2. **Hash injectivity shape / no confusion** — leaf and composite hashes cannot
   collide *structurally* (different tags), and the tree hash is a function only
   of the canonical form (length width pinned). A hash reference's hash is the
   referenced value itself (no leaf/composite confusion, since `0xFF` never
   collides with `0x00` or another tag).
2b. **Dereference soundness** — every hash-reference lookup returns a preimage
   whose hash equals the referenced `H` (the `BadPreimage` refusal is the
   inverse), a missing one refuses, and a cycle is refused rather than looping
   (dereference is a structural recursion on a decreasing set / stack).
2c. **Nesting soundness** — a nested descriptor is verified by its own hash
   (`descriptorOf`/`descriptorByHash`) and its fields are drawn from the nested
   node; a nesting cycle refuses (`DescriptorCycle`).
3. **Render soundness** — every field the interpreter draws comes from a path
   that exists in the preimage (no invention), and a `visible: always` field is
   never dropped; a failed predicate refuses rather than renders.
4. **Rust ↔ Lean agreement** — the trace replay (`lake exe dsldsl-check`) over
   the exported scenarios (the magma conformance model).
5. **Solidity ↔ Lean agreement on the assertion side** — the Solidity
   `hashNode`/`assertDsl` agrees with the Lean model on the same vectors
   (forge tests with pinned vectors + a differential fuzz against a Rust
   `no_std` build).
6. **Random-oracle hash assumptions** (later, per magma ADR-1) — collision
   resistance of `H` stated as an assumption, not proved.

### 5.3 Gas/size budget (Solidity)

The on-chain helper does **not interpret the DSL**: it only decodes the tree to
recompute the digest and compares `H(dsl)` to the pinned constant. So the
Solidity side is a hash verifier (small, bounded), not a renderer — this is the
whole reason the assertion is *by hash*.

---

## 6. Integration (R-5)

### 6.1 Contracts — the helper library in every contract

`eth/clearsign/src/PreimageLib.sol` (the "helper library used in all contracts
here"):

```solidity
// hash a preimage tree node (canonical) / assert a descriptor
library PreimageLib {
    function hashNode(bytes calldata node) internal pure returns (bytes32);
    function digest(bytes calldata preimage) internal pure returns (bytes32);
    function requireDescriptor(bytes calldata dsl, bytes32 pinnedDslHash) internal pure;
    /// Re-check the descriptor against a contract's pinned hash, as the tx runs.
    function requireDescriptorFor(bytes calldata dsl, address source) internal view;
    /// The descriptor a PATH in the data names (path-bindable descriptorOf).
    function requireDescriptorForPath(bytes calldata dsl, bytes calldata preimage, bytes calldata path) internal view;
    /// A digest in the data must be the named contract's codeHash / descriptorHash.
    function requireContractDigest(bytes calldata preimage, bytes calldata path, uint8 what, address target) internal view;
    /// Read a slice `[start:end]` of a node (accurate byte positions/lengths).
    function slice(bytes calldata preimage, bytes calldata path, uint32 start, uint32 end) internal pure returns (bytes memory);
    /// Dereference a hash reference node against a supplied preimage (verifying hash(preimage) == H).
    function dereference(bytes32 h, bytes calldata preimage) internal pure returns (bytes memory);
    /// The digest a signer signs: binds the preimage AND the descriptor hash.
    function signedDigest(bytes calldata preimage, bytes calldata dsl) internal pure returns (bytes32);
}
```

`requireDescriptorFor(dsl, source)` reads `type(IPreimageDescriptor).descriptorHash()`
on `source` and reverts `DescriptorMismatch(expected, got)` unless
`H(dsl) == expected`. `signedDigest` is the value the signer signs, so the
signature covers the description as well as the data (a substituted descriptor
is a different signed thing, and `requireDescriptorFor` also refuses it on-chain).

Every contract that wants clear signing (flow, swap router, escrow, markets,
wots, …) calls `PreimageLib` at its entry points, declaring
`descriptorHash()` and calling `requireDescriptorFor(dsl, address(this))` before
the effect. A contract with no clear-signing surface keeps working; adding it is
a one-line assert plus the pinned hash.

### 6.2 UIs

| surface | what changes |
| --- | --- |
| **floret** (`src/modules/eip1193.js`, `ethereum.js`, `runtime/wallet-host.js`) | before signing `eth_signTransaction`/`eth_sendTransaction`/`eth_signTypedData*`, fetch/decode the preimage + DSL, run the Rust interpreter (WASM in the wallet host), and render the field list instead of the raw digest. `eth_sign` on a digest with a known preimage shows the meaning; with none, shows the digest (no invention). |
| **pico-evm** (device EVM) | the same `no_std` Rust interpreter links into the firmware so a hardware signer can clear-sign without a host; a `CLEARSIGN` host call with the display tree. **Deferred while pico-evm is busy** (§7). |
| **websites contract pages** (`projects/contracts/site/src/mini.js`) | a "clear-sign preview" panel: given a `to` + calldata (or a 712 message) and the descriptor, render the same field list via the WASM interpreter — the in-page UI. |
| **`contract-api`** | a `clearsign` helper next to `flow.ts` that attaches `(preimage, dsl)` to a GKE1 flow's `sign712` step. |

### 6.3 The flow/swap ties

- `eth/flow` already has the "must-review typed data" idea (`InflatedFlow`);
  the DSL is the *display* half: a flow step's `sign712` carries the preimage
  tree and the DSL, so the wallet renders the flow's steps.
- `eth/swap`'s `swapPath` (a `Step[]`) is a natural preimage composite: the
  route the user signs is the tree, the DSL labels each leg.

---

## 7. Milestones

| id | milestone | done when |
| --- | --- | --- |
| C-0 | **the encoding** — `spec/preimage.md` (node shape, length encoding, tag bytes, canonical hash, the `0xFF` hash reference), `rust/preimage` (`no_std`) decode/encode/hash/dereference, `solidity/PreimageLib.sol` | forge + rust tests: round-trip every shape; leaf/composite/hash-reference tag separation; deep nesting; malformed (over-long len, truncated, zero parts) rejected; a hash reference dereferences to its preimage, rejects a bad preimage and a cycle; pinned cross-language vectors |
| C-1 | **the DSL + IR** — `spec/dsl.md`, `spec/ir.md`, the compiler (`erc7730-to-dsl`) | ERC-7730 v2 corpus compiles (or fails with a typed error); path/slice/`@`-root coverage (slices are path grammar); `interpolatedIntent`; the `descriptorOf(scope)` predicate emitted for every compiled descriptor, `scope` accepting `this`/literal/path; `digestOf(path, what, target)`; a `descriptor`-typed field embeds a nested DSL (inline, by contract, or dynamically via a data path); a golden-descriptor suite |
| C-2 | **the Rust interpreter** — decode → verify digest → walk DSL (hash-reference dereference, slices, nested descriptors) → display tree | a golden display for every descriptor shape; a wrong preimage refused; predicates refuse not render; a path through a hash reference dereferences and continues; a missing preimage/descriptor refuses; a nest-to-a-contract descriptor verifies its hash; `no_std` build green |
| C-3 | **the Solidity helper** — `PreimageLib` + `requireDescriptor` / `requireDescriptorFor` / `requireDescriptorForPath` / `requireContractDigest` / `slice` / `dereference` / `signedDigest`, pinned vectors, differential fuzz vs Rust | `digest`/`hashNode` byte-identical to Rust; gas bounded; a contract asserting a DSL hash refuses a swapped DSL; a validly signed call with a different (friendlier) descriptor reverts `DescriptorMismatch`; `descriptorOf(other)` accepts a shared descriptor and rejects a mismatched one; `descriptorOf(path)` resolves a contract from the data, rejects a non-address; `digestOf` checks a digest against the target's codeHash/descriptorHash; a slice of a leaf returns the exact byte range; a hash reference dereferences only to its preimage; `signedDigest` binds the descriptor hash |
| C-4 | **the Lean model + proofs** — `DslSpec` (machine, generated `Step`) + `DslProofs`; conformance traces | decoder totality/termination, hash-confusion, render soundness proved (no `sorry`); trace replay 100% |
| C-5 | **EIP-712** — typed data → preimage tree + domain `@`-root; `signTypedData` clear-sign path | a 712 struct renders the same as its calldata twin; the domain fields show; a tampered message digest refused |
| C-6 | **integration** — floret wallet-host render; the websites clear-sign panel; `contract-api`/`flow` attach; every contract's entry points call `PreimageLib`; pico-evm when free | floret signs a contract call after showing the field list; the panel renders the same display for the same input; pico-evm links the `no_std` crate (deferred until it is free) |

Order: C-0 → C-1 → C-2 → C-3 → C-4 → C-5 → C-6 (C-2/C-3 can overlap once C-0/C-1 land; C-4 starts when C-1's IR is frozen).

---

## 8. Risks and open questions

- **Length encoding** (§2.2): fixed `u64` (recommended) vs varint; the wire form
  may allow varint, the canonical hash form pins one.
- **Tag byte space**: `0x00` = raw bytes; `0xFF` = hash reference (§2.4); `0x01` =
  calldata; `0x02` = EIP-712 struct; `0x03` = flow; `0x04` = swap route; the rest
  reserved. A table in the spec, extended only by a versioned doc; an unknown
  tag is a decode error (never a guess). `0xFF` is reserved for `hashRef` so a
  composite tag can never be confused with it.
- **Hash references** — a `0xFF ‖ H` node commits to a structure not inlined in
  the preimage; the preimage set is a cache, the hash is the authority (a
  looked-up preimage must hash to `H`, else `BadPreimage`). A missing preimage
  or descriptor refuses rather than guessing; a reference cycle refuses
  (`HashCycle`/`DescriptorCycle`). The interpreter's preimage-set lookup and
  descriptor fetch are `Env` externs in the Lean model so the proofs hold for
  any storage.
- **Nesting** — a `descriptor`-typed field embeds another DSL inline, by
  contract (`descriptorOf(scope)`), or dynamically via a data path
  (`descriptorOf(#.target)` / `descriptorByHash(#.descriptorHash)`). In every
  form the nested descriptor is verified by its own hash before it renders; the
  interpreter is the same one recursively; nesting depth is uncapped (gas is the
  bound, as with hash references) and a cycle refuses.
- **ERC-7730 `visible: hidden`** — a descriptor may hide a field. The device
  must still enforce R-2's "no invention": a hidden field is *omitted* only if
  the descriptor is the one the contract pinned (hash) — otherwise hidden fields
  are a phishing vector. Default: show, `hidden` only allowed with a pinned-hash
  descriptor.
- **Slices are path grammar** — `[start:end]` on a bytes/string leaf (or a
  composite range), with negative-from-end and omitted bounds; the interpreter
  renders the range too (`sliceView`) so byte positions/lengths are visible
  across differing surrounding structures, and `len(path)` gives the length.
  Lean model: `Slice` on a `Leaf`/composite; a slice past the end is a typed
  error, not a clamp.
- **Path-bindable `descriptorOf` / `digestOf`** — a scope/target path may name a
  contract in the data; a path that does not resolve to an address is a refusal
  (`BadScope`), never a guess. The on-chain re-check (`requireDescriptorForPath`)
  resolves the same path with the same interpreter rules so the device and the
  contract cannot disagree about which contract the data names.
- **Who pins the `dslHash`** — a contract constant (no upgrade) or a governance
  parameter (upgrade = new hash = re-review). The plan allows both; a governance
  set one follows the existing authority seam (`IGovernanceAuthority`).
- **The `descriptorOf` predicate names a contract, not a hash** — embedding its
  own hash would be a fixed point (`H(dsl)` inside the bytes being hashed). The
  interpreter reads the pin from the named contract (`descriptorHash()`), so the
  check is total and the descriptor content is free. A contract whose
  `descriptorHash()` changes under a pending transaction is re-checked at entry
  (the entry-point `requireDescriptorFor` is the authority, not a cached value).
- **Cross-contract sharing** — two contracts may pin the same descriptor hash
  (shared calldata descriptor) or one may point at the other via
  `descriptorOf(other)`; the signed digest binds the descriptor hash either way,
  so a descriptor swap is always a different signed thing.
- **Lean library footprint** — `magma2` keeps Lean core-only (no mathlib) in its
  `MagmaSpec`; this plan follows it (`DslSpec` core-only) so `lake build` is
  fast and the pico-evm/codespace footprint is small.
- **pico-evm is busy** — the device integration (C-6) is listed but waits; the
  `no_std` crate is written so it drops in without a rewrite.
- **Hash function** — `keccak256` on chain (cheap, the EVM's native), `blake2s`
  in magma (device-preferred). The plan pins **keccak256** for the EVM side and
  leaves the device's hash as an `Env` extern (the Lean model abstracts it, like
  magma's ADR-1), so the proof does not depend on the choice.
- **Random-oracle assumption** — the hash is assumed collision-resistant; the
  plan states it (magma ADR-1 precedent) and does not attempt to prove it.
