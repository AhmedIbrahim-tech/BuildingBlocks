# BuildingBlocks

A collection of independent, reusable .NET libraries distributed as NuGet packages through a private GitHub Packages feed. Each module solves one cross-cutting concern (files, notifications, caching, ...) and contains no project-specific business logic.

This is a library ecosystem, not a microservices system: nothing here is deployed, and modules do not call each other over the network.

## Status

Foundation only (task T-001). No module is implemented yet. See [docs/TASKS.md](docs/TASKS.md) and [docs/ROADMAP.md](docs/ROADMAP.md).

## Planned modules

| Folder | Package ID |
|---|---|
| `src/Files` | `BuildingBlocks.Files` |
| `src/Notifications` | `BuildingBlocks.Notifications` |
| `src/ExceptionHandling` | `BuildingBlocks.ExceptionHandling` |
| `src/Auditing` | `BuildingBlocks.Auditing` |
| `src/Caching` | `BuildingBlocks.Caching` |
| `src/BackgroundJobs` | `BuildingBlocks.BackgroundJobs` |
| `src/Identity` | `BuildingBlocks.Identity` |
| `src/Permissions` | `BuildingBlocks.Permissions` |

Package IDs are the target names. A package exists only after its task has been implemented and verified.

## Repository layout

```text
src/<Module>/<PackageId>/<PackageId>.csproj   library projects
tests/BuildingBlocks.<Module>.Tests/          xUnit test projects
samples/                                      optional usage samples
docs/                                         architecture, standards, roadmap, tasks, packaging, workflow
.github/workflows/                            ci.yml, publish.yml
```

Git does not track empty directories, and this repository deliberately contains no placeholder files. Until modules exist, a fresh clone contains `src/` and `tests/` with only their `Directory.Build.props`; the module folders under `src/` and `samples/` appear in git when their first real file is added. The planned module folders exist on the original working copy only as empty directories.

## Prerequisites

- .NET SDK 10.0.401 or a later 10.0.x feature band (pinned in `global.json`).
- The .NET 8 runtime, to run the `net8.0` test assemblies.

## Common commands

```bash
dotnet restore
dotnet build --configuration Release
dotnet test --solution BuildingBlocks.sln --configuration Release --framework net8.0
dotnet test --solution BuildingBlocks.sln --configuration Release --framework net10.0
dotnet pack --configuration Release --output artifacts
```

`dotnet test` runs on Microsoft.Testing.Platform (configured in `global.json`), which xUnit v3 requires on the .NET 10 SDK.

## Documentation

| Document | Content |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Purpose, scope, principles, module independence, dependency rules |
| [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md) | Language, API design, async, validation, errors, security |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Delivery workflow, adding a module, testing strategy |
| [docs/PACKAGING.md](docs/PACKAGING.md) | Versioning, GitHub Packages authentication, publishing, installing |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Ordered module plan |
| [docs/TASKS.md](docs/TASKS.md) | Task register and statuses |
| [CLAUDE.md](CLAUDE.md) | Instructions for Claude Code |

## Pending owner decisions

Repository owner/URL, package authors and copyright, and license are intentionally not set. Nothing in the repository invents them. See [docs/PACKAGING.md](docs/PACKAGING.md#pending-owner-decisions).
