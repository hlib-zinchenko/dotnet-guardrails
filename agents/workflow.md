<!--
Template: sections to merge into a project's agent instructions (CLAUDE.md or AGENTS.md).
ADOPT.md says how. Fill its setup placeholders (ADOPT.md, step 4), and drop this
comment.
-->

## Work in a worktree

Every change to files in this repo starts in its own worktree, cut from an up-to-date
`origin/<main>`. That holds however small the request is. The main checkout stays on a clean
`<main>`, so another agent can start its own worktree from it at any time. Reading code, answering
questions and planning need no worktree.

```bash
git fetch origin
git worktree add -b <type>/<short-name> ../worktrees/<short-name> origin/<main>
```

Worktrees live in `../worktrees/`, next to the clone, so every agent and the user find them in one
place. Create them with `git worktree add`, not with an agent tool's own worktree option. Commit,
push and open the pull request from the worktree. Leave the worktree in place until the user asks
to remove it.

## Working a single issue

For one issue that is not a parent with sub-issues:

1. Read the issue, its labels and its comments (`docs/agents/issue-tracker.md`).
2. Start a worktree, as in "Work in a worktree".
3. Implement it. Run the formatter, the build and the tests in "Commands". Done when all three
   pass.
4. Open a pull request into `<main>` that closes the issue (`docs/agents/issue-tracker.md`, "Link a
   pull request").
5. Read `<required-check>` when the CI run finishes. Fix a failure and push. Done when it passes.

## Skills for bigger flows

When a task matches a row, your first action is to call the Skill tool with that skill name. Do
this before you read code, plan or ask questions. The flow is not in this file, so you cannot do
the task without the skill.

| Task | Skill to call |
|---|---|
| The user gives a story, spec or feature request to plan or to file as issues | `planning-a-story` |
| The user gives a parent issue with sub-issues to work | `working-a-parent-issue` |
| You are about to create or edit any Markdown doc (`docs/`, ADRs, READMEs, `CLAUDE.md`) | `writing-docs` |

A brief that asks a sub-agent to write or edit a doc says "call the `writing-docs` skill first".
Only the orchestrating agent needs `working-a-parent-issue`.

## Rules

- Merge into `<main>` only when the user asks you to merge that pull request. Approval of a plan
  or of an earlier merge doesn't count.
