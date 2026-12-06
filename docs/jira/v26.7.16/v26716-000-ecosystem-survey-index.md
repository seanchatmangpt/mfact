# v26716-000 — Ecosystem Survey Index (six-agent sweep, 2026-07-16)

**Version:** v26.7.16 | **Type:** index | **Status:** OPEN

## Context

Six read-only survey agents inventoried the MFW theory in this repo (kernel side and
spectrum side, every `procint/ProcInt/MFW/*.lean` module read in full) and extracted the
principle layers of the sibling repos: `/Users/sac/unibit`, `/Users/sac/dteam`,
`/Users/sac/wasm4pm` (plus earlier sweeps of `/Users/sac/praxis`,
`/Users/sac/chatmangpt/BusinessOS/extern/ostar`, `/Users/sac/yawl`, and `/Users/sac/mfw`).
This ticket set records everything found and turns each proposed theorem batch into an
actionable ticket. The companion cross-repo survey lives at
`/Users/sac/mfw/docs/chatman-ecosystem/` (one README per project).

## The shared finding

Across the entire ecosystem, the strongest formal claims top out below machine-checked
proof:

- wasm4pm prolog8 termination: labeled "Theorem (informal)" in its own thesis
  (`/Users/sac/wasm4pm/docs/thesis/prolog8-mcp-agents.md`). ASSERTED-ONLY.
- unibit's 262,144-cell addressing bijection: claimed total, tested on sampled indices
  (`/Users/sac/unibit/crates/unibit-globe/src/lib.rs:106`). TESTED (sampled).
- unibit branchless kernel algebra: doctested + benchmarked, never proven equivalent to
  its branching specification (`/Users/sac/unibit/crates/unibit-kernel/src/lib.rs:152`).
- dteam MDL identifiability "Theorem 3.2": proof sketch only (`/Users/sac/dteam/THESIS.md`).
- mfact's own flagship `KernelCharacterization`: not only unproven but **false as
  universally quantified** (ticket 001).

The verification ceiling everywhere is compile-time asserts, typestates, and example
tests. The tickets below are the program for raising that ceiling to kernel-checked proof,
inside this repo's own governance (zero `sorry`/`axiom`/`opaque`, linter gates, Standing
vocabulary).

## Ticket map

1. `v26716-001-crown-theorem-false-for-generic-tau.md` — the falsity finding + restatement.
2. `v26716-002-trace-monoid-foundation.md` — Mazurkiewicz traces as a real quotient.
3. `v26716-003-serialization-entropy-wellposedness.md` — first proven entropy properties.
4. `v26716-004-kernel-setoid-first-isomorphism.md` — K-classes as a real quotient object.
5. `v26716-005-tau-canonical-powl-semantics.md` — construct `τ_I`; Crown forward direction.
6. `v26716-006-fiber-entropy-upper-bound.md` — close the module's own asserted bound.
7. `v26716-007-renyi-spectrum-module.md` — Z(q) convexity, Rényi entropy, Legendre f(α).
8. `v26716-008-gap-theory-module.md` — Little's Law, verification debt, attention bound, KL.
9. `v26716-009-bit-substrate-module.md` — unibit laws over `BitVec 64`/`Fin`.
10. `v26716-010-admission-termination-module.md` — prolog8 termination, pack admission,
    hash chains.
11. `v26716-011-audit-ledger-corrections.md` — small honesty items in existing ledgers.

## Standard governance gates (apply to every ticket here)

- `lake build` and `lake exe lint-style --procint` exit 0, run from the repo root; receipt
  under `.verif-toolchain/receipts/`.
- Build target is `procint/`'s pinned Mathlib (`procint/lakefile.toml`) on Lean v4.31.0 —
  never the vendored root `Mathlib/` tree.
- Zero `sorry`/`admit`/`axiom`/`opaque`; no `native_decide`; no `bv_decide` (same
  compiler-trust story as `native_decide`); `noncomputable` only where real analysis
  forces it.
- `Standing:` tags use the 8-word vocabulary; proving a CONJECTURAL statement forces a
  retag to PROVEN (`staleConjecturalLabel`, `scripts/lint-style.lean:325`); `def : Prop`
  docstrings say "Conjecture", never "Theorem" (`theoremShapedDef`, `:371`); no `:= True`
  bodies (`vacuousPropBody`, `:402`); no unmarked axioms (`noUnmarkedAxioms`, `:278`).
- Every public declaration carries a globally fresh `[Notation Authority §N]` tag (grep
  first; new modules use §200+).
- Every new definition ships witness pairs — a positive model satisfying it and a negative
  model refuting it — proved in the same commit (the kernel checks entailment, not
  adequacy; witnesses are where definitional slack is paid down).
- Statement-first: compiling statements land before proof work on each batch.

## See Also

- `/Users/sac/mfw/docs/chatman-ecosystem/README.md` — cross-repo survey (companion set).
- `procint/ProcInt/MFW/AUDIT_FOLLOWUP.md` — the prior audit these tickets extend.
- `AGENTS.md`, `procint/AGENTS.md` — Standing Law and verification ladder.
