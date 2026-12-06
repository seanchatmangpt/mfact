# v26716-003 — Serialization Entropy Well-Posedness (First Proven Properties)

**Version:** v26.7.16 | **Type:** theorem batch | **Status:** OPEN
**Subject standing:** defs REAL, zero proven properties today

## Context

`Concurrency.lean` defines genuine combinatorial objects with no proven facts:

- `linearExtensionCount` (`procint/ProcInt/MFW/Concurrency.lean:177`) — the number of
  permutations of `Fin n` that linearize a finite strict `CausalOrder n`, as a
  `Finset.card` over `Equiv.Perm (Fin n)`.
- `serializationEntropy` (`Concurrency.lean:214`) — `Real.log (linearExtensionCount co)`.

## Findings

1. No theorem in the tree establishes `linearExtensionCount co ≥ 1` — so
   `serializationEntropy` is not even known to be nonnegative (log of a possibly-zero
   count).
2. The classical anchor facts (antichain ⇒ `n!` extensions; total order ⇒ exactly 1) are
   absent.
3. `Kernel.lean`'s `FiberEntropyEqSerializationEntropy` (`Kernel.lean:705`) and
   `TraceClassEquivLinearExtensions` (`Kernel.lean:652`) both build on these objects while
   they have zero proven properties.

## Proposed Work

In `Concurrency.lean` (additive) or a small companion module:

1. `theorem exists_linearExtension (co : CausalOrder n) : 1 ≤ linearExtensionCount co` —
   every finite strict partial order has a linear extension (finite Szpilrajn; via
   Mathlib's order machinery or a direct strong-induction construction over `Fin n`).
2. `theorem serializationEntropy_nonneg : 0 ≤ serializationEntropy co` — from 1 via
   `Real.log_nonneg`.
3. `theorem linearExtensionCount_empty (n) : linearExtensionCount (emptyOrder n) = n !` —
   the antichain case counts all of `Equiv.Perm (Fin n)` (`Fintype.card_perm`).
4. `theorem linearExtensionCount_total : linearExtensionCount (totalOrder n) = 1` and
   `serializationEntropy_total = 0` — a total order has a unique linear extension.
5. Witness pairs: the concrete `twoChainsOrder : CausalOrder 4` fixture already in
   `Tests.lean` gets its extension count computed/bounded as a positive witness; a
   negative witness shows some permutation is *not* a linear extension of it.

## Acceptance Criteria

- Items 1–4 compile with zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`.
- Standing retags where lints force them; fresh Notation Authority tags.
- Standard governance gates (see `v26716-000`).

## Verification

- Module-scoped build green per item; full `lake build` +
  `lake exe lint-style --procint` exit 0; receipt under `.verif-toolchain/receipts/`.

## See Also

- `v26716-002-trace-monoid-foundation.md` — sibling foundation batch.
- `v26716-005-tau-canonical-powl-semantics.md` — the Mazurkiewicz bijection special cases
  consume these counts.
- `procint/ProcInt/MFW/Kernel.lean:705` — the entropy-collapse conjecture this underpins.
