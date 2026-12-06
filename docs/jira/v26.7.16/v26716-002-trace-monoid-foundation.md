# v26716-002 — Trace Monoid Foundation: TraceEquiv as a Real Mazurkiewicz Quotient

**Version:** v26.7.16 | **Type:** theorem batch | **Status:** OPEN
**Subject standing:** current defs REAL, key properties UNPROVEN

## Context

`TraceEquiv` (`procint/ProcInt/MFW/Concurrency.lean:127`) is the reflexive-symmetric-
transitive closure of adjacent independent swaps, defined directly on `List Action`:

```lean
inductive TraceEquiv {Action : Type} (I : IndependenceRelation Action) :
    List Action → List Action → Prop
  | refl (s : List Action) : TraceEquiv I s s
  | swap (pre : List Action) (a b : Action) (suf : List Action)
      (h : I.independent a b) :
      TraceEquiv I (pre ++ [a, b] ++ suf) (pre ++ [b, a] ++ suf)
  | trans (s₁ s₂ s₃ : List Action) :
      TraceEquiv I s₁ s₂ → TraceEquiv I s₂ s₃ → TraceEquiv I s₁ s₃
  | symm (s₁ s₂ : List Action) :
      TraceEquiv I s₁ s₂ → TraceEquiv I s₂ s₁
```

Only `traceEquiv_equivalence` (`Concurrency.lean:139`) is proven about it.

## Findings

1. **Not a monoid quotient.** No `FreeMonoid`, `Con`, or `Quotient` is used anywhere in
   the MFW modules (all-of-Mathlib is imported; those theories are untouched). Standard
   Mazurkiewicz trace theory takes the trace monoid `M(A, I) = A* / ≡_I` as the object.
2. **`++`-congruence is unproven.** Nothing shows
   `TraceEquiv I l₁ l₁' → TraceEquiv I l₂ l₂' → TraceEquiv I (l₁ ++ l₂) (l₁' ++ l₂')`.
3. **Multiset/length preservation is unproven.** `TraceEquiv I l₁ l₂ → l₁.Perm l₂` (hence
   equal length and equal action multiset) is not stated; `CausalEquiv` in `Kernel.lean`
   carries an explicit length existential + cast because of this gap.
4. **Irreflexivity is missing from the independence relation.**
   `IndependenceRelation` (`Concurrency.lean:69`) carries only `symm`; the standard
   Mazurkiewicz independence relation is irreflexive (an action cannot be independent of
   itself — self-swap would identify distinct multiplicities).

## Proposed Work

New module `procint/ProcInt/MFW/TraceMonoid.lean` (additive; existing defs untouched):

1. `theorem TraceEquiv.perm : TraceEquiv I l₁ l₂ → l₁.Perm l₂` — induction on the four
   constructors (`swap` is `List.Perm.append` + `Perm.swap`). Corollaries: equal length,
   equal `Multiset.ofList`.
2. `theorem TraceEquiv.append_congr` — both-sides `++`-congruence (left/right lemmas
   first, then compose).
3. Package as `Con (FreeMonoid Action)`; define the trace monoid
   `TraceMonoid Action I := Con.Quotient` with the canonical projection; transfer
   `TraceEquiv ↔ (mk l₁ = mk l₂)`.
4. `structure StrictIndependence extends IndependenceRelation` adding
   `irrefl : ∀ a, ¬ independent a a` — additive refinement; downstream theorems that need
   irreflexivity take `StrictIndependence`.
5. Witness pairs: a two-action independent example where `[a,b] ≡ [b,a]` (positive) and a
   dependent example where `¬ TraceEquiv I [a,b] [b,a]` (negative — needs a small
   inversion lemma; this is the first genuinely non-trivial negative proof about
   `TraceEquiv`).

## Acceptance Criteria

- All five items compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`.
- The `CausalEquiv` length existential in `Kernel.lean` is dischargeable from item 1
  (follow-up allowed as a separate commit, same ticket).
- Fresh `[Notation Authority §N]` tags (§200 block); Standing tags per vocabulary.
- Standard governance gates (see `v26716-000`).

## Verification

- `lake build ProcInt.MFW.TraceMonoid` green in iteration; full `lake build` +
  `lake exe lint-style --procint` exit 0 at completion; receipt under
  `.verif-toolchain/receipts/`.
- Negative witness present and cited from the module docstring.

## See Also

- `v26716-005-tau-canonical-powl-semantics.md` — consumes the quotient via
  `Quotient.lift`.
- `v26716-003-serialization-entropy-wellposedness.md` — sibling batch on `CausalOrder`.
- `procint/ProcInt/MFW/Concurrency.lean` — host module of the current definitions.
