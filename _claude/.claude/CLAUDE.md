# Rules for every project

## Worktrees

Based on dev-agent's hard rules (`AGENTS.md`, rules 1 and 2), made general.

1. **Each repo states whether you may commit on, and push to, `main`.** The decision belongs in
   the repo's own instruction file (`CLAUDE.md` or `AGENTS.md`). If it is not stated there, ask me
   before the first commit, then write my answer into that file.
2. **Use worktrees when `main` is closed, or when the repo already has a `worktrees/` folder.**
   Then edit only inside `worktrees/<task>/`: the repo's own checkout stays clean on `main` and is
   only pulled. For each task, make `worktrees/<task>/` at the top of the repo, on a branch named
   after the task, and do all the work there. Not under `.claude/worktrees/`, and not in a second
   clone next to the repo.
   When `main` is open and the repo has no `worktrees/` folder, work in the repo's own checkout,
   on `main` or on a branch you check out there, unless something else says otherwise.
3. `worktrees/` is never committed: make sure the repo's `.gitignore` lists it before the first one.
4. When the task's pull request is merged or closed, remove its worktree. Ask before removing one
   that has work not yet pushed.

## Replies

- **No emoji** (2026-12-23). My terminal draws them as empty boxes: a table of ticks and crosses
  is unreadable. Write "yes" and "no", or plain words.

## Subagents

- **Haiku for routine delegated work; the most expensive model only for hard tasks**
  (2026-12-10). My allowance for the top model is limited.

A project's own instruction file wins where it says something different.
