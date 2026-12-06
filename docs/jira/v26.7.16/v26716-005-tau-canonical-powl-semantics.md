# v26716-005 — Construct τ_I: First Semantics for Powl; Crown Forward Direction

**Version:** v26.7.16 | **Type:** construction + theorem batch | **Status:** OPEN
**Subject standing:** Powl is syntax-only today; Crown forward CONJECTURAL

## Context

`Powl` (`procint/ProcInt/MFW/TransformBasic.lean:177`) is a real inductive syntax tree
with a genuine `Powl.WellFormed` predicate — but **nothing maps behaviors into it**. The
`po` constructor's precedence field is an arbitrary `ℕ → ℕ → Prop` untethered to any
behavior. POWL is a datatype, not a process semantics. Meanwhile the Crown conjectures
(`Kernel.lean:417`, forward direction `TauRespectsTraceEquiv` at `Kernel.lean:377`)
quantify over arbitrary τ and are refutable in that form (ticket 001).

## Findings

1. The minimal honest flagship is: construct the canonical transform and prove the
   forward direction about it. Without a constructed τ there is no true Crown statement
   to prove at all.
2. All ingredients exist or are tickets: causal order from the action sequence
   (`Concurrency.lean`), trace quotient (ticket 002), `Powl.po` as the target constructor.
3. The classical bridge `TraceClassEquivLinearExtensions` (`Kernel.lean:652`) is fully
   general Mazurkiewicz theory (hard); its special cases are tractable now.

## Proposed Work

New module `procint/ProcInt/MFW/KernelConstruction.lean`:

1. `def tauCanonical (I) : WorkflowTransformation Th α` — map a lawful behavior to a
   `Powl.po` node over its action list with precedence = the dependence-induced causal
   order (positions `i ≺ j` iff `i < j` and the actions are dependent, transitively
   closed). Prove `Powl.WellFormed` for the image (irreflexive + transitive by
   construction).
2. `theorem tauCanonical_respects (h : PDDL31TraceEquiv I b₁ b₂) :
   KernelEquiv (tauCanonical I) b₁ b₂` — the Crown **forward direction for the
   constructed transform**. Route: show the built `po` structure is invariant under
   adjacent independent swaps, then lift along ticket 002's quotient (`Quotient.lift`
   packaging optional but preferred).
3. Special cases of the trace-class bijection: total independence ⇒ the trace class of a
   duplicate-free word maps onto all permutations (consumes ticket 003's antichain
   count); empty independence ⇒ trace class is a singleton and the linearization is
   unique.
4. Witness pairs: two trace-equivalent behaviors with equal `tauCanonical` images
   (positive); the generic-τ refutation `example` from ticket 001 (negative, shared).
5. Update the `KernelCharacterization` docstring to point at `tauCanonical` as the object
   of the surviving conjecture (the reverse direction stays CONJECTURAL, honestly).

## Acceptance Criteria

- Items 1–3 compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`; the
  reverse direction is NOT claimed.
- `Powl` gains semantics only through this constructed map — no change to the inductive.
- Fresh Notation Authority tags; Standing tags; standard gates (see `v26716-000`).

## Verification

- Module-scoped build green; full `lake build` + `lake exe lint-style --procint` exit 0;
  receipt under `.verif-toolchain/receipts/`.
- Counterfactual: weakening the swap-invariance lemma must break the build of
  `tauCanonical_respects`.

## See Also

- `v26716-001-crown-theorem-false-for-generic-tau.md` — why the restatement is required.
- `v26716-002-trace-monoid-foundation.md` — the quotient this lifts along.
- `v26716-003-serialization-entropy-wellposedness.md` — counts for the special cases.
