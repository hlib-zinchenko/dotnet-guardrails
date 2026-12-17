# dotnet-guardrails

A strict, copy-able .NET setup: analyzers, style rules, type-shape rules and banned APIs that
fail the build instead of waiting for code review. Built for humans and AI agents alike - an
agent that edits code here gets a compiler error, not a lecture, when it drifts.

## Where it comes from

This isn't a one-off config. It's the setup I've carried from project to project and tightened each time:

- **2018-2023.** Started with StyleCop, so style stopped being a review topic.
- **2024.** Added nullable reference types and treated warnings as errors, so the compiler said no instead of a reviewer.
- **2024-2025.** Reworked the setup together with another developer, on a larger codebase.
- **2026, my startup.** Shaping it now for a codebase where AI agents write most of the code: banned APIs, my own [TypeRules](https://github.com/hlib-zinchenko/Hlibz.TypeRules.Analyzers) and [ModelRules](https://github.com/hlib-zinchenko/Hlibz.EntityFrameworkCore.ModelRules), and a `CLAUDE.md` with the same rules for the agent.
- **Late 2026.** Dropped SonarAnalyzer: its source-available license doesn't fit a permissive-only dependency policy. Roslynator and Meziantou took over its ground, with every rule they share with another analyzer turned off and the reason written next to it. Rules that cost build time and caught nothing went too.

It will keep changing. When a rule stops earning its place or a new one starts to, this repo changes first.

## What it's for

Code review is for architecture, logic and organization: does this belong here, does it do the right thing, is it shaped well. It was never meant for catching a missing `sealed`, a stray `var` or a `DateTime.Now`. With rules this strict the build catches those first, so the reviewer only sees code that already follows the house style and can spend the review on what a tool can't judge.

## What's in the box

| File | What it enforces |
|---|---|
| `Directory.Build.props` | .NET 11, nullable, `AnalysisMode=All`, `TreatWarningsAsErrors`, analyzer packages for every project |
| `Directory.Packages.props` | Central package versions (analyzers + xUnit v3) |
| `.editorconfig` | Formatting, naming, explicit types (no `var`), StyleCop + Roslynator + Meziantou + CA tuning (every rule that's off says why), xUnit rules, and the `typerules.*` rule sets |
| `tests/.editorconfig` | Relaxations for test code (underscored names, helper entities) |
| `tests/Directory.Build.targets` | Keeps the telemetry that xunit.v3 pulls in (Application Insights) out of the build |
| `BannedSymbols.txt` | `DateTime.Now`/`UtcNow` etc. banned in favour of an injected clock |
| `.gitattributes`, `global.json` | LF everywhere; the .NET 11 SDK; xUnit v3 on Microsoft Testing Platform |
| `Sample.slnx.DotSettings` | Rider's wrap rules (team-shared layer), so the IDE and the command line wrap the same way |
| `tools/format.sh`, `.config/dotnet-tools.json` | Formatting as a command: Rider's formatter (`jb cleanupcode`, a local tool) plus StyleCop's trailing-comma fix |
| `CLAUDE.md` | The rules above, written for an AI agent |
| `ADOPT.md` | Instructions for an AI agent that brings the parts a project needs into it |
| `agents/` | Templates for agent workflows: `CLAUDE.md` sections, skills, issue-tracker mappings, patterns |
| `src/Sample.Core`, `tests/Sample.Core.Tests` | A tiny kernel (`Entity<TId>`, `IEntityId`, `IClock`) so every rule has something to bite on |

Analyzers: [StyleCop](https://github.com/DotNetAnalyzers/StyleCopAnalyzers),
[Roslynator](https://github.com/dotnet/roslynator),
[Meziantou.Analyzer](https://github.com/meziantou/Meziantou.Analyzer),
[Nullable.Extended.Analyzer](https://github.com/Kampfkarren/Nullable.Extended.Analyzer) (every `!` needs a `// !` reason),
[BannedApiAnalyzers](https://github.com/dotnet/roslyn-analyzers),
[Hlibz.TypeRules.Analyzers](https://github.com/hlib-zinchenko/Hlibz.TypeRules.Analyzers).
For EF Core, add [Hlibz.EntityFrameworkCore.ModelRules](https://github.com/hlib-zinchenko/Hlibz.EntityFrameworkCore.ModelRules).

## Formatting is a command, not a chore

Analyzers say *that* a line is wrong; they don't lay code out. Rewrapping lines to 100 characters
by hand is wasted effort for a person and wasted tokens for an agent, so layout belongs to a
formatter:

```bash
tools/format.sh --changed   # the .cs files changed against main
tools/format.sh             # the whole solution
dotnet build
```

The script runs Rider's own formatter from the command line (`dotnet jb cleanupcode`, the free
JetBrains.ReSharper.GlobalTools, pinned as a local tool) with the rules in `.editorconfig` and
`Sample.slnx.DotSettings`, then `dotnet format analyzers --diagnostics SA1413`, because Rider's
"Reformat Code" splits lists over several lines without adding the trailing comma StyleCop wants.
`dotnet format` alone isn't enough: Roslyn's formatter never wraps long lines.

The wrap rules are chosen to agree with StyleCop: ternaries and chained calls are chopped only
when too long (chopping them always trips SA1118/SA1143), and braces stay on their own line
(SA1500). A few lines no setting can save, such as one argument longer than a line; restructure
those (a local variable, an `if`/`else`) rather than wrapping by hand.

## Agent workflows

The build keeps the code in shape; these keep the work in shape. They come from a product where
agents write most of the code, and live in `agents/` as templates:

- **Every change in its own worktree**, so several agents work at once without stepping on each
  other or on the main checkout.
- **Planning a story:** a story or spec becomes a plan, the user approves it, and only then does it
  become issues, ordered by "blocked by" relations and labelled `ready-for-agent` or `needs-info`.
- **Working a parent issue:** one orchestrating agent, one sub-agent per sub-issue, a model picked
  by the kind of work, a fresh agent for every review, at most two fix rounds before a person
  looks, and one final pull request that a person merges.
- **Any issue tracker:** the skills name tracker operations ("Read an issue", "Add a blocker"), and
  one file per project maps them to GitHub Issues, Jira, Shortcut or Linear.

## Adopting it

Point your agent at [`ADOPT.md`](ADOPT.md) and tell it to adopt dotnet-guardrails into your
project. It surveys the project, asks which modules to take and which issue tracker you use, then
copies and adapts only those parts, and finishes with a green build. People can follow the same
file by hand.

## Try it

```bash
tools/format.sh   # no changes
dotnet build      # clean
dotnet test
```

Break something on purpose (a `var`, a public setter on an entity, `DateTime.UtcNow`) and watch
the build fail.

## License

MIT
