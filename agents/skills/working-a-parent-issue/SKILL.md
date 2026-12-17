---
name: working-a-parent-issue
description: Orchestrate a parent issue with sub-issues - a parent branch, one sub-agent per sub-issue, a fresh review agent, merges into the parent branch, and one final pull request. Use when the user gives a parent issue to work on.
---

# Working a parent issue

You orchestrate; sub-agents write and review the code. The request covers pushing these branches,
opening the sub-issue pull requests and merging them into the parent branch. It doesn't cover the
merge into `<main>`.

You are the session model. Keep the planning, the merge decisions and the reports to the user.

`docs/agents/issue-tracker.md` says how to do each tracker operation named below in quotes.

## 1. Plan from the tracker

"Read an issue" for the parent, then "List sub-issues and their blockers". Order the work by those
relations and by any "Blocked by" line in a body. Work that shares a layer, such as two changes
to the same data model, usually goes one after another. Independent pieces can run in parallel
once what they need is merged.

Done when every sub-issue has a place in the order, and you have told the user the order.

## 2. Create the parent branch

One worktree on branch `parent/<n>`, from an up-to-date `origin/<main>`, pushed so pull requests
can target it:

```bash
git fetch origin
git worktree add -b parent/<n> ../worktrees/<n> origin/<main>
git -C ../worktrees/<n> push -u origin parent/<n>
```

## 3. One sub-agent per sub-issue

Pick the model by the work. The names are Claude's; map them to your agent's strongest, middle
and smallest models.

| Work | Model |
|---|---|
| A change to the data model, or one that spans several modules or projects | Opus |
| Any other code change | Sonnet |
| A change to copy or translations only | Haiku, then a Sonnet review |
| Review and fixes of a pull request | Opus for core and back-end code, Sonnet for UI. Always a fresh agent. |
| Worktree setup, updating the parent worktree after a merge | Haiku, or a script |
| Reading CI, and merging a pull request the review cleared | Haiku |
| Reading a CI log and summing up the failure | Haiku. A Sonnet agent does the fix. |

Haiku does bounded steps with a known result. It doesn't write code, review a pull request or fix
build errors.

Every brief states the task, the sub-issue, the parent issue and the worktree path. A brief for an
agent that writes or edits a doc also says "call the `writing-docs` skill first".

Every sub-issue gets its own worktree, next to the parent's:

```bash
git -C ../worktrees/<n> pull --ff-only
git worktree add -b sub/<n>-<sub> ../worktrees/<n>-<sub> parent/<n>
```

For each sub-issue:

1. An implementing agent works on `sub/<n>-<sub>` and opens a pull request **into `parent/<n>`**.
2. A fresh review agent reviews the pull request, fixes what it finds, and pushes to the same
   branch. It reports what it could not fix.
3. Read `<required-check>` on the pushed head. If the review left nothing open and the check
   passed, merge the pull request, then update the parent worktree.
4. If something is open or the check failed, start one more fresh agent to fix it, then repeat
   step 3. If it is still not clean, stop and tell the user. Two rounds is the limit.
5. Only after a merge, start the agent for the next sub-issue that depends on it.

When CI runs fewer checks on pull requests into `parent/<n>` than on pull requests into
`<main>`, both agents run the missing ones locally: the implementing agent before it opens the
pull request, the review agent before it clears it. The pull request body says which ran.

## 4. Finish

1. Open one pull request from `parent/<n>` into `<main>`. "Link a pull request" for every
   sub-issue and the parent: merging into the parent branch closed none of them.
2. Read `<required-check>` when the run finishes. Fix a failure on `parent/<n>` and push.
3. Tell the user the pull request is ready. Merge it only when the user asks.
