# mfact: land or delete remote branch `tps/ws3-ggen-sync-only-20260828-00`

- Standing: OPEN
- Created: 2026-09-19 (v26.9.19 gh survey wave)
- Source: remote branch `tps/ws3-ggen-sync-only-20260828-00` — not merged into `main`, no open PR
- Evidence: `git branch -r --no-merged origin/main` lists it; absent from `gh pr list` heads

## Work to complete
- Decide: open a PR (`gh pr create -R seanchatmangpt/mfact --head tps/ws3-ggen-sync-only-20260828-00`) or delete (`git push origin --delete tps/ws3-ggen-sync-only-20260828-00`).
- If superseded, delete; otherwise land through review.

## Acceptance
- After `git fetch --prune`, `git branch -r --no-merged origin/main` no longer lists `tps/ws3-ggen-sync-only-20260828-00`.

## History
- 2026-09-19 | OPEN | survey found PR-less unmerged branch | tps/ws3-ggen-sync-only-20260828-00 | decision pending
