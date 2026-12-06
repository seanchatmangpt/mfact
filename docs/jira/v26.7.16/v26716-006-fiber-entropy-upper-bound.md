# v26716-006 — Fiber Entropy: Prove the Asserted Upper Bound (Jensen)

**Version:** v26.7.16 | **Type:** single theorem (smallest win) | **Status:** OPEN
**Subject standing:** lower bound PROVEN, upper bound prose-only

## Context

`FiberEntropy.lean` is one of the genuinely-proven spectrum-side modules (Hartley entropy
`fiberEntropy := Real.log fiberCardinality` with ten real lemmas). Its header asserts the
conditional-entropy sandwich (`procint/ProcInt/MFW/FiberEntropy.lean:285`):

```text
0 ≤ H(B|W) ≤ log|P(Th)|
```

## Findings

1. Only the lower half is a theorem: `totalFiberEntropy_nonneg`
   (`FiberEntropy.lean:343`). The upper half is stated in prose and never proven.
2. `fiberEntropy_le_log_total` bounds a **single** fiber, not the weighted sum
   `totalFiberEntropy` (`FiberEntropy.lean:329`).
3. The proof is a Jensen step for the concave `Real.log`:
   `Σ p(w)·log|F_w| ≤ log (Σ p(w)·|F_w|) ≤ log |behaviors|`, using normalization of
   `fiberProbability` and that fibers partition the behavior set
   (`fiber_disjoint`/`fiber_partition` in `TransformBasic.lean` provide the partition
   facts).

## Proposed Work

1. `theorem totalFiberEntropy_le_log_card : totalFiberEntropy … ≤ Real.log
   behaviors.card` in `FiberEntropy.lean` (additive), via Mathlib's concave-log Jensen
   (`Real.strictConcaveOn_log` / `ConcaveOn` sum lemmas — exact names to be resolved
   against the pinned Mathlib).
2. Update the header prose to cite the now-proven pair; retag Standing per lints.
3. Witness: a two-fiber toy instance where the bound is strict (negative witness that the
   inequality is not an equality in general).

## Acceptance Criteria

- Zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`; `staleConjecturalLabel`
  clean after retag; standard gates (see `v26716-000`).

## Verification

- `lake build ProcInt.MFW.FiberEntropy` green; full build + `lint-style --procint`
  exit 0; receipt under `.verif-toolchain/receipts/`.

## See Also

- `v26716-007-renyi-spectrum-module.md` — the bigger entropy program this warms up.
- `procint/ProcInt/MFW/TransformBasic.lean` — partition facts used by the Jensen step.
