# mfact: land or delete remote branch `feature/mfw-fixes`

- Standing: OPEN
- Created: 2026-09-19 (v26.9.19 gh survey wave)
- Source: remote branch `feature/mfw-fixes` — not merged into `main`, no open PR
- Evidence: `git branch -r --no-merged origin/main` lists it; absent from `gh pr list` heads

## Work to complete
- Decide: open a PR (`gh pr create -R seanchatmangpt/mfact --head feature/mfw-fixes`) or delete (`git push origin --delete feature/mfw-fixes`).
- If superseded, delete; otherwise land through review.

## Acceptance
- After `git fetch --prune`, `git branch -r --no-merged origin/main` no longer lists `feature/mfw-fixes`.

## History
- 2026-09-19 | OPEN | survey found PR-less unmerged branch | feature/mfw-fixes | decision pending
