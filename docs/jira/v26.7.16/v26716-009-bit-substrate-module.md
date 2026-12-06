# v26716-009 — Bit Substrate Module: unibit Laws over BitVec 64 and Fin

**Version:** v26.7.16 | **Type:** theorem batch (new module) | **Status:** OPEN
**Subject standing:** all targets TESTED-or-ASSERTED in Rust, none machine-proven

## Context

`/Users/sac/unibit` is the branchless L1 substrate (28-crate no_std workspace; the real
home of the four crates the MuStar pipeline expects). Its verification ceiling is
compile-time `const` asserts and Rust typestates; no property tests, no provers. The
load-bearing algebra is small and exactly the kind of thing Lean proves totally.

## Findings (the laws, verbatim from source, 2026-07-16)

1. Branchless bool→mask (`/Users/sac/unibit/crates/unibit-kernel/src/lib.rs:152`):

   ```rust
   pub const fn bool_mask(flag: bool) -> u64 {
       0u64.wrapping_sub(flag as u64)
   }
   ```

2. Three-gate admission (`lib.rs:177`; denial polarity: 0 = admitted, OR-composable):

   ```rust
   pub const fn admit3(state: UCell, prereq: UMask, law: UMask, capability: UMask) -> UDenial {
       UDenial(
           (prereq.0 & !state.0)            // prereq bits absent from state
               | (law.0 & state.0)          // forbidden bits present in state
               | (capability.0 & !state.0), // capability bits absent from state
       )
   }
   ```

   `admit4` (`lib.rs:219`) adds `| (scenario.0 & !state.0)`.

3. Masked commit (`lib.rs:259`):

   ```rust
   pub const fn commit_masked(old: UCell, consume: UMask, produce: UMask, deny: UDenial)
       -> (UCell, UMask) {
       let allow = !deny.0;
       let new_word = (old.0 & !(consume.0 & allow)) | (produce.0 & allow);
       (UCell(new_word), UMask(old.0 ^ new_word))
   }
   ```

4. GlobeCell packing and linear index
   (`/Users/sac/unibit/crates/unibit-globe/src/lib.rs:67,106`): `(domain, cell, place)`
   packed by shifts/masks; `linear_index = domain·64² + cell·64 + place` over
   `0..262_144`. The bijection is claimed total but tested on sampled indices only (the
   test comment says the full 262K sweep "would be too slow" — a totality claim Lean
   discharges by proof, not enumeration).

## Proposed Work

New module `procint/ProcInt/MFW/BitSubstrate.lean` (pure `BitVec 64` / `Fin`; no real
analysis; **algebraic proofs only — `bv_decide` is banned here** because its trust story
matches `native_decide`):

1. `theorem bool_mask_spec : boolMask b = if b then allOnes else 0` and extensional
   equivalence of `admit3`/`admit4`/`commitMasked` to their if-then-else specifications
   (per-bit case analysis via `BitVec` `getElem`/`testBit` lemmas).
2. Denial algebra: denials under `|||` form a bounded join-semilattice (comm monoid with
   identity 0 = admitted, idempotent); the 8-lane OR-tree is a fold homomorphism —
   `admitted ↔ every lane admitted`.
3. XOR delta is a ℤ₂-module action: `apply (apply x d) d = x` (self-inverse),
   `apply x (emit x y) = y` (section), popcount subadditivity for the DSI repair bound.
4. `def GlobeCell := Fin 64 × Fin 64 × Fin 64`;
   `theorem globe_linear_equiv : GlobeCell ≃ Fin 262144` (both round trips), plus
   Manhattan-distance metric axioms (symmetry, triangle inequality) — total, for all
   262,144 cells.
5. Witness pairs: full-denial commit is the identity (positive, mirrors the Rust
   doctest); a nonzero denial that suppresses exactly the denied bits (negative for the
   "acts like no-deny" misreading).

## Acceptance Criteria

- Items 1–4 compile, zero `sorry`/`axiom`/`opaque`/`native_decide`/`bv_decide`.
- Module docstring cites the Rust paths above with the honest scope: certifies the
  algebra as transcribed, not the compiled crate.
- Fresh Notation Authority tags; standard gates (see `v26716-000`).

## Verification

- Module-scoped build green; full `lake build` + `lint-style --procint` exit 0; receipt
  under `.verif-toolchain/receipts/`.
- Transcription fidelity: each Lean definition's docstring quotes the Rust source line it
  models; diff-checked against the file at commit time.

## See Also

- `/Users/sac/mfw/docs/chatman-ecosystem/unibit/README.md` — full unibit survey.
- `v26716-010-admission-termination-module.md` — sibling module for admission logic.
