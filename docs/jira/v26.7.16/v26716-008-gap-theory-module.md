# v26716-008 — Gap Theory Module: Finite Cores of the LLM-Collaboration Theory

**Version:** v26.7.16 | **Type:** theorem batch (new module) | **Status:** OPEN
**Subject standing:** all targets CONJECTURAL (nothing exists in-tree yet)

## Context

A five-structure theory of the LLM–human collaboration gap was composed during the
2026-07-16 session: throughput (queueing), intent (information theory), geometry
(Fisher), correction loop (contraction), attention allocation (multifractal). Each
structure splits into a **finite/deterministic core that is a provable theorem** (executor:
Lean kernel) and a **stochastic shell that is an empirical model** (executor: OCEL-trace
regression). This ticket formalizes the cores only; the shells stay empirical with named
measurable constants (ρ, review tail index, D_KL proxy, contraction factor c, Δα).

## Findings (why these cores are provable)

1. **Sample-path Little's Law** is an identity over any finite event trace — no
   probability required (Stidham-style): time-averaged occupancy = arrival rate × mean
   sojourn.
2. **Verification debt** is a two-line corollary: constant rates with λ > μ give linearly
   growing backlog.
3. **Attention conservation** is interval combinatorics: schedules obeying a
   decrease-at-start/increase-at-end capacity discipline have max overlap ≤ capacity.
   This certifies (as modeled) wasm4pm's capability router, whose PDDL fluent encodes
   exactly that discipline
   (`/Users/sac/wasm4pm/crates/wasm4pm-planner/src/capability_router.rs:42-63`:
   `(:functions (attention))`, `(at start (decrease (attention) 1))`,
   `(at end (increase (attention) 1))`, guarded by `(>= (attention) 1)`), and the
   `max_parallelism ≤ capacity` claim its docs assert but never state as an inequality.
4. **Mismatched-decoder redundancy** for finite alphabets is Gibbs' inequality: expected
   code length under prior q exceeds H(p) by exactly `D_KL(p‖q) ≥ 0` — the
   consensus-prior bias as a proven identity.
5. Stochastic shells (Pollaczek–Khinchine, heavy-tail divergence, the erf form of
   Fisher's model, rate-distortion in generality) are **out of scope by design** —
   modeling them in Lean would be either enormous or dishonest.

## Proposed Work

New module `procint/ProcInt/MFW/GapTheory.lean`:

1. `structure FiniteTrace` (arrival/departure pairs over ℚ or ℝ, departure ≥ arrival);
   `theorem littles_law_sample_path : timeAvgOccupancy T = arrivalRate T * meanSojourn T`
   (algebraic identity after unfolding the three finite sums; choose the horizon
   convention that makes it exact and document it).
2. `theorem verification_debt_linear` — constant-rate arrivals/service with λ > μ ⇒
   backlog at time t is `(λ − μ) * t` (up to the floor convention).
3. `structure CapacitySchedule` (finite set of intervals + capacity discipline);
   `theorem max_overlap_le_capacity`. Connect to `Concurrency.lean`'s `IntervalOrder`
   (`mayOverlap`).
4. `theorem mismatched_code_redundancy` on `PositiveFiniteProb` (reuse `QLens.lean`):
   `crossEntropy p q − shannonEntropy p = klDiv p q` and `klDiv p q ≥ 0` with equality
   iff p = q (Gibbs via concave-log Jensen; check the pinned Mathlib for an existing
   finite KL before hand-rolling).
5. Witness pairs: a two-job trace where Little's Law is checked by `decide`-free
   computation; a schedule exceeding capacity refuted (negative); p ≠ q with strictly
   positive KL (negative for the equality case).

Out of scope, recorded as named conjectures only if stated at all: contraction-loop
material (Mathlib's `ContractingWith` already covers it; thin novelty), Fisher spherical-
cap geometry (heavy measure-on-sphere cost).

## Acceptance Criteria

- Items 1–4 compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`.
- Module docstring names the certified Rust path (capability router) and the honest scope:
  the theorem certifies the *modeled* discipline, not the compiled binary.
- Fresh Notation Authority tags; standard gates (see `v26716-000`).

## Verification

- Module-scoped build green; full `lake build` + `lint-style --procint` exit 0; receipt
  under `.verif-toolchain/receipts/`.

## See Also

- `v26716-007-renyi-spectrum-module.md` — the attention-allocation optimum (multifractal
  leg of the same gap theory) lands there.
- `/Users/sac/wasm4pm/crates/wasm4pm-planner/src/capability_router.rs` — certified
  discipline.
