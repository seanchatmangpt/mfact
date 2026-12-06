# v26716-007 — Rényi Spectrum Module: Z(q) Convexity, Real Entropy, Legendre f(α)

**Version:** v26.7.16 | **Type:** theorem batch (new module) | **Status:** OPEN
**Subject standing:** partition sum REAL; entropy/dimension/Legendre MISSING or VACUOUS

## Context

The spectrum side has exactly two genuinely real analytic objects today:

- `hierarchicalPartitionSum` (`procint/ProcInt/MFW/SpectrumBundle.lean:269`) — the Rényi
  partition function `Z(q) = Σ pᵢ^q`, with proven `Z(0)=n`, `Z(1)=1` (normalized),
  additivity.
- `qLens` (`procint/ProcInt/MFW/QLens.lean:23`) — the escort distribution
  `L_q = p^q / Z` with the proven ratio law `qLens_ratio_law` (`QLens.lean:36`).

## Findings

1. **No Rényi/Shannon entropy exists anywhere** — entropy is Hartley-only
   (`log card`, `FiberEntropy.lean`). No `−Σ p log p`, no `H_q`.
2. **No Legendre transform, no f(α), no dimension.** `SpectrumBundle.dimension` is an
   uninterpreted function field, disconnected from `Z(q)`.
3. **`q_zero_finite` is a vacuous field** (`SpectrumBundle.lean:123`):

   ```lean
   q_zero_finite : ∀ kind, ∃ d : ℝ, dimension 0 kind = d
   ```

   `∃ d, f = d` is always true (witness `d := dimension 0 kind` — exactly how the
   instance at `SpectrumBundle.lean:553` discharges it). The docstring calls it "a
   structural axiom of the spectrum"; it enforces nothing. Not caught by
   `vacuousPropBody` (structure field, not a `:= True` body).
4. The docstring claim "Z(q,k) is log-convex in q (standard Rényi property)" is unproven
   prose; SpectrumBundle's own Research Question 4 asks for exactly this.
5. `bcinr` already records the dimension gap: `LAW_SPECTRUM_ESTIMATOR` is
   `FormalStanding::Blocked` (`/Users/sac/bcinr/crates/bcinr-mfw-ir/src/contracts.rs:235`).

## Proposed Work

New module `procint/ProcInt/MFW/RenyiSpectrum.lean` over `PositiveFiniteProb`:

1. `theorem partitionSum_convexOn` — `q ↦ Z(q)` is convex (`pᵢ^q = exp (q · log pᵢ)`;
   affine precomposition of `convexOn_exp`; finite sum of convex).
2. `theorem partitionSum_logConvex` + `def tauStructure q := Real.log (Z q)` with
   `tauStructure_convexOn` (finite Hölder / three-point log-convexity) and
   `tauStructure_one = 0` for normalized masses.
3. `noncomputable def renyiEntropy (q) (p) := (1 − q)⁻¹ * Real.log (Σ x, p.p x ^ q)` with
   `renyiEntropy_nonneg`, `renyiEntropy_le_log_card` (uniform maximum), and the Shannon
   value at the boundary (the `q → 1` `Tendsto` limit is a stretch goal — state it as a
   named conjecture if the derivative route does not land cleanly; never claim it).
4. `theorem qLens_one_eq` (`L₁ = p`) and `qLens_zero_eq_uniform` (`Real.rpow_one/zero`).
5. `noncomputable def legendreSpectrum (α) := ⨅ q ∈ Icc a b, (q*α − tauStructure q)` on a
   bounded q-interval (BddBelow hygiene), with `legendreSpectrum_concaveOn` (an infimum
   of affine functions is concave). Full involution deferred; not claimed.
6. Wire-up adequacy: `noncomputable def dimensionOfPartition (q) := tauStructure q / (q−1)`
   (guarded away from q = 1) and a constructed `SpectrumBundle` instance whose `dimension`
   field is `dimensionOfPartition` — the black-box field's first non-vacuous inhabitant.
   Separately: replace or annotate `q_zero_finite` honestly (ticket 011 records the
   finding; changing the field's type is a design decision for the module owner —
   propose `dimension 0 kind = Real.log n / Real.log b`-style content or removal).
7. Witness pairs per new definition (uniform vs skewed two-point distributions give
   strict/equality cases for the bounds).

## Acceptance Criteria

- Items 1, 2, 4 fully proven; 3 and 5 proven except explicitly-named stretch parts, which
  remain labeled Conjecture (never "Theorem") with Standing CONJECTURAL.
- Zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`; `noncomputable` only for
  `Real`-valued defs. Fresh Notation Authority tags (§200 block). Standard gates
  (see `v26716-000`).

## Verification

- Module-scoped build green per item; full `lake build` + `lint-style --procint` exit 0;
  receipt under `.verif-toolchain/receipts/`.

## See Also

- `v26716-006-fiber-entropy-upper-bound.md` — warm-up Jensen step.
- `v26716-011-audit-ledger-corrections.md` — records the `q_zero_finite` vacuity finding.
- `procint/ProcInt/MFW/QLens.lean` — the escort-distribution base this builds on.
