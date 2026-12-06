# Cleanup and Merge Plan: mfact

## Current State (as observed 2026-09-17)

| Path | Type | Git status | Last commit | Size |
|---|---|---|---|---|
| `/Users/sac/mfact` | canonical repo (`main`, has `origin` remote: `github.com/seanchatmangpt/mfact.git`) | 130 files showing `D` under `.agents/` (deleted from disk, still in HEAD's tree — same state repo-wide and in every worktree below); untracked: `.claude/`, `.ggen/`, `docs/jira/`, `research-papers/_archive/`, `web/` | `a8b7b8d3c0b` 2026-07-29 "feat(ggen): verif: schema, SPARQL gate surface, de-hardcoded templates" | 8.0G total |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-5` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-5` | dirty: only the same inherited `.agents/` deletions as main; no other modified/untracked files | `118ec78a521` 2026-07-12 "fix(G9): add tracked TYPE_INVENTORY_HASH generator, resolve provenance mismatch" | 52M |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-6` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-6` | dirty: inherited `.agents/` deletions + deleted `crates/mfact-core/target/**` (gitignored build-cache entries, not real content) | `154b62f956a` 2026-07-12 "fix(mfact-core): add [build-dependencies] cc = \"1\" to Cargo.toml (G10)" | 54M |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-10` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-10` | dirty: only inherited `.agents/` deletions | `587d307e3cc` 2026-07-12 "docs(G33): correct STASH_RECONCILIATION.md's detached-HEAD state" | 52M |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-16` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-16` | dirty: only inherited `.agents/` deletions | `2f4f0b583ce` 2026-07-12 "fix(STANDING.md): remove dangling generated/evaluation.tex citation (G47)" | 52M |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-17` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-17` | dirty: only inherited `.agents/` deletions | `a94ed53336c` 2026-07-12 "docs(pylab): fix G48 jira index drift — note ticket 011 gap, index ticket_012 companions" | 52M |
| `/Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-19` | git worktree of `/Users/sac/mfact`, branch `worktree-wf_24b4eb65-119-19` | dirty: inherited `.agents/` deletions + deleted `crates/mfact-core/target/**` (build-cache) | `e174fa3ac8c` 2026-07-12 "G15: mark 5 stub-only Phase-2 bridge dirs UNSTARTED in ROADMAP" | 54M |
| `/Users/sac/mfact/mathlib-temp` | scratch — independent git repo, unrelated history (clone of `github.com/leanprover-community/mathlib4.git`) | **broken**: `git status`/`log` fail with "your current branch appears to be broken" / "failed to resolve HEAD" | unreadable | 23M |
| `/Users/sac/mfact/mathlib_temp` | scratch — independent git repo, unrelated history (clone of `github.com/leanprover-community/mathlib4`) | dirty: hundreds of `D` entries (partial/sparse checkout drift against upstream `master`) | `f98b1aa39a5` 2026-07-14 "feat(Data/Fintype/Order): generalize index type to `Sort*` (#41714)" (upstream commit, not an mfact commit) | 472M |
| `/Users/sac/mfact/target` + `/Users/sac/mfact/crates/mfact-core/target` | build cache (gitignored via `/target/`) | n/a — not version controlled | n/a | 1.3G (+ part of the 413M under `crates/`) |
| `/Users/sac/mfact/research-papers/_archive` | untracked scratch inside canonical repo | fully untracked (`git ls-files` = 0 for this subtree) | n/a | 2.5G |
| `/Users/sac/mfact/web` | untracked scratch inside canonical repo | fully untracked (`git ls-files web` = 0) | n/a | 29M |

Local branches that exist in `/Users/sac/mfact/.git` but have **no worktree checkout** (no directory, so no disk-cleanup action needed, listed for completeness since they were surfaced by `git branch -vv`):

| Branch | Tip commit | Date | Relationship to `main` |
|---|---|---|---|
| `feature/mfw-fixes` (tracks `origin/feature/mfw-fixes`) | `7c0a9e78490` "CURRENT_STATUS.md: record gap-closure pass..." | 2026-07-16 | 0 ahead / 75 behind `main` — fully contained in `main`, safe to delete |
| `worktree-wf_24b4eb65-119-11` | `61468b4bc44` "fix(G34): couple PostRelease crown-status witness to the real proof term" | 2026-07-12 | its commit is already reachable inside `worktree-wf_24b4eb65-119-19`'s merge chain (see below) |
| `subagent-Computability-Researcher-research-a34cd77d`, `subagent-Documentation-Researcher-research-ea1483bd`, `subagent-Proof-Completeness-Researcher-research-7d63fe70`, `subagent-Repo-Hygiene-Researcher-research-78a4f90d`, `subagent-Theorem-Structure-Researcher-research-53daca8a` | all 5 share tip `e0e25eb05d2` "Add MFW papers: notation reference, tutorial, and complete mathematics" | 2026-07-14 | identical tip commit across all 5 — one piece of content, five duplicate branch names |
| `v26.7.12-close` | `f4e2ebe9eaa` "feat(v26.7.14): integrate new modules..." | 2026-07-14 | tag-like snapshot branch, not investigated further (out of scope: no worktree/directory) |

## What "merged" should look like

**Canonical path going forward: `/Users/sac/mfact` on `main`.** Evidence: it is the only path with the `origin` remote configured, it is the most recently committed line among everything checked (2026-07-29 vs. 2026-07-12/14/16 for every worktree branch), and `git rev-list` shows `main` is 32,581–32,585 commits ahead of the merge-base with every one of the six worktree branches — i.e. `main` has a large amount of history none of the worktree branches have.

**Important finding — the six worktree branches' fixes are not confirmed to have landed on `main`, and in several cases their target files no longer exist in their original form**, so this is NOT a simple "already merged, just delete" situation for the content; it IS a simple "already merged, just delete" situation for the working-directory checkouts themselves (see below — worktree removal never deletes the branch/commits). Checked directly against the current `main` tree:

- **G9** (`worktree-wf...-5`, "add tracked TYPE_INVENTORY_HASH generator"): no `TYPE_INVENTORY_HASH` file/generator found anywhere in `main`'s current tree outside the worktrees.
- **G10** (`worktree-wf...-6`, "add `[build-dependencies] cc = \"1\"` to `crates/mfact-core/Cargo.toml`"): `crates/mfact-core/` on `main` currently has **no `Cargo.toml` at all** (only `DESIGN.md` and a `target/` build-cache dir) — the crate layout has changed since this fix was written; it cannot be cherry-picked onto the current structure without a human deciding what "add the build-dependency" means now.
- **G33** (`worktree-wf...-10`, STASH_RECONCILIATION.md detached-HEAD correction): `release/STASH_RECONCILIATION.md` exists on `main` but no longer contains the word "detached" — the file's content has since changed independently.
- **G47** (`worktree-wf...-16`, "remove dangling `generated/evaluation.tex` citation from STANDING.md"): `STANDING.md` on `main` **still contains** the `generated/evaluation.tex` citation at line 152 — this fix does not appear to have landed.
- **G48** (`worktree-wf...-17`, pylab jira index drift for ticket 011/012): `pylab/docs/jira/26.7.7/tickets/index.md` exists on `main` and does reference ticket 012 rows, but I did not verify the specific "ticket 011 gap" language claimed fixed — needs a side-by-side diff, not just existence.
- **G15** (`worktree-wf...-19`, "mark 5 stub-only Phase-2 bridge dirs UNSTARTED in ROADMAP.md"): `ROADMAP.md` **does not exist anywhere in `main`'s current tree**; `git log --all --follow -- ROADMAP.md` shows the file's last touch, across every branch, is that same G15 commit — the file appears to have only ever existed on this worktree's lineage (or was deleted from `main` after this commit), so there is nothing on `main` to apply this fix to.

`worktree-wf_24b4eb65-119-19` is an **integration branch**: it contains merge commits for G9, G10, G33, G34, G47 and G48 (23 commits ahead of its merge-base with `main`), i.e. it already aggregates the fixes from worktrees `-5`, `-10`, `-16`, `-17`, and branch `worktree-wf...-11` (G34). It is the single most complete unmerged lineage among the six.

`worktree-wf_24b4eb65-119-6` is the most divergent individually: beyond its G10 fix it carries 9 more unique commits ("chore: regen artifacts", "chore: regen eval tex", "chore: fix countermodel proofs mechanically", "Fix UI build and configure GitHub pages deploy", "feat: Implement Constructive Exploit discipline, turbulence benchmark, and GgenReceiptEngine proptests", "chore: ruthlessly remove fake commit mining script", "chore: ruthlessly remove fake tests and sci-fi claims in iteration 2", "chore: commit final post-victory receipt and ledger artifacts", "chore: align generated artifacts with ttl templates") that are not present in `worktree-wf...-19`'s merge chain or on `main`.

**For every path other than the canonical repo, here is exactly what must happen before it can be deleted:**

- **All 6 worktrees under `.claude/worktrees/`** (`-5`, `-6`, `-10`, `-16`, `-17`, `-19`): removing the worktree **directory** is safe and does **not** delete the branch or its commits — `git worktree remove` only detaches the checkout; the branches (`worktree-wf_24b4eb65-119-{5,6,10,16,17,19}`) and every commit on them stay in `/Users/sac/mfact/.git` indefinitely and can be re-inspected or re-checked-out later. However `git worktree remove` refused outright when tried (`fatal: ... contains modified or untracked files, use --force`), because each has the inherited `.agents/` deletion in its working tree — so this is an uncommitted-changes case per the task's own rule and is marked MANUAL REVIEW REQUIRED below, even though the content itself is inherited/vacuous (identical to what's already true on `main`'s own working tree) rather than real unique work.
  - Separately, and higher-value: a human should decide what to do with the **branches** themselves once the directories are gone — either (a) discard them (if the G9/G10/G15/G33/G47/G48 fixes and worktree-6's 9 extra commits are no longer wanted, given the target files have moved on), or (b) diff `worktree-wf...-19` and `worktree-wf...-6` against current `main` file-by-file and hand-port whatever is still valid. This is a content decision, not a git-mechanics one — no command below performs it.
- **`mathlib-temp`**: an independent, broken clone of the public `leanprover-community/mathlib4` repo (unrelated history to `mfact`, already gitignored via `/mathlib-temp/`). Its own git metadata cannot even be read (`HEAD` unresolvable), so nothing can be committed, merged, or cherry-picked out of it. MANUAL REVIEW REQUIRED (a quick `ls`/eyeball for any accidentally-placed non-upstream file) before `rm -rf`, since a broken repo's on-disk state can't be trusted by tooling — but there is no salvageable git history here to preserve.
- **`mathlib_temp`**: an independent, readable clone of the same public upstream repo (`origin/master` at `f98b1aa39a5`, unrelated history to `mfact`, already gitignored via `/mathlib_temp/`). It has hundreds of uncommitted `D` (deleted-on-disk) entries against its own upstream checkout. Since this is a pure read-only mirror of a public upstream project (not a fork with local commits — `git log` shows only upstream commits), there is no unique work to lose, but per the task's own rule anything with uncommitted changes gets MANUAL REVIEW REQUIRED rather than an unattended delete.
- **`target/` and `crates/mfact-core/target/`**: standard Cargo build cache, covered by `.gitignore`'s `/target/` rule, fully regenerable by `cargo build`. Safe to delete directly, no review needed.
- **`research-papers/_archive/` (2.5G) and `web/` (29M)**: both are fully untracked inside the canonical repo. Git alone cannot tell whether this is intentional WIP staged for a future commit or a stray/accidental checkout — MANUAL REVIEW REQUIRED (see Open Questions).
- **`feature/mfw-fixes` branch**: 0 commits ahead of `main`, 75 behind — fully contained in `main`'s history. Safe to delete the branch ref directly (no directory exists for it, so no disk-space effect; listed for git-hygiene completeness only).

## Commands to run (in order), once approved

```bash
# 1. Safe, no review needed: reclaim regenerable Cargo build cache.
cd /Users/sac/mfact
rm -rf target
rm -rf crates/mfact-core/target

# 2. Safe, no review needed: delete the fully-merged, non-checked-out branch.
git branch -d feature/mfw-fixes
```

**MANUAL REVIEW REQUIRED — each of the 6 worktrees has uncommitted `.agents/` deletions and (for `-6`/`-19`) build-cache deletions.** After a human confirms `git -C <worktree> status --short` still shows only those (no new unrelated changes since this plan was written), run per worktree:

```bash
# MANUAL REVIEW REQUIRED before each of these 6 (uncommitted changes present):
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-5
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-6
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-10
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-16
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-17
git worktree remove --force /Users/sac/mfact/.claude/worktrees/wf_24b4eb65-119-19
# NOTE: this does NOT delete the branches or their commits. Deciding whether to
# also delete the branches (`git branch -D worktree-wf_24b4eb65-119-*`) is a
# separate, content-level decision -- see "What 'merged' should look like" above.
# Do not run `git branch -D` until a human has decided the G9/G10/G15/G33/G47/G48
# fixes and worktree-6's 9 extra commits are genuinely no longer needed.
```

**MANUAL REVIEW REQUIRED — `mathlib-temp` and `mathlib_temp` (unrelated-history vendor scratch clones, both dirty/broken):**

```bash
# MANUAL REVIEW REQUIRED: eyeball for any non-upstream file before deleting.
# mathlib-temp's own git metadata is unreadable (broken HEAD) -- ls it first:
ls -la /Users/sac/mfact/mathlib-temp
# mathlib_temp has hundreds of uncommitted deletions against a public upstream
# mirror -- confirm it holds no local edits worth keeping, then:
git -C /Users/sac/mfact/mathlib_temp status --short | wc -l
# Once reviewed and confirmed disposable:
rm -rf /Users/sac/mfact/mathlib-temp
rm -rf /Users/sac/mfact/mathlib_temp
```

**MANUAL REVIEW REQUIRED — untracked content of unclear intent (no command provided; see Open Questions):**

```bash
# Do NOT delete without review -- fully untracked, git cannot tell WIP from stray:
du -sh /Users/sac/mfact/research-papers/_archive
du -sh /Users/sac/mfact/web
```

## Open questions

- **`research-papers/_archive/` (2.5G, untracked)** — is this intentional accumulated research material staged for a future commit, or leftover scratch from an earlier pass that can be deleted? Git provides no signal either way (never staged, never committed). Needs the user's call.
- **`web/` (29M, fully untracked — zero files ever committed)** — same ambiguity: intentional in-progress UI work, or a stray checkout/build output that should have been gitignored? Needs the user's call before deletion or `git add`.
- **G9/G10/G15/G33/G47/G48 fix content** — I confirmed the *target files* on `main` either lack the fix (G47), no longer exist (G15, and the specific `Cargo.toml` for G10), or have since changed unrelated to the fix (G33). I did **not** do a full three-way diff for every one of these (e.g., G48's exact "ticket 011 gap" wording) — a human (or a follow-up pass) should diff each worktree's tip commit against `main`'s current file to decide whether any of this work is still wanted before the branches are discarded.
- **`worktree-wf_24b4eb65-119-6`'s 9 extra commits** ("Constructive Exploit discipline", "turbulence benchmark", "GgenReceiptEngine proptests", "remove fake commit mining script", "remove fake tests and sci-fi claims", UI/GitHub-pages build fix, etc.) — these read as substantive, not throwaway, but I did not verify whether their content is already present on `main` under different commits/paths. Needs review before the branch is discarded.
- **Why does every one of the 6 worktrees, and the main repo itself, show the identical `.agents/` (130-file) deletion?** This looks like a prior cleanup pass deleted `.agents/` scratch content from disk everywhere without committing the removal, rather than something worktree-specific. Confirm this is intentional (i.e., `.agents/` should be `git rm -r`'d from `main` and the `.gitignore`d going forward) before treating it as "nothing to see here" in future passes.
- **Should the 5 identical `subagent-*-research-*` branches (all pointing at the same commit `e0e25eb05d2`) be consolidated to one branch name?** Not disk-relevant (no worktree checkouts), but flagged as git-hygiene debt discovered during this pass.

## Merge Execution Log (2026-09-17)

Re-verified current state before acting (git status/log matched this doc's
"Current State" table exactly: same 130 `.agents/` deletions repo-wide, same
untracked `.claude/`, `.ggen/`, `docs/jira/`, `research-papers/_archive/`,
`web/`; two small incidental changes not in the doc — `.ggen-v2/receipt-log.jsonl`
and `.ggen-v2/receipt.json` modified, apparently by an unrelated background
ggen-sync process — left untouched throughout, not part of this pass).

**No deletion, discard, or destructive command was run.** Every action below is
either a real commit, a clean cherry-pick, a clean merge, or a push to a
repo's own already-configured `origin`. `.agents/` deletions were left exactly
as found (see "Left as-is" below) rather than decided either way.

### Landed on `/Users/sac/mfact` `main` (3 real commits, verified clean before applying)

For each, I re-checked the *current* main tree first (not just trusted the
plan doc), confirmed the pre-image text/files matched the source commit's
parent exactly, then `git cherry-pick --no-commit` + inspected the resulting
diff before committing with `git commit -F`.

1. **`315ed007281`** — `fix(STANDING.md): remove dangling generated/evaluation.tex citation (G47)`
   Cherry-picked from `worktree-wf_24b4eb65-119-16` commit `2f4f0b583ce`.
   Verified `STANDING.md:152` still had the exact dangling citation text on
   main before applying.
2. **`31e9ac60139`** — `docs(pylab): fix G48 jira index drift — note ticket 011 gap, index ticket_012 companions`
   Cherry-picked from `worktree-wf_24b4eb65-119-17` commit `a94ed53336c`.
   Verified all three referenced files (`ticket_012_crown_countermodel.md`,
   `ticket_012_receipt.md`, `ticket_012_workflow_state.md`) exist on main and
   the pre-patch `index.md` text matched exactly. This resolves the doc's own
   G48 open question — the fix does apply cleanly, unlike G9/G10/G15.
3. **`32e1ed65433`** — `docs(G33): correct STASH_RECONCILIATION.md's detached-HEAD state`
   Cherry-picked from `worktree-wf_24b4eb65-119-10` commit `587d307e3cc`.
   Verified the pre-patch hedge text ("or similar — from concurrent work
   branch" / "likely `feat/crown-jewel-wip` or similar") matched exactly;
   applied without conflict. (The doc's note that the file "no longer
   contains the word detached" was simply describing the pre-fix state, not
   independent unrelated drift — the fix applies cleanly.)

These 3 commits exist on **local** `main` only — see "BLOCKED: cannot push
`main`" below for why they have not been pushed to `origin`.

### Staged but NOT committed on `main` (pending Lean build verification — left uncommitted and documented, per the "preserve, don't guess" rule)

Cherry-picked cleanly (`git cherry-pick --no-commit`, zero conflicts) but
**left in the git index, uncommitted**, because verifying them means a full
`lake build`, which requires downloading/building Lean's entire pinned
Mathlib dependency (~1600+ modules) from scratch on this machine — started in
the background (`cd procint && lake build ProcInt.Release.PostRelease`,
PID 94788, log at
`/private/tmp/claude-501/-Users-sac/0ba1d5f8-a7cd-4073-b591-81c93e11b9dc/scratchpad/lake-build-postrelease.log`)
but still in progress (~1300/1600+ Mathlib modules built, zero failures so
far) when this pass had to conclude. Currently staged:

- **`packs/post-release-pack/templates/post_release_lean.tmpl` +
  `procint/ProcInt/Release/PostRelease.lean`** — from `worktree-wf_24b4eb65-119-11`
  commit `61468b4bc44` ("fix(G34): couple PostRelease crown-status witness to
  the real proof term"), reached via the doc's `worktree-wf...-19` integration
  branch. This is real, valuable hardening: it stops `crown_status_promoted`
  from being a check over hardcoded strings only, and adds a direct
  `#guard_msgs in #print axioms ProcInt.WfNet.sound_iff_shortCircuit_live_bounded`
  so a future `sorry` on the real crown theorem would break this file's own
  build, not just silently pass. Both the ggen template (source) and the
  rendered `.lean` file (output) were updated together per the Ledger Law.
  Applied via `git cherry-pick --no-commit`, zero conflicts.
- **12 new files under `procint/ProcInt/Playground/Multifractal/`** (+ one
  import line added to `procint/ProcInt/Playground.lean`) — from
  `worktree-wf_24b4eb65-119-19`'s unique commit `81484c6e673` ("feat(procint):
  add ProcInt.Playground.Multifractal Lean rail, verified buildable"). This
  commit was **not mentioned anywhere in this doc's original survey** — found
  during this pass by diffing `worktree-wf...-19`'s full unique-commit log
  against `main`. It is purely additive (12 new files, one new import line,
  zero existing files modified), correctly placed under the hand-authored,
  never-ggen-rendered `Playground/` namespace per `AGENTS.md`'s Repository
  Authorities table, and its own commit message documents it was individually
  `lake build`-verified against the pinned toolchain at the time it was
  authored. Applied via `git cherry-pick --no-commit`, zero conflicts.

**Still open**: run `lake build ProcInt.Release.PostRelease` (or
`lake build Playground`) to completion under `/Users/sac/mfact/procint`, read
the real output, and only then `git commit` these staged changes on `main`
(or `git restore --staged <files>` to back them out if the build fails — no
data is lost either way since the source commits remain intact and untouched
on `worktree-wf_24b4eb65-119-11` / `-19`).

### Independent nested repo discovered and fully synced: `web/mfact-ui`

**Not identified in the doc's original survey.** `web/` was recorded only as
"29M, fully untracked, zero files ever committed" — true from the outer
`mfact` repo's point of view, but `web/mfact-ui/` is itself a complete,
independent git repository with its own `origin` remote
(`github.com/seanchatmangpt/mfact-command-center.git`), entirely separate
history from `mfact`, and real unpushed/uncommitted work sitting in it:

1. Committed the uncommitted working-tree state as-is:
   `2f7fa3f34b751b3a41b611b7a540a025699a672b` — `chore: capture in-progress
   UI/wasm/test work found during mfact merge audit` (22 files: real
   AtomVM wasm build growing from an 8-byte stub to 48KB, App/
   AutonomicSimulationManager/SemanticGraph/TTLIngestion/wargames component
   changes, new crawl/scan helper scripts, a new websocket Playwright spec;
   the one deletion, `test-results/.last-run.json`, is an ephemeral
   Playwright run-result cache file, not source).
2. Its local `main` was 2 commits ahead / 4 behind its own `origin/main`
   (diverged, not simply behind). Verified with the non-mutating
   `git merge-tree --write-tree main origin/main` that the merge was
   conflict-free before touching anything, then ran the real merge:
   `7520ed6bc7b9d64677f087bea05cbee070367f86` — `Merge remote-tracking branch
   'origin/main'` (brought in `.chatmangpt/namespace.toml`, a GitHub Actions
   workflow, `FORWARD_DEPLOYMENT.md`, `ggen.toml`, and 12 new `ontology/*.ttl`
   files — zero conflicts, zero overlap with the local-only commit).
3. Pushed to its own already-configured `origin`:
   `git push origin main` → `725dd0d..7520ed6 main -> main` (plain
   fast-forward-compatible push, no force). **This repo (`web/mfact-ui`) is
   now fully committed, merged, and pushed — nothing left to reconcile there.**

**Still open**: whether `web/mfact-ui` (a real, separately-named,
separately-hosted product — "MFACT Command Center" / `chatmangpt.com`)
should be `git subtree add`-ed into the canonical `mfact` repo as a
subdirectory, or intentionally left as its own repo (current state — just
checked out for convenience under `mfact/web/`, not otherwise connected).
The plan doc did not address this because the nested `.git` was not
discovered until this pass. Per this task's own hard constraint, I did not
attempt a subtree import myself since it isn't clearly what the original
doc called for — flagging for a human decision. (Independent of that
decision, the content itself is now safe: committed and pushed to
`mfact-command-center`'s own origin.)

### BLOCKED (new, major finding): `/Users/sac/mfact`'s local `main` and its own `origin/main` have diverged — the 3 (+2 pending) commits above cannot be pushed

Re-ran `git fetch origin && git rev-list --left-right --count main...origin/main`
as part of re-verifying current state, and it does **not** match this doc's
framing of `origin` as simply "behind." The two have a common ancestor
(`945bfca5f1a91c4a20b97705b65fc695d16f973e`) but have genuinely diverged since:

- **Local `main`**: 32,588 commits not on `origin/main` (32,651 total).
- **`origin/main`**: 48 commits not on local `main` (111 total) — and these
  are real, current project work (recent PR merges: "Merge PR #2: manufacture
  wasm4pm D1 Lean correspondence", "assimilate ForcedTop25 qualification
  capsule", a `ci(verif)`/D1-ggen-projection campaign, a thesis addition,
  namespace binding to `chatmangpt.com`, etc.) — **not** stale content local
  is fine to ignore.

Root cause (observed, not guessed): local `main`'s tree contains the entire
vendored Mathlib4 project merged in directly at the repository root (`Archive.lean`,
`Mathlib/`, `Counterexamples/`, `MathlibTest/`, etc., alongside `mfact`'s own
`procint/`, `pylab/`, `STANDING.md`, ...), with Mathlib4's full upstream git
history (oldest local-only commits are literally Mathlib's own "initial
commit" / "fix imports" / "dumping my ForMathlib collection") merged into
mainline history. `origin/main`'s tree has no such vendored Mathlib subtree
at the root — it presumably relies on Lake fetching Mathlib as a normal
dependency (confirmed: the `lake build` started above auto-cloned Mathlib
into its own package cache rather than expecting it vendored).

I attempted `git push origin main` once, expecting and getting exactly a
git-native, non-destructive rejection (confirms the divergence without
risking anything):

```
! [rejected]  main -> main (non-fast-forward)
error: failed to push some refs ... tip of your current branch is behind its remote counterpart
```

**I did not attempt to merge `origin/main` into local `main`, rebase either
side, or force-push.** This is exactly the class of decision the task's hard
constraints reserve for a human: reconciling a 32,588-vs-48 commit
divergence with a plausible accidental-vendoring root cause on one side is
an architectural decision, not a mechanical merge — a plain `git merge` here
would produce a single merge commit entangling mfact's real history with an
entire foreign upstream project's commit history, which is not something to
do speculatively.

**Consequence for this pass's own 3 (+2 staged) commits**: they are real,
verified-clean, and sitting safely on local `main` — but cannot reach
`origin` until a human decides how `main` and `origin/main` should be
reconciled. Nothing is at risk of loss (all 5 are ordinary local commits,
visible in `git log`/`reflog` indefinitely), but they are not yet "pushed
where a remote exists" for the `mfact` repo itself, unlike `web/mfact-ui`
above.

### Confirmed, not touched (matches doc; re-verified this session)

- **G9, G10, G15**: re-confirmed their target files/structures still do not
  exist anywhere in main's current tree (no `TYPE_INVENTORY_HASH` file, no
  `crates/mfact-core/Cargo.toml`, no `ROADMAP.md`). Left exactly as the doc
  found them — no fix applied, no decision forced.
- **`worktree-wf_24b4eb65-119-6`'s remaining unique commits** (beyond the
  now-superseded G10): tested a **non-mutating** `git merge-tree --write-tree
  main worktree-wf_24b4eb65-119-6` (no working-tree or index changes) — it
  reports real conflicts in `AGENTS.md` and `.ggen-v2/receipt*.json`, so a
  wholesale merge is not safe. Individually inspected the largest remaining
  commit, `c7413cb352e` ("feat: Implement Constructive Exploit discipline,
  turbulence benchmark, and GgenReceiptEngine proptests") — it rewrites
  `AGENTS.md` wholesale (208 lines) and commits `crates/mfact-core/target/`
  build-cache noise alongside real `crates/mfact-core/src/*.rs` sources;
  current main's own `AGENTS.md` (this file) documents `crates/mfact-core` as
  "currently BLOCKED, no source exists" as a **stated current design
  position**, not an oversight, so reviving old Rust source here would
  override a design decision, not perform a mechanical merge. Left untouched,
  flagged for human review rather than cherry-picked.
- **`feature/mfw-fixes`**: re-confirmed 0 ahead / 78 behind `main` (was 75 in
  the doc — main has moved 3 commits since the doc was written, still fully
  contained). No merge needed, nothing to capture.
- **The 5 `subagent-*-research-*` branches**: re-confirmed all 5 share tip
  `e0e25eb05d2`, and additionally confirmed (`git merge-base --is-ancestor`)
  that commit is **already an ancestor of `main`** — the content is not just
  duplicated 5 times, it is already fully merged. Nothing to capture; purely
  a branch-naming hygiene item for the separate deletion pass.
- **`mathlib-temp`**: `ls -la` shows only a `.git/` directory — zero checked-out
  files of any kind. Nothing to lose; confirms the doc's assessment.
- **`mathlib_temp`**: re-ran `git status --short | wc -l` → 8972 (doc said
  "hundreds"; grown since, still 100% `D` entries, i.e. still purely deletions
  against the public upstream mirror, still zero local commits/unique
  content). No change to the doc's conclusion.
- **`.agents/` deletions (130 files, repo-wide + all 6 worktrees) — left
  exactly as found, not committed, not restored.** This is a genuine "do not
  decide by discarding, and do not guess" case: committing the deletion as a
  real commit was available as an option (it would be a normal, reversible
  commit, not a destructive discard), but the doc explicitly flags that a
  human should first confirm the deletions were intentional across every
  worktree before that's treated as routine — so I left the working trees
  exactly as this pass found them everywhere (main and all 6 worktrees),
  making no judgment call either way. `.mfact/hook-events.jsonl`/pre-commit
  hook does not fire on this (not a ledgered-generated path), so nothing
  else depends on this decision being made immediately.
- **`.ggen-v2/receipt-log.jsonl` / `.ggen-v2/receipt.json`** (main, modified,
  not in the original doc): a single new ggen-sync receipt chain entry,
  apparently from an unrelated background/scheduled process on this machine
  (unrelated to this merge pass). Left untouched, uncommitted, undocumented
  further — not part of the duplicate/worktree content this pass targets.

### Not touched at all (out of scope / deletion-only, deferred as instructed)

`target/`, `crates/mfact-core/target/`, `research-papers/_archive/` (still
2.5G, contents unchanged: `bio_signals`, `hyperdimensional_cognitive`, `mfsca`,
`minimal_measures`, `ortac_plus`, `signal_criticality`), and all 6
`.claude/worktrees/wf_24b4eb65-119-*` checkouts — no worktree removal, no
branch deletion, no `rm` of any kind was run anywhere in this pass.
