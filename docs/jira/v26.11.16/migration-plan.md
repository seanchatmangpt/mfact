# mfact migration plan v26.11.16

Standing: UNVERIFIED

## Identity
- Path: /Users/sac/mfact
- Remote: https://github.com/seanchatmangpt/mfact.git
- Branch: main@ed81f3c341 (NO upstream configured on main)
- Last commit: 2026-10-13; commits: 32713 (Mathlib fork history); size: 3901 MB
- Languages/build: Lean 4 (lakefile.lean, lake-manifest.json, lean-toolchain), Rust
  (crates/), Python (pylab), justfile, ggen, web/, widget/
- Nested repos:
  - mfact/batteries — VENDOR, leanprover-community/batteries, HEAD@fa08db58, dirty 5, 34M
  - mfact/mathlib-temp — JUNK, empty clone shell of mathlib4, 0 commits, 23M
  - mfact/mathlib_temp — JUNK, mathlib4 master@f98b1aa39a, dirty 8972, 472M

## Observed state
- Dirty 3 / untracked 50, grouped: web/, scripts/witness_receipt.py,
  research-papers/_archive, docs/jira, .ggen/, .ggen-v2/receipt.json,
  .ggen-v2/receipt-log.jsonl, .claude/
- main has no upstream (ahead/behind unknown); stash count 235 (census; not re-listed)
- Local branches 14, incl. feature/mfw-fixes (tracks origin), v26.7.12-close, five
  subagent-*-Researcher branches, seven worktree-wf_24b4eb65-119-* branches
- Build dirs: dist 20K; .git 584M; .lake not present at root
- Stray root files: computable.o, test.wasm, test.js, test_collect*.lean
- Submodules: none registered (nested repos are plain clones)

## What it is
mfact: a Lean 4 / Mathlib-based formal-witness project (MFW thesis) with Rust crates, a
Python lab, OCEL witness receipts and research papers. Forked on top of Mathlib history.

## Classification
ACTIVE (census agrees)

## Migration risk
- 235 stashes — unknown content, likely the single largest hidden-work risk in this lane
- main has no upstream: cannot tell what is unpushed without comparing to origin/main
- 13 local branches, most without upstream
- 50 untracked files (web/, scripts, receipts)
- batteries nested clone has 5 dirty files (local patches to a vendored dep)
Rating: HIGH

## Recommended action
COMMIT-PUSH
1. `cd /Users/sac/mfact && git fetch origin` is banned in this lane; on execution day run
   `git branch --set-upstream-to=origin/main main && git log origin/main..main --oneline`
2. `git add -A && git commit -m "wip: v26.11 pre-migration snapshot"` then `git push origin main`
3. Push every branch worth keeping: `git push -u origin feature/mfw-fixes v26.7.12-close`
   DECISION: subagent-* and worktree-wf_* branches — push or delete
4. Stashes: `git stash list > /tmp/mfact-stashes.txt`; DECISION: triage 235 stashes, or
   preserve all via `git bundle create /Volumes/<archive>/mfact-full.bundle --all` plus
   `git for-each-ref refs/stash` is not bundled, so also `git stash branch` the ones that matter
5. `cd batteries && git diff > /Volumes/<archive>/mfact-batteries-local.patch` (5 dirty files)
6. `rm -rf mathlib-temp mathlib_temp` (JUNK nested mathlib4 clones, ~495M) and
   `rm -rf .lake dist crates/target computable.o test.wasm` before copy
7. On new machine: `git clone https://github.com/seanchatmangpt/mfact.git`

## First commands on the new machine
`lake exe cache get && lake build` then `just check` (or `cargo check` in crates/)

## See Also
- ../v26.9.19/
- /Users/sac/docs/jira/v26.11.16/README.md
