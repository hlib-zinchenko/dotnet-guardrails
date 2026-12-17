---
name: planning-a-story
description: Turn a story, spec or feature request (a tracker link, an id, or pasted text) into an implementation plan, then into issues. Use when the user gives one to plan, split or file. It writes no code.
---

# Planning a story

When the user gives a story, the result is a plan and then issues. Implementation starts only when
the user asks for it: then use the `working-a-parent-issue` skill for a parent issue, or "Working
a single issue" in `CLAUDE.md`.

`docs/agents/issue-tracker.md` says where requests come from, where issues live, and how to do
each tracker operation named below in quotes. When requests live in another tool than the
issues, do the operations on the story in its "Requests" part.

## 1. Read and check

- "Read an issue" for the story: its description, comments, sub-tasks, links, and its images and
  attachments. Pasted text needs no tracker.
- "Find existing issues" that already track it. Update those instead of filing duplicates.
- Check the story against the code and the docs. Say what is already built, and what the story
  takes for granted that the code doesn't have.

Done when you can name every part of the code the story changes. The searches are lookups: a
small, fast model can run them.

## 2. Plan and ask

Present the plan:

- what changes in each project or layer;
- the proposed issues: one issue, or a parent with sub-issues;
- the order between them;
- every open question.

Ask the user the questions.

- **The user can answer:** fold the answers into the plan.
- **The user can't answer:** post those questions as one comment on the story ("Comment"),
  written for someone who hasn't seen this conversation or the code. Show the user what you
  posted.

**Wait for the user to approve the plan** before you create any issue, whether or not questions
are still open.

## 3. Create the issues

You write the plan. Once the user approves it, these steps are mechanical, and a small, fast
model can run them from the approved plan.

- **One coherent change:** a single issue.
- **Anything bigger:** a parent issue with sub-issues ("Make a sub-issue"), each one a piece that
  one agent can finish and one pull request can carry.
- Every issue links the story, unless the issue *is* the story.
- Set the order as tracker relations ("Add a blocker"). The `working-a-parent-issue` skill reads
  them.
- Labels ("Labels"): an issue that waits on an unanswered question gets `needs-info`, and so does
  its parent; its body lists the question and links the comment. A fully specified issue gets
  `ready-for-agent`.

## 4. Link back

When the story lives in another tool than the issues, "Link back to the request" with the parent
(or single) issue.

## Answers that arrive later

When the user says a question is answered, read the story's comments, update the issues it
affects, and swap `needs-info` for `ready-for-agent`. An issue labelled `needs-info` waits. In a
parent flow, do the sub-issues it doesn't block and report the rest.
