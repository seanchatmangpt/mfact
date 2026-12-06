# v26716-004 — Kernel of τ as a Setoid; First Isomorphism with the Range

**Version:** v26.7.16 | **Type:** theorem batch | **Status:** OPEN
**Subject standing:** equivalence lemmas PROVEN (boilerplate); quotient object MISSING

## Context

`KernelEquiv τ b₁ b₂ := τ.map b₁ = τ.map b₂` (`procint/ProcInt/MFW/Kernel.lean`) already
has proven `refl`/`symm`/`trans` lemmas, and `fiber_eq_traceClass` is a real conditional
theorem. But "K-class" — the noun the whole theory is written in (observability, fiber
entropy, dimension loss are all "per K-class") — exists only verbally: there is no
quotient object.

## Findings

1. No `Setoid` bundles `KernelEquiv`; no `Quotient` is formed; "K-classes" never appear as
   a type.
2. Mathlib provides the entire target: `Setoid.ker`, `Quotient`, and the first isomorphism
   theorem for functions (`Setoid.quotientKerEquivRange`).
3. Downstream, `observable_iff_kernel_constant` (`Kernel.lean:434`) is currently
   `Iff.rfl` — vacuous by definition. With a real quotient, "observable = factors through
   the quotient" becomes contentful (and `Observability.lean`'s factor construction
   already does the work).

## Proposed Work

In `Kernel.lean` (additive):

1. `def kernelSetoid (τ) : Setoid (BehavioralPhaseSpace Th)` with `iseqv` from the
   existing `kernelEquiv_refl/symm/trans`.
2. `abbrev KClass (τ) := Quotient (kernelSetoid τ)` — K-classes as a type.
3. `theorem kclass_equiv_range : KClass τ ≃ Set.range τ.map` — via
   `Setoid.quotientKerEquivRange` (or a direct construction if the pinned Mathlib names
   differ; verify against the pinned rev in `procint/lakefile.toml`).
4. Restate `fiber_eq_traceClass`'s conclusion as "fibers are exactly the quotient blocks"
   (a lemma connecting `fiber` from `TransformBasic.lean:275` to `Quotient.mk`).
5. Witness pair: for a concrete toy τ from `Tests.lean`, exhibit two behaviors in the same
   K-class (positive) and two in different K-classes (negative).

## Acceptance Criteria

- Items 1–4 compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`.
- Fresh Notation Authority tags; Standing tags; standard gates (see `v26716-000`).

## Verification

- Module-scoped build green; full `lake build` + `lake exe lint-style --procint` exit 0;
  receipt under `.verif-toolchain/receipts/`.

## See Also

- `v26716-001-crown-theorem-false-for-generic-tau.md` — the restated Crown is a statement
  about this quotient.
- `procint/ProcInt/MFW/Observability.lean` — the factor-through construction this makes
  canonical.
