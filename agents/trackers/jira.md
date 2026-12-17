<!--
Template: becomes docs/agents/issue-tracker.md, or its "Requests" part, when the project uses Jira.
ADOPT.md says how. Fill its setup placeholders (ADOPT.md, step 4), keep only the access route
the user has, and drop this comment.
-->

# Issue tracker: Jira

Issues for this repo live in the Jira project `<KEY>` at `<site>.atlassian.net`. Reach Jira
through `<the Atlassian connector (MCP) | the acli CLI>`. If neither is available, tell the user
and stop; don't scrape the web UI.

An issue key looks like `<KEY>-123`.

## Read an issue

Read the summary, description, status, labels, comments, sub-tasks, issue links and
attachments. Images and attachments carry part of the spec: open them too.

## Find existing issues

Search with JQL, for example `project = <KEY> AND text ~ "<words>" ORDER BY created DESC`.

## Create an issue

Create it in project `<KEY>` with the issue type `<Story | Task>`. Write the description in the
format the tool takes (Markdown for the connector, Atlassian Document Format for the REST API).

## Make a sub-issue

Create the child with its `parent` field set to the parent's key. A parent `<Epic | Story>`
takes `<Story | Sub-task>` children.

## Add a blocker

Add an issue link of type "Blocks": the blocker *blocks* the issue, and the issue *is blocked
by* the blocker.

## List sub-issues and their blockers

Children: JQL `parent = <KEY>-<n>`. Blockers: the issue's links of type "is blocked by". An issue
is unblocked when every blocker is in a done status.

## Labels

| Role | Label |
|---|---|
| Waits on an answer from a person | `needs-info` |
| Fully specified; an agent can take it | `ready-for-agent` |
| Needs a person to implement it | `ready-for-human` |

## Comment

Add a comment to the issue. Write it for someone who hasn't seen this conversation or the code.

## Link a pull request

Put the issue key in the branch name and the pull request title, for example
`feat/<KEY>-123-short-name`. With Jira's integration for the code host installed, the issue then
shows the branch and the pull request. Move the issue to done when the pull request merges,
unless an automation rule does it.

## Link back to the request

When requests live in Jira and the issues live somewhere else, add the issue's URL to the
request as a web link (a remote link).
