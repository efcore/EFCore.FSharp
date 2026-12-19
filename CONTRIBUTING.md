# Contributing to EFCore.FSharp

Thank you for considering a contribution. This document covers how to build
and test the project, how to prepare a change, and how maintenance of the
project itself works.

## Prerequisites

- .NET SDK 10.0.100 or later. The exact version and roll-forward policy are
  pinned in [global.json](global.json), so a standard SDK install is enough.
- On Windows, `build.cmd` is used. On Linux and macOS, `build.sh` is used.
  Both run the same FAKE build script in `build/build.fs`.

See the [getting started guide](GETTING_STARTED.md) for using the package in
your own applications.

## Build and test

```sh
# Full build and test run
./build.sh

# Build only
./build.sh DotnetBuild

# Tests only
./build.sh DotnetTest

# Format and check formatting (Fantomas)
./build.sh FormatCode
./build.sh CheckFormatCode
```

The `CONFIGURATION` environment variable selects Debug or Release (Release
is the default) and `ENABLE_COVERAGE=1` turns on coverage collection during
tests. See the Build Targets section in [README.md](README.md) for the full
list of targets.

Package versions are managed centrally in `Directory.Packages.props` and
restores run in locked mode, so when you change a package version, run
`dotnet restore` on the solution and commit the updated `packages.lock.json`
files along with `Directory.Packages.props`.

## Preparing a change

- Open an issue first for anything larger than a small fix, so the approach
  can be agreed before code is written.
- Keep the change focused. One fix or feature per pull request.
- Add tests that cover a bug fix or a new feature, following the existing
  Expecto tests under `tests/EFCore.FSharp.Tests`.
- Add an entry to the Unreleased section of [CHANGELOG.md](CHANGELOG.md).
- Make sure `./build.sh` passes, including the formatting check, before
  opening the pull request. If the build cannot be run, say so in the pull
  request description.

## Reporting issues

Use the bug report or feature request templates in `.github/ISSUE_TEMPLATE`.
For bugs, include the EF Core and EFCore.FSharp versions, the F# and .NET
versions, and a minimal reproduction if possible.

## Maintenance and becoming a maintainer

EFCore.FSharp is hosted under the efcore organisation on GitHub and is
maintained by volunteers alongside other EF Core work. The package tracks
the current EF Core release: each major version of this package targets the
matching EF Core major version (for example, 10.0.0 targets .NET 10 and
EF Core 10, as described in [CHANGELOG.md](CHANGELOG.md)).

Help with maintenance is welcome. Sustained contributions are the usual
path to becoming a co-maintainer: fixing bugs, reviewing pull requests,
triaging issues, keeping dependencies and GitHub Actions up to date (see
`.github/dependabot.yml`), and helping with releases.

If you are interested in helping maintain the project, or you want to
discuss the future home of the project (for example, moving it to another
organisation such as fsprojects), please comment on
[issue 166](https://github.com/efcore/EFCore.FSharp/issues/166) so the
discussion is in one place. Decisions about adding maintainers or
transferring the repository sit with the current maintainers and the
organisation owners and cannot be made by pull request.
