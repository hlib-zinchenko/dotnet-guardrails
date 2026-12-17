<!--
Template: becomes docs/agents/issue-tracker.md when the project's issues live in GitHub Issues.
ADOPT.md says how. Fill its setup placeholders (ADOPT.md, step 4), and drop this
comment.
-->

# Issue tracker: GitHub Issues

Issues for this repo live in GitHub Issues in `<owner>/<repo>`. Use the `gh` CLI for every
operation. Inside a clone, `gh` finds the repo from `git remote -v`.

## Read an issue

```bash
gh issue view <n> --json number,title,body,labels,comments
```

GitHub shares one number space between issues and pull requests, so `#42` may be either. Try
`gh pr view 42`, then `gh issue view 42`.

## Find existing issues

```bash
gh search issues --repo <owner>/<repo> "<words>"
gh issue list --state open --label <label> --json number,title,labels
```

## Create an issue

```bash
gh issue create --title "<title>" --label <label> --body-file - <<'EOF'
<body>
EOF
```

## Make a sub-issue

Create it under its parent with `gh issue create --parent <parent> ...`, or attach an existing
one with `gh issue edit <parent> --add-sub-issue <child>` (`gh` 2.94 or later).

With an older `gh`, use the API. It takes the child's database id, not its number:

```bash
child_id=$(gh api repos/<owner>/<repo>/issues/<child> --jq .id)
gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id="$child_id"
```

## Add a blocker

Blocking uses GitHub's issue dependencies. The API takes the blocker's database id:

```bash
blocker_id=$(gh api repos/<owner>/<repo>/issues/<blocker> --jq .id)
gh api --method POST repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by -F issue_id="$blocker_id"
```

Where dependencies aren't available, put `Blocked by: #<n>, #<n>` at the top of the issue body.

## List sub-issues and their blockers

```bash
gh api repos/<owner>/<repo>/issues/<parent>/sub_issues --jq '.[] | {number, title, state}'
gh api repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by --jq '.[] | {number, state}'
```

An issue is unblocked when every blocker is closed.

## Labels

| Role | Label |
|---|---|
| Waits on an answer from a person | `needs-info` |
| Fully specified; an agent can take it | `ready-for-agent` |
| Needs a person to implement it | `ready-for-human` |

Add and remove with `gh issue edit <n> --add-label <label>` and `--remove-label <label>`.
Create a missing label once with `gh label create <label>`.

## Comment

```bash
gh issue comment <n> --body-file - <<'EOF'
<comment>
EOF
```

## Link a pull request

Put `Closes #<n>` in the pull request body, one line per issue. GitHub closes the issues when the
pull request merges into the default branch. A merge into any other branch, such as a parent
branch, closes nothing.

## Link back to the request

When requests live in GitHub and the issues live somewhere else, comment on the request issue with
the URL of the issue that tracks it.
