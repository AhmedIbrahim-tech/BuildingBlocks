# CLAUDE.md

Authoritative instructions for Claude Code in this repository. If a request conflicts with this file, stop and ask the owner.

## Project

BuildingBlocks: independent reusable .NET libraries (`net8.0;net10.0`, C# 12 baseline) published as NuGet packages to a private GitHub Packages feed. Not a microservices system. See [README.md](README.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Before you work

1. Read the documents relevant to the task: [docs/TASKS.md](docs/TASKS.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/CODING_STANDARDS.md](docs/CODING_STANDARDS.md), [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md), and [docs/PACKAGING.md](docs/PACKAGING.md) for packaging or CI work.
2. Inspect the existing code and configuration before modifying anything. Do not rely on memory of the repository.
3. Confirm the task is approved and in scope. A module task needs an approved architecture and requirements review before any implementation.

## Rules

- **No assumptions.** Do not invent repository URLs, owners, licenses, authors, credentials, versions or requirements. Ask the owner.
- **No unauthorized architectural decisions.** New dependencies, new shared packages, cross-module references, target-framework or `LangVersion` overrides, and layout changes require owner approval.
- **Stay in scope.** Do exactly the approved task. No unrelated refactoring, formatting sweeps, or cleanup. Preserve existing owner changes.
- **Stop at task boundaries.** After finishing a task, report and wait for approval before starting the next.
- **Report blockers and unresolved decisions** immediately, with the exact reason.
- **Evidence over claims.** Run the verification commands and report actual results. Never mark work verified that was not executed; state clearly what is verified, untested, or deferred. Never weaken or delete a test to make it pass.
- **Cleanup last.** Repository cleanup and delivery readiness is the last project task (T-010) and is never done earlier.
- **Git.** Do not commit, push, create tags, or touch remote repositories without explicit owner approval. Never publish packages.
- **Secrets.** Never write credentials, tokens or keys to any file, log or output. Do not copy proprietary code from other repositories.

## Engineering constraints

- Keep public APIs minimal; avoid unnecessary abstractions, dependencies and comments (no redundant or AI-style commentary).
- Every dependency version lives in `Directory.Packages.props`; no `Version` on `PackageReference`.
- Do not add placeholder projects, classes, interfaces or `.gitkeep` files.
- Do not weaken shared build settings to make a module compile; fix the module or ask.

## Commands

```bash
dotnet restore
dotnet build --configuration Release
dotnet test --solution BuildingBlocks.sln --configuration Release --framework net8.0
dotnet test --solution BuildingBlocks.sln --configuration Release --framework net10.0
dotnet pack --configuration Release --output artifacts
```

Reproduce CI strictness with `-p:ContinuousIntegrationBuild=true`.

## Reporting

Finish each task with: summary; files created/modified; verification commands and actual results; blockers and decisions needing the owner; task status per [docs/TASKS.md](docs/TASKS.md); recommended next step.
