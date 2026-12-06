# mfact: land or delete remote branch `v26.7.12-close`

- Standing: OPEN
- Created: 2026-09-19 (v26.9.19 gh survey wave)
- Source: remote branch `v26.7.12-close` — not merged into `main`, no open PR
- Evidence: `git branch -r --no-merged origin/main` lists it; absent from `gh pr list` heads

## Work to complete
- Decide: open a PR (`gh pr create -R seanchatmangpt/mfact --head v26.7.12-close`) or delete (`git push origin --delete v26.7.12-close`).
- If superseded, delete; otherwise land through review.

## Acceptance
- After `git fetch --prune`, `git branch -r --no-merged origin/main` no longer lists `v26.7.12-close`.

## History
- 2026-09-19 | OPEN | survey found PR-less unmerged branch | v26.7.12-close | decision pending
