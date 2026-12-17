# CLAUDE.md

`ADOPT.md` is for agents that bring this setup into other projects, and `agents/` holds the
templates they copy. Neither is an instruction for working in this repo. When you change a file
`ADOPT.md` names, check that `ADOPT.md` still matches it.

## Commands

```bash
tools/format.sh --changed   # format the .cs files changed against main
dotnet build                # analyzers run here; warnings are errors
dotnet test                 # xUnit v3 on Microsoft Testing Platform
```

## Code style (enforced by the build, not by review)

Enforced via `.editorconfig` + StyleCop + Roslynator + Meziantou + the .NET SDK analyzers +
`Hlibz.TypeRules.Analyzers`, with `TreatWarningsAsErrors` in `Directory.Build.props`. Do not
silence a rule to get green: fix the code, or change the rule in `.editorconfig` with an `# Off:`
line that gives the reason. Where two analyzers report the same thing, one of them is off.

- File-scoped namespaces, `using` directives outside the namespace.
- `var` is disallowed, always write the explicit type.
- 4-space indent, LF, UTF-8 without BOM, 100-char lines.
- **Don't format by hand** (no rewrapping lines to 100 chars, no re-chopping arguments): write the
  code, run `tools/format.sh --changed` (or `tools/format.sh <files>`; no argument = the whole
  solution), then `dotnet build`. The script runs Rider's formatter (`dotnet jb cleanupcode`, a
  local tool) with the wrap rules in `.editorconfig` + `Sample.slnx.DotSettings`, then
  `dotnet format analyzers --diagnostics SA1413` for the trailing commas it doesn't add.
  If the build still fails on layout, restructure instead of rewrapping: an argument too long
  for one line (SA1118) moves into a local; a ternary whose branch is a multi-line collection
  expression (SA1143) becomes `if`/`else`.
- Private fields `_camelCase`, async methods end in `Async`, interfaces start with `I`.
- A null-forgiving `!` needs a one-line comment above it starting `// !` that gives the reason.
- Comments on members are XML docs (`/// <summary>`), not `//`.
- Time comes from `IClock`; `DateTime.Now`/`UtcNow` are banned (`BannedSymbols.txt`).
- Entities have private setters, read-only collections and identity equality; strongly-typed
  ids are immutable with value equality (`typerules.*` in `.editorconfig`).
- Package versions live only in `Directory.Packages.props`.

## Tests

One test project per source project under `tests/`, named `Subject_WithCondition_ExpectedOutcome`.

## Dependencies

- Check a NuGet package's license, and the licenses of the new packages it brings in, before
  adding or upgrading it; major bumps too, because projects do relicense. The license is the
  `<license>` element in `~/.nuget/packages/<id>/<version>/<id>.nuspec` (if it points to a file,
  read that file).
  - **Allowed:** MIT, MIT-0, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, 0BSD, Unlicense, Zlib,
    PostgreSQL, MS-PL, CC0-1.0, BlueOak-1.0.0, Python-2.0.
  - **Stop and ask first:** anything else, including LGPL, MPL, GPL, AGPL, EPL, SSPL, BUSL,
    source-available licenses, proprietary or unknown. This holds for build-only and dev
    dependencies too.
  - **Accepted exception:** `JetBrains.ReSharper.GlobalTools` (the formatter in `tools/format.sh`)
    is free but proprietary, under JetBrains' "License Agreement for ReSharper Command Line
    Tools". It runs only on developer machines and in CI, and is never shipped or redistributed.
    An upgrade binds you to the terms JetBrains publishes on that day (section 7b), so read them
    again before you bump its version in `.config/dotnet-tools.json`.
- No third-party telemetry in the tooling: a tool or package must not send data out without
  consent. Switch it off for any that has it (`tests/Directory.Build.targets` does this for
  xunit.v3; set `DOTNET_CLI_TELEMETRY_OPTOUT=1` in CI and Dockerfiles).
