# Contributing to the RigPolice Latency Toolbox

This guide covers the six Latency Toolbox scripts -
[cpu-parking-disabler](https://github.com/vadyaravadim/cpu-parking-disabler),
[msi-mode-utility](https://github.com/vadyaravadim/msi-mode-utility),
[remove-hidden-devices](https://github.com/vadyaravadim/remove-hidden-devices),
[gamedvr-fso-disabler](https://github.com/vadyaravadim/gamedvr-fso-disabler),
[timer-resolution-utility](https://github.com/vadyaravadim/timer-resolution-utility) and
[interrupt-affinity-utility](https://github.com/vadyaravadim/interrupt-affinity-utility) - and their shared
pipeline, [latency-toolbox-ci](https://github.com/vadyaravadim/latency-toolbox-ci). In any other repository
of this account, open an issue before a pull request.

Each tool is one self-contained PowerShell script that changes Windows settings with administrator rights, and
every change is reviewed with that in mind.

## Before you start

- For anything beyond a small fix, open an issue first: what you see on your machine and what you expected.
- Report a security issue privately through the repository's security advisory form (see its `SECURITY.md`),
  never in a public issue.
- Contributions are accepted under the license of the repository. Everyone follows the
  [Code of Conduct](https://github.com/vadyaravadim/.github/blob/main/CODE_OF_CONDUCT.md).

## The checks

Every push and pull request runs `ci`, the shared
[pipeline](https://github.com/vadyaravadim/latency-toolbox-ci/blob/main/.github/workflows/pipeline.yml).
`main` takes a change only when the four checks below pass and the branch is up to date with `main`. The
workflows of a pull request from a fork run only after the maintainer approves them.

- **ci / ascii**: every tracked `.ps1` is pure ASCII without a BOM. A BOM breaks `irm | iex`, and any other
  non-ASCII byte turns into mojibake when Windows PowerShell 5.1 runs the file. Write `\uXXXX` escapes in
  regexes; em-dashes and typographic quotes are the usual culprits. Markdown is not checked.
- **ci / psanalyzer**: PSScriptAnalyzer over the whole repository; any Error or Warning fails. Exclusions live
  only in `PSScriptAnalyzerSettings.psd1`, each with its reason, never as inline suppression attributes. The
  file is shared: every repository keeps a copy identical to the one in latency-toolbox-ci, so a change to it
  starts there.
- **ci / pester (5.1)** and **ci / pester (runner)**: every `*.Tests.ps1` under Windows PowerShell 5.1 and
  under the runner's PowerShell 7. `Run.bat` starts the script in Windows PowerShell 5.1, so the script and
  its tests stay 5.1-safe: no .NET Core-only APIs. A third run on a PowerShell preview only warns.

## Run them locally

On Windows, from the repository root, with the versions the pipeline pins: `MODULE_VERSION` of its
"Get PSScriptAnalyzer" and "Get Pester" steps.

```powershell
# ASCII: lists every tracked .ps1 that holds a byte above 0x7F (a BOM included); no output is a pass
git ls-files '*.ps1' | Where-Object { [IO.File]::ReadAllBytes((Resolve-Path $_)) -gt 127 }

# Lint, in either PowerShell
Install-Module PSScriptAnalyzer -RequiredVersion <version> -Scope CurrentUser -Force
Import-Module PSScriptAnalyzer -RequiredVersion <version>
Invoke-ScriptAnalyzer -Path . -Recurse -Settings ./PSScriptAnalyzerSettings.psd1

# Tests: once in Windows PowerShell 5.1 (powershell.exe), once in PowerShell 7 (pwsh)
Install-Module Pester -RequiredVersion <version> -Scope CurrentUser -Force -SkipPublisherCheck
Import-Module Pester -RequiredVersion <version>
Invoke-Pester -Path . -CI
```

## What review looks for

- The script stays one self-contained `.ps1` that runs from `irm | iex`.
- `.VERSION` in the script stays `0.0.0`: the release stamps the real version.
- A change a user would notice gets a bullet under `## [Unreleased]` in `CHANGELOG.md`, written for the person
  who runs the tool: what changed on their machine and why it matters.
- The README claims only what a published measurement shows. An effect nobody measured is attributed to the
  guides that recommend the tweak or marked as not measured.
- cpu-parking-disabler and msi-mode-utility share the bench files listed in
  `.github/workflows/bench-env-sync.yml`, which must stay byte-identical: change both repositories.
  `bench-env-sync` stays red until the second change lands.
- Changes under `.github/` are read line by line. A pull request runs its own copy of the workflows, so its
  green checks prove nothing about a workflow it changes. `ci.yml` and `release.yml` pin the same
  latency-toolbox-ci commit; a check itself changes in latency-toolbox-ci and reaches a script when the
  maintainer releases it and moves that pin.
- Releases and tags are made by the maintainer.

## Pull request checklist

- [ ] `ci` is green and the branch is up to date with `main`
- [ ] Tests cover the change and pass under Windows PowerShell 5.1
- [ ] `CHANGELOG.md` has an `[Unreleased]` entry, or nothing changes for the user
- [ ] Every README claim you added is backed by a published measurement
- [ ] A shared bench file changed: the same change is in the sibling repository
- [ ] `.github/` changed: the description says so
