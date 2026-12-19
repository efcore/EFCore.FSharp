# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- CONTRIBUTING.md describing how to build and test, how to prepare a change, and how to get involved in maintaining the project
- Dependabot configuration for weekly grouped GitHub Actions and NuGet updates

### Fixed
- Replaced incorrect third-party build badge in README.md with the GitHub Actions badge

## [10.0.0] - 2026-10-27

### Changed
- Migrated to .NET 10 / EF Core 10
- Updated all dependencies: FSharp.Core 6→9, FSharp.Compiler.Service 41→43, paket 6→10, fantomas 4→6, FAKE 5→6
- Adapted to EF Core 10 breaking changes (removed/renamed APIs, new interface members, constructor changes)
- Updated CI workflow to .NET 10 with latest GitHub Actions
- Added C# interop project for TestRelationalTypeMappingSource (F# cannot handle covariant return types)
- Updated devcontainer to Debian bookworm and .NET 10
- Relaxed FSharp.Core dependency constraint (>= 9.0.100 instead of exact)
- Replaced deprecated PackageLicenseUrl with PackageLicenseExpression (MIT)
- Updated documentation (README, Getting Started, docsSrc) for .NET 10

## [6.0.7] - 2022-06-26

### Fixed
- Change return type of helper methods in `DbContextHelpers` from `obj` to `'a`

## [6.0.6] - 2022-01-16

### Fixed
- Prevent ManyServiceProvidersCreatedWarning exception - https://github.com/efcore/EFCore.FSharp/pull/130
- Helper methods should allow composite keys - https://github.com/efcore/EFCore.FSharp/pull/131
- AlterColumn operations no longer create unnecessary migrations - https://github.com/efcore/EFCore.FSharp/pull/133

## [6.0.5] - 2021-11-30

### Fixed
- AlterColumn operations no longer emit compiler warnings - https://github.com/efcore/EFCore.FSharp/pull/125

### Known Issues
- AlterColumn operations are being created in what should be empty migrations. No effect on functionality but shouldn't be happening - associated issue - https://github.com/efcore/EFCore.FSharp/issues/126

## [6.0.4] - 2021-11-29

### Fixed
- Fix compilation error in generated migrations - https://github.com/efcore/EFCore.FSharp/pull/123

### Added
- Support for Check Constraints in Migrations - https://github.com/efcore/EFCore.FSharp/pull/123

## [6.0.3] - 2021-11-21

### Fixed
- Fix compilation error in generated migrations - https://github.com/efcore/EFCore.FSharp/pull/122

## [6.0.2] - 2021-11-13

### Fixed
- Fix compilation errors in scaffolded Many-to-Many joins - https://github.com/efcore/EFCore.FSharp/pull/119

## [6.0.1] - 2021-11-10

### Fixed
- Issue with generated records using Many-to-Many joins

## [6.0.0] - 2021-11-09

### Added
- Support EF Core 6.0
- Many-to-Many relationships now scaffolded without joining table
- Temporal tables in SQL Server supported

## [5.0.3] - 2021-10-16

### Fixed
- Fix formatting of Nullable parameters - [@LiteracyFanatic](https://github.com/LiteracyFanatic) - https://github.com/efcore/EFCore.FSharp/pull/106

### Added
- Translations for `isNull` to be evaluated in-database - https://github.com/efcore/EFCore.FSharp/pull/114
- Single case union support - [@lucasteles](https://github.com/lucasteles) - https://github.com/efcore/EFCore.FSharp/pull/98
- Query translation for Option types - [@lucasteles](https://github.com/lucasteles) - https://github.com/efcore/EFCore.FSharp/pull/93
- DbSet/IQueryable helpers to deal with EF Core async and nullable methods - [@lucasteles](https://github.com/lucasteles) - https://github.com/efcore/EFCore.FSharp/pull/94
- Automatic registration of DesignTimeServices - https://github.com/efcore/EFCore.FSharp/pull/86
- DbContextHelpers - curried functions for interacting with DbContext to allow for a more 'native' F# experience

[Unreleased]: https://github.com/efcore/EFCore.FSharp//compare/v10.0.0...HEAD
[10.0.0]: https://github.com/efcore/EFCore.FSharp//compare/v6.0.7...v10.0.0
[10.0.0]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.7...v10.0.0
[6.0.7]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.6...v6.0.7
[6.0.6]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.5...v6.0.6
[6.0.5]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.4...v6.0.5
[6.0.4]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.3...v6.0.4
[6.0.3]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/efcore/EFCore.FSharp/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/efcore/EFCore.FSharp/compare/v5.0.3...v6.0.0
