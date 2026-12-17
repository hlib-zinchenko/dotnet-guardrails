<!--
Template: becomes docs/agents/issue-tracker.md, or its "Requests" part, when the project uses
Linear. ADOPT.md says how. Fill its setup placeholders (ADOPT.md, step 4), and drop this
comment.
-->

# Issue tracker: Linear

Issues for this repo live in Linear, team `<TEAM>`. Reach it through the Linear connector (MCP).
If it isn't available, tell the user and stop.

An issue id looks like `<TEAM>-123`.

## Read an issue

Read the title, description, status, labels, comments, sub-issues, relations and attachments.

## Find existing issues

Search the team's issues by words.

## Create an issue

Create it in team `<TEAM>`.

## Make a sub-issue

Create the child with its parent set to the parent issue.

## Add a blocker

Add a "blocked by" relation from the issue to its blocker.

## List sub-issues and their blockers

Read the parent's sub-issues, then each one's "blocked by" relations. An issue is unblocked when
every blocker is done or canceled.

## Labels

| Role | Label |
|---|---|
| Waits on an answer from a person | `needs-info` |
| Fully specified; an agent can take it | `ready-for-agent` |
| Needs a person to implement it | `ready-for-human` |

## Comment

Add a comment to the issue. Write it for someone who hasn't seen this conversation or the code.

## Link a pull request

Use the issue's branch name (Linear offers one, such as `<user>/<team>-123-short-name`), or put
`Fixes <TEAM>-123` in the pull request body. With Linear's integration for the code host
installed, the issue moves to done when the pull request merges.

## Link back to the request

When requests live in Linear and the issues live somewhere else, add the issue's URL to the
request as a link attachment.
