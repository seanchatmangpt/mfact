# v26716-001 — Crown Conjecture Is False for Generic τ; Restate over a Constructed τ_I

**Version:** v26.7.16 | **Type:** defect (statement-level) | **Status:** OPEN
**Subject standing:** CONJECTURAL (and unprovable as stated)

## Context

The flagship statement of the MFW theory is the Crown biconditional
(`procint/ProcInt/MFW/Kernel.lean:417`):

```lean
def KernelCharacterization {Th : PlanningTheory} {α : Type}
    (τ : WorkflowTransformation Th α)
    (I : IndependenceRelation Th.Action)
    {b₁ b₂ : BehavioralPhaseSpace Th} : Prop :=
    KernelEquiv τ b₁ b₂ ↔ PDDL31TraceEquiv I b₁ b₂
```

## Findings

1. `WorkflowTransformation` carries **only a bare forward map and no law**
   (`procint/ProcInt/MFW/TransformBasic.lean:268-270`):

   ```lean
   structure WorkflowTransformation (Th : PlanningTheory) (α : Type) where
     /-- The forward map from lawful behaviors to workflow classes. -/
     map : BehavioralPhaseSpace Th → WorkflowSpace α
   ```

   Its docstring already anticipates this: "No equivariance law is stored here."

2. Consequence: **the biconditional is false for generic τ.** Take τ constant
   (`map := fun _ => w₀`). Then `KernelEquiv τ b₁ b₂` holds for all pairs, while
   `PDDL31TraceEquiv I b₁ b₂` fails for any two behaviors with non-equivalent traces
   (e.g. two different single-action traces with `I` empty). So no proof of
   `KernelCharacterization` quantified over arbitrary τ can exist; the statement is not
   merely open, it is refutable.

3. Downstream citation: `bcinr` records this law honestly as
   `FormalStanding::Conjectural`
   (`/Users/sac/bcinr/crates/bcinr-mfw-ir/src/contracts.rs:223`), noting "a bare `Prop` in
   Lean with no proof attempted." This ticket's finding is strictly stronger than that
   ledger entry: the universally-quantified form is refutable, not just unproven. The
   contracts note also cites a stale line anchor (`Kernel.lean:302-320`; current: 417).

4. The five theorem-shaped conjectures downstream inherit the same defect wherever they
   quantify over arbitrary τ: `TauRespectsTraceEquiv` (`Kernel.lean:377`),
   `KernelRefinesStateEquiv` (`Kernel.lean:395`), `FiberEntropyEqSerializationEntropy`
   (`Kernel.lean:705`), `KernelGenerated` (`Kernel.lean:786`).

## Proposed Work

1. Record the refutation formally: an `example` exhibiting a concrete `Th`, constant τ,
   `I`, and behaviors `b₁ b₂` with `KernelEquiv τ b₁ b₂ ∧ ¬ PDDL31TraceEquiv I b₁ b₂`
   (reuse `Tests.lean` fixtures). This is the negative witness required by the adequacy
   gate.
2. Re-scope the Crown: state it about a **constructed canonical transform** `τ_I`
   (ticket 005), not about arbitrary τ. Keep the current `def` as the named conjecture for
   the constructed instance; update its docstring to record the generic-τ refutation and
   cite the `example`.
3. Propagate the corrected framing to `ModuleMap.lean` prose (ticket 011) and notify the
   bcinr contracts ledger (out of scope for this repo; noted in the ecosystem survey).

## Acceptance Criteria

- The refuting `example` compiles with no `sorry`/`axiom`/`opaque`/`native_decide`.
- `KernelCharacterization` docstring names the refutation and points to `τ_I` (ticket 005)
  as the object of the real conjecture; `Standing:` stays CONJECTURAL for the constructed
  form.
- Standard governance gates (see `v26716-000`, "Standard governance gates").

## Verification

- `lake build` + `lake exe lint-style --procint` exit 0 from repo root; receipt under
  `.verif-toolchain/receipts/`.
- The `example` fails to compile if the biconditional is restored over generic τ
  (counterfactual check: temporarily universally quantify — build must break).

## See Also

- `v26716-005-tau-canonical-powl-semantics.md` — the constructed τ_I this restatement
  needs.
- `v26716-002-trace-monoid-foundation.md` — the RHS upgrade the restatement builds on.
- `procint/ProcInt/MFW/AUDIT_FOLLOWUP.md` — prior audit (§1 theorem-shaped defs).
