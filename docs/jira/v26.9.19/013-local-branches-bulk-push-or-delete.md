# mfact: triage 14 local-only branches

- Standing: OPEN
- Created: 2026-09-19 (v26.9.19 gh survey wave)
- Source: local branches with commits not on `origin/main` and no upstream
- Evidence: `git rev-list --count origin/main..<branch>` > 0 for each: main:32588 subagent-Computability-Researcher-research-a34cd77d:32562 subagent-Documentation-Researcher-research-ea1483bd:32562 subagent-Proof-Completeness-Researcher-research-7d63fe70:32562 subagent-Repo-Hygiene-Researcher-research-78a4f90d:32562 subagent-Theorem-Structure-Researcher-research-53daca8a:32562 v26.7.12-close:170 worktree-wf_24b4eb65-119-10:1 worktree-wf_24b4eb65-119-11:1 worktree-wf_24b4eb65-119-16:1 worktree-wf_24b4eb65-119-17:1 worktree-wf_24b4eb65-119-19:27 worktree-wf_24b4eb65-119-5:1 worktree-wf_24b4eb65-119-6:14

## Work to complete
- Triage each branch: push (`git push -u origin <branch>`) or delete after confirming the commits are obsolete/recoverable. Batch the work; record decisions in History.

## Acceptance
- Every listed branch is pushed or deleted; no local-only branch with unique commits remains.

## History
- 2026-09-19 | OPEN | survey found 14 local-only branches | full list above | triage pending
