<!--
Template: becomes docs/agents/issue-tracker.md, or its "Requests" part, when the project uses
Shortcut. ADOPT.md says how. Fill its setup placeholders (ADOPT.md, step 4), and drop this
comment.
-->

# Issue tracker: Shortcut

Issues for this repo live in Shortcut, in the workspace `<workspace>`, team `<team>`. Reach it
through the Shortcut connector (MCP). Load its tools with the tool search; if none turn up, tell
the user the connector isn't available and stop.

A story id looks like `sc-123`.

## Read an issue

Read the story's description, comments, sub-tasks, story links, epic, and its images and
attachments. Attachment URLs don't open directly: read them with the connector's file tool.

## Find existing issues

Search stories by words, and check the story's external links and comments for issues that
already track it.

## Create an issue

Create a story in team `<team>`. Pick its type: feature, chore or bug.

## Make a sub-issue

Create the child as a sub-task of the parent story. For work bigger than one story, use an epic
as the parent and stories as its children.

## Add a blocker

Add a story link: the blocker *blocks* the story.

## List sub-issues and their blockers

Read the parent's sub-tasks (or the epic's stories), then each child's story links of type
"blocked by". A story is unblocked when every blocker is done.

## Labels

| Role | Label |
|---|---|
| Waits on an answer from a person | `needs-info` |
| Fully specified; an agent can take it | `ready-for-agent` |
| Needs a person to implement it | `ready-for-human` |

## Comment

Add a comment to the story. Write it for someone who hasn't seen this conversation or the code.

## Link a pull request

Put the story id in the branch name, for example `feat/sc-123-short-name`, or in the pull request
body. With Shortcut's integration for the code host installed, the story then shows the pull
request and can move to done when it merges.

## Link back to the request

When requests live in Shortcut and the issues live somewhere else, add the issue's URL to the
story's external links. The connector's "add" field appends; the field that sets the whole list
replaces the links already there.
