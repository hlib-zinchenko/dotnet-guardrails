# Adopting dotnet-guardrails

This file is for an AI agent that a user pointed here to bring dotnet-guardrails into their
project. People can follow it too.

dotnet-guardrails is a set of **modules**: build strictness, formatting, type rules, agent rules,
agent workflows and an issue-tracker setup. A project takes the modules that fit it, adapted to
its own names. Copying everything is the wrong result.

## Steps

### 1. Get a pinned copy

Clone this repository outside the user's project, and note the commit:

```bash
git clone --depth 1 https://github.com/hlib-zinchenko/dotnet-guardrails <scratch dir>/dotnet-guardrails
git -C <scratch dir>/dotnet-guardrails rev-parse --short HEAD
```

Every file below comes from that copy. The commit goes in your report and in the commit message,
so a later sync can diff from it.

### 2. Survey the project

Read the project before you ask anything. Done when you can answer each of these:

- New project or existing code? How big (projects, lines)?
- Solution file (`.slnx` or `.sln`), target frameworks, SDK in `global.json`.
- Where tests live, and the test framework (xUnit v3 on Microsoft Testing Platform, or other).
- What already exists: `Directory.Build.props`, `Directory.Packages.props`, `.editorconfig`,
  analyzers, local tools, `CLAUDE.md` or `AGENTS.md`, `.claude/skills/`.
- EF Core? Base types for entities and ids? A clock abstraction? A `Result` type? Endpoint,
  handler or request base types?
- Git: default branch, remote and code host (GitHub, GitLab, other), CI and its required check.
- Docker Compose with a database? Signs of agents working in parallel (worktrees)?
- Which agent the user runs: Claude Code reads `CLAUDE.md` and `.claude/skills/`; most others
  read `AGENTS.md`.

### 3. Ask the user

Ask in one round, with a question tool when you have one. Recommend an answer for each, based on
the survey.

1. **Modules:** which ones to take (the catalog below). Say which you recommend and why.
2. **Requests:** where do stories, specs or feature requests come from? (GitHub Issues, Jira,
   Shortcut, Linear, another tool, or chat only.)
3. **Issues:** where does the work the agents pick up live? Often the same tool as requests.
4. **Access:** how do you reach each tool? (`gh` CLI, a connector (MCP), another CLI.) Ask for
   the project key, team or workspace names. Never write a token into a file.

Done when every module is taken or skipped, and every placeholder the taken modules need has a
value.

### 4. Apply

Work on a branch, in a worktree when the project uses them. Apply the taken modules in catalog
order. For each file:

- **The project has no such file:** copy it, then adapt it.
- **The project has one:** merge into it. Where its settings conflict with this one, keep the
  project's and list the conflict in your report. Ask when the conflict changes behavior.

Replace every `Sample.`/`Sample.Core` and `MyApp.` name with the project's own, and fill the
**setup placeholders**:

| Placeholder | Value |
|---|---|
| `<main>` | The default branch |
| `<required-check>` | The CI check that must pass before a merge |
| `<owner>`, `<repo>` | The GitHub repository |
| `<KEY>`, `<site>`, `<TEAM>`, `<team>`, `<workspace>` | The tracker's project, site, team or workspace |
| `<A \| B>` | A choice: keep the one that fits the project |

Every other placeholder, such as `<n>`, `<sub>` or `<short-name>`, is filled by the agent each time
it runs the flow: leave it. Drop the "Template:" comments at the top of template files.

### 5. Verify

1. Run `tools/format.sh` when the formatter module was taken.
2. Run `dotnet build` and `dotnet test`. Both pass.
3. Search the changed files for leftovers: the setup placeholders, `Sample.`, `MyApp.`,
   `Template:`.

In existing code, expect a wall of build errors from the new analyzers. Fix them by rule. Turn a
rule off only with the user's agreement, with an `# Off:` line in `.editorconfig` that gives the
reason. Commit the reformat on its own, and list its commit in `.git-blame-ignore-revs`.

### 6. Report

Tell the user: the pinned commit, the modules taken and skipped, the placeholders you filled, the
conflicts you kept, and every rule you turned off with its reason. Commit or push only when the
user asks.

## Module catalog

### Build strictness (the core)

Analyzers that fail the build: StyleCop, Roslynator, Meziantou, the .NET SDK analyzers,
Nullable.Extended (every `!` needs a reason), banned APIs, TypeRules.

- **Files:** `Directory.Build.props`, `Directory.Packages.props`, `.editorconfig`,
  `tests/.editorconfig`, `BannedSymbols.txt`, `.gitattributes`, `global.json`.
- **Adapt:**
  - A project on an older .NET keeps its `TargetFramework` and its SDK in `global.json`.
  - `tests/.editorconfig` goes in the folder that holds the test projects.
  - `BannedSymbols.txt`: point the message at the project's clock abstraction. With none, offer to
    add one (`src/Sample.Core/Time`).
  - `.editorconfig`, TypeRules section: point the two `match` lines at the project's entity and id
    base types, or remove those rule sets when it has none. `tests/.editorconfig` has matching
    lines.
  - `.editorconfig`, `CA1710`: add the project's own base types and suffixes, or leave the example
    commented.

### Formatter

`tools/format.sh` runs Rider's formatter from the command line, then StyleCop's trailing-comma
fix.

- **Files:** `tools/format.sh`, `.config/dotnet-tools.json` (merge the tools),
  `Sample.slnx.DotSettings`.
- **Adapt:** rename the DotSettings file after the project's solution
  (`<Solution>.slnx.DotSettings` or `.sln.DotSettings`); Rider reads only that name.
- **Tell the user, and take the module only on their yes:** the formatter
  (`JetBrains.ReSharper.GlobalTools`) is free but proprietary, under JetBrains' "License Agreement
  for ReSharper Command Line Tools". It may be used commercially, but not redistributed or
  modified. Each upgrade binds the user to the terms of that day (section 7b), and section 12 lets
  JetBrains name the user's company as a customer in its marketing. The project's agent rules
  then carry the "Accepted exception" line from `CLAUDE.md`, "Dependencies".

### Type rules

Rule sets in `.editorconfig` that fix the shape of a type by what it inherits: handlers, requests,
endpoints, errors, DbContexts, EF configurations.

- **Files:** the commented catalog at the end of `.editorconfig`.
- **Adapt:** uncomment only the sets whose base types the project has, and point them at those
  types and namespaces. Rules for EF configurations go in a nested `.editorconfig` when shared base
  configurations must stay public. Docs:
  [Hlibz.TypeRules.Analyzers](https://github.com/hlib-zinchenko/Hlibz.TypeRules.Analyzers).

### EF Core model rules

Only for projects with EF Core: convention checks on the EF Core model, run from a test. Follow
[Hlibz.EntityFrameworkCore.ModelRules](https://github.com/hlib-zinchenko/Hlibz.EntityFrameworkCore.ModelRules).

### No third-party telemetry

- **Files:** `tests/Directory.Build.targets`, for test projects on xunit.v3. Add the two
  `PackageVersion` lines it needs from `Directory.Packages.props`.
- **Adapt:** set `DOTNET_CLI_TELEMETRY_OPTOUT=1` in the project's CI and in each Dockerfile's
  build stage.

### Agent rules

The rules above, written for the agent, plus the dependency-license rule.

- **Files:** the "Code style", "Tests" and "Dependencies" sections of `CLAUDE.md`.
- **Adapt:** merge them into the project's `CLAUDE.md` or `AGENTS.md`. Fix the names: the
  DotSettings file, the clock abstraction, the TypeRules sets the project took.

### Agent workflow

Every change in its own worktree; the single-issue flow; a table that sends bigger tasks to their
skills; merges only when the user asks.

- **Files:** `agents/workflow.md`.
- **Adapt:** merge its sections into the project's `CLAUDE.md` or `AGENTS.md`. Fill `<main>` and
  `<required-check>` (the CI check that must pass). Without CI, drop the steps that read it.
  Remove the rows of the skills table that the project doesn't take.

### Issue tracker

One file, `docs/agents/issue-tracker.md`, says where requests and issues live and how to do each
tracker operation. The skills name the operations by their headings and never name a tool, so the
same skills work with any tracker.

- **Files:** the template in `agents/trackers/` for the tool that holds the issues:
  `github.md`, `jira.md`, `shortcut.md` or `linear.md`.
- **Adapt:**
  - Start the file with a short "Where things live" paragraph: where requests come from, where
    issues live, and how the agent reaches each tool.
  - **Requests live in another tool than the issues:** add a "Requests" part from that tool's
    template, with its "Read an issue", "Find existing issues", "Comment" and "Link back to the
    request" sections.
  - **Another tool** (GitLab, Azure Boards, YouTrack, other): write a template for it with the
    same headings, from what the user told you and the tool's docs.
  - **No tracker:** skip this module, `planning-a-story` and `working-a-parent-issue`. The
    single-issue flow takes the user's message as the issue.
  - **The code host isn't GitHub:** translate the `gh` commands in the installed files to the
    host's CLI (`glab` for GitLab).
  - Ask before you create labels in the user's tracker.

### Agent skills

| Skill | What it does | Needs |
|---|---|---|
| `planning-a-story` | A story, spec or request becomes a plan; after approval, issues with order and labels | Issue tracker |
| `working-a-parent-issue` | Orchestrates a parent issue: a sub-agent per sub-issue, a fresh reviewer, two fix rounds at most, one final pull request | Issue tracker, agent workflow |
| `writing-docs` | House writing style for Markdown docs (Simplified Technical English) | nothing |
| `csharp-15` (optional) | C# 15 and .NET 11: unions, `closed`, `with(...)`, extension indexers, labeled jumps | `net11.0` |

- **Files:** `agents/skills/<name>/SKILL.md`.
- **Adapt:**
  - Claude Code: copy to `.claude/skills/<name>/SKILL.md`.
  - An agent without skills: copy to `docs/agents/<name>.md`, and make the table in "Skills for
    bigger flows" say "read `docs/agents/<name>.md` first" instead of "call the Skill tool".
  - Fill `<main>` and `<required-check>`.
  - `working-a-parent-issue`: map the model table to the user's agent.
  - `csharp-15`: rewrite its "This setup" section for the project (its `Result` type, its
    TypeRules sets).

### Patterns: a stack per worktree, testing a pull request

Descriptions, not files: `agents/patterns/worktree-stacks.md` and
`agents/patterns/testing-a-pr.md`. They fit a project that runs in Docker with a database while
several agents work at once. Mention them when the survey shows that. Build them only when the
user asks: each is a script written for that project's stack.
