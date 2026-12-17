# Pattern: testing a pull request locally

This is a description, not a file to copy. Build it for a project only when the user asks. It
needs a stack per worktree first (`worktree-stacks.md`).

## The problem

The user wants to try a pull request on their own computer before it merges, whoever wrote it:
an agent in another worktree, an agent on another computer, or a person. Running the branch on a
fresh database hides the one thing that breaks in production: migrations that fail on existing
data.

## The shape that works

A script takes the pull request number and does the setup; a skill tells the agent when to run
it and what to tell the user.

1. Make the worktree `../worktrees/pr-<N>` at the pull request's **base** branch, and take a slot.
2. Start the API on the base branch and seed the slot. Then stop the API.
3. Switch the worktree to the pull request's head. When the pull request is behind its base,
   merge the base into it locally, without pushing.
4. Build and start the pull request's API. It migrates the seeded database. Wait for the health
   endpoint.
5. Start the clients, then print the URLs and the test members.

Two more modes:

- `--refresh` pulls new commits and rebuilds on the same database, so only the new migrations
  run. It stops when a migration that already ran was changed; then start again.
- `--done` deletes the slot and the worktree. It stops when the worktree holds changes or commits
  that aren't pushed, and goes ahead only with `--force`.

## Rules for the skill

- Hand over the URLs, the test members and what the pull request changes, then wait. The stack
  stays up until the user confirms or rejects the pull request.
- A fix made here goes to the pull request's branch with `git push origin HEAD:<head branch>`.
  When the script merged the base, the push carries that merge too: tell the user first.
- Merge only on a clear yes to this pull request, and only when the required CI check passed.
- Run `--done` when the user is finished, whether the pull request merged or not.
