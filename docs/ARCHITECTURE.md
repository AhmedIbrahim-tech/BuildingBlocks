# Architecture

## Purpose and scope

BuildingBlocks is a set of reusable .NET libraries for personal and enterprise projects. Each library:

- solves one cross-cutting concern;
- contains no project-specific business logic;
- is consumed as a NuGet package, never by project reference from outside this repository.

Out of scope: deployable services, shared databases, inter-module network calls, and any code copied from proprietary repositories. All implementations are independently written or explicitly authorized by the owner.

## Repository structure

| Path | Purpose |
|---|---|
| `src/<Module>/<PackageId>/` | One folder per package. A module folder may later hold several packages (for example a core package and provider packages); each package has its own subfolder so project globbing never overlaps. |
| `tests/BuildingBlocks.<Module>.Tests/` | Test project per package or module. |
| `samples/` | Optional runnable usage samples, never packed. |
| `docs/` | Documentation. |

Module folders under `src/` are the planned architecture: `Identity`, `Notifications`, `Files`, `Caching`, `Auditing`, `Permissions`, `ExceptionHandling`, `BackgroundJobs`. A folder is created in git when its first real project is added. No placeholder projects exist.

Naming: package ID = assembly name = root namespace = `BuildingBlocks.<Module>`; tests = `BuildingBlocks.<Module>.Tests`. No personal names or branding prefixes.

## Principles

- Clean Code, SOLID, Separation of Concerns, Dependency Injection, explicit dependency boundaries.
- Minimal public API: everything is `internal` unless a consumer needs it.
- Choose the simplest architecture each module needs. Clean Architecture layering is not imposed; a module with one responsibility may be a single project with a few folders.
- No abstraction without a second implementation or a testing need that justifies it.
- Secure by default; configuration through the Options pattern.
- Backward compatibility and Semantic Versioning (see [PACKAGING.md](PACKAGING.md)).

## Module independence

- Every module is independently installable and versioned.
- A module must not reference another module unless its architecture review approved the dependency and documented why it cannot be avoided. The dependency graph must stay acyclic.
- Prefer abstractions that consumers implement over a dependency between modules. Shared concepts that several modules need are decided per case during the architecture review, not pre-built.
- No `BuildingBlocks.Common` or `Core` package is created speculatively.
- Integration with a framework (ASP.NET Core, EF Core, a cloud SDK) lives in a separate package when it would force that dependency on consumers who do not need it.

## Dependency management

- Third-party dependencies need a written justification in the module's architecture review. Prefer the BCL and `Microsoft.Extensions.*` abstractions (Options, DependencyInjection.Abstractions, Logging.Abstractions).
- All versions are centrally managed in `Directory.Packages.props`; project files carry no `Version` on `PackageReference`.
- Packages are restored only from sources declared in `NuGet.Config` with package source mapping. See [PACKAGING.md](PACKAGING.md).
- Vulnerability scanning runs in CI on every change.

## Build configuration

| Concern | Where |
|---|---|
| Target frameworks `net8.0;net10.0`, C# 12 baseline, nullable, analyzers, XML docs file, determinism, audit, not packable by default | `Directory.Build.props` |
| Packaging defaults (embedded symbols, SourceLink, package validation) | `src/Directory.Build.props` |
| Test defaults (xUnit v3, not packable) | `tests/Directory.Build.props` |
| Package versions | `Directory.Packages.props` |
| SDK pin and test runner | `global.json` |

Implicit usings are not enabled globally. A module that overrides targets uses `TargetFrameworks` (plural) and needs owner approval, as does any `LangVersion` change.
