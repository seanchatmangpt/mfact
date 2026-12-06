# v26716-011 — Audit & Ledger Honesty Corrections (Small Items)

**Version:** v26.7.16 | **Type:** documentation defects | **Status:** OPEN
**Subject standing:** each item verified against source on 2026-07-16

## Context

The 2026-07-16 inventory found four small honesty drifts in existing ledgers and prose.
None affects code; all affect what the ledgers claim.

## Findings

1. **A "pre-existing sorry" that is actually commented out.**
   `procint/ProcInt/MFW/AUDIT_FOLLOWUP.md` lists `Tests.lean:161` as a pre-existing
   `sorry`; the token sits inside a `/- … -/` block comment (lines ~159–163), so it is
   dead text, not a live proof hole. The ledger overstates the debt.
2. **`ModuleMap.lean` prose still says "Crown Theorem" / "Crown biconditional"** without
   a CONJECTURAL qualifier (header ~line 28 and module table ~line 46), while
   `Kernel.lean:400-416`'s docstring now correctly says "Crown Conjecture …
   Standing: CONJECTURAL." The aggregator prose lags the corrected module.
3. **`MFW_THESIS_SUMMARY.md` lists a wrong `MeasureKind` tuple.** Part 4 names
   `.causal/.resource/.observational/.contractive/.adversarial`; the actual inductive in
   `procint/ProcInt/MFW/TransformBasic.lean` is
   `behavioral/temporal/choice/linearization/slack/fluent/entropic`.
4. **`SpectrumBundle.q_zero_finite` is vacuous**
   (`procint/ProcInt/MFW/SpectrumBundle.lean:123`): `∀ kind, ∃ d, dimension 0 kind = d`
   is satisfied by `⟨dimension 0 kind, rfl⟩` — exactly how the instance at
   `SpectrumBundle.lean:553` discharges it — while its docstring calls it "a structural
   axiom of the spectrum." Not caught by `vacuousPropBody` (structure field, not a
   `:= True` body). Related: `IntrinsicDimension.lean`'s `powlLocalDim`/
   `nullDimensionOfKind` are hardcoded `0` stubs — module correctly BLOCKED;
   deprioritized, no action beyond keeping the label.

## Proposed Work

1. Correct the AUDIT_FOLLOWUP entry: reclassify the `Tests.lean:161` item as
   commented-out text (or delete the dead comment block and note that).
2. Update `ModuleMap.lean` prose: "Crown Conjecture (CONJECTURAL)" wherever the
   biconditional is named; cite `Kernel.lean:417`.
3. Fix the `MFW_THESIS_SUMMARY.md` MeasureKind tuple to match `TransformBasic.lean`.
4. Annotate `q_zero_finite` honestly (docstring: "currently vacuous — see
   v26716-007 item 6 for the contentful replacement"), or land the replacement with
   ticket 007. Consider a lint extension for vacuous `∃ x, f = x` structure fields
   (optional; file as follow-up if pursued).

## Acceptance Criteria

- Each corrected claim cites its source (`file:line`); no standing upgrades occur — these
  are honesty downgrades/clarifications only.
- `lake build` + `lake exe lint-style --procint` still exit 0 (prose/docstring edits must
  not break `theoremShapedDef` — keep "Conjecture" wording).

## Verification

- Grep-based spot checks: no unqualified "Crown Theorem" remains in `ModuleMap.lean`;
  AUDIT_FOLLOWUP no longer lists a live sorry for `Tests.lean`.
- Receipt under `.verif-toolchain/receipts/` for the build+lint run.

## See Also

- `v26716-001-crown-theorem-false-for-generic-tau.md` — the larger statement-level defect.
- `v26716-007-renyi-spectrum-module.md` — contentful replacement for `q_zero_finite`.
