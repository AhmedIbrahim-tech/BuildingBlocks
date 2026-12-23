# Development and Delivery Workflow

## Local setup

1. Install the .NET SDK pinned in `global.json` and the .NET 8 runtime.
2. `dotnet restore` and `dotnet build --configuration Release`.
3. Run tests for both frameworks (commands in the [README](../README.md)).

CI builds with `ContinuousIntegrationBuild=true` automatically (when `GITHUB_ACTIONS=true`), which turns warnings into errors and enables deterministic paths. To reproduce CI locally: `dotnet build -p:ContinuousIntegrationBuild=true`.

## Task lifecycle

Work is tracked in [TASKS.md](TASKS.md). Statuses: `Pending`, `In Progress`, `Development Completed`, `Verified`, `Blocked`.

1. Every module task starts with an **architecture and requirements review** written down and approved by the owner before implementation. It must cover: responsibilities, public API sketch, dependencies and justification, configuration, security considerations, test strategy, target frameworks, and package layout.
2. Implementation stays within the approved scope.
3. Verification evidence (commands and actual results) is recorded before a task becomes `Development Completed`; the owner moves it to `Verified`.
4. The final task, T-010, performs repository cleanup and delivery readiness. Cleanup is never done earlier or opportunistically.

Nothing is committed, pushed or published without explicit owner approval.

## Adding a new module

1. Complete and get approval for the module's architecture and requirements review.
2. Create `src/<Module>/BuildingBlocks.<Module>/BuildingBlocks.<Module>.csproj` with only module-specific properties:

   ```xml
   <Project Sdk="Microsoft.NET.Sdk">
     <PropertyGroup>
       <Version>0.1.0</Version>
       <Description>One-sentence description.</Description>
     </PropertyGroup>
   </Project>
   ```

   Target frameworks, nullable, analyzers, packaging and symbols come from the shared props. Add a package `README.md` and `PackageReadmeFile` when the package is first prepared for release.
3. Create `tests/BuildingBlocks.<Module>.Tests/BuildingBlocks.<Module>.Tests.csproj` referencing the library. xUnit references come from `tests/Directory.Build.props`.
4. Add both projects to `BuildingBlocks.sln` (`dotnet sln add`). CI fails if a project exists on disk but is missing from the solution.
5. Add any third-party package to `Directory.Packages.props` (version) and the project (`PackageReference` without version), after the dependency was approved.
6. Update [ARCHITECTURE.md](ARCHITECTURE.md) only if the module changes a documented rule, and update [TASKS.md](TASKS.md).

## Testing strategy

- **Unit tests** (xUnit v3) for all logic, run against both `net8.0` and `net10.0` in CI.
- **Integration tests** only where a module talks to a real dependency (file system, database); they must be hermetic (temp directories, containers started by the test) and never use shared or production resources.
- **Public API compatibility** is checked by `EnablePackageValidation` at pack time. After the first release, set `PackageValidationBaselineVersion` in the project so breaking changes fail the build.
- Tests never contain real secrets, and never call external paid services.
- A package is not published without its test project (enforced by `publish.yml`).

## Continuous integration

`ci.yml` runs on pull requests and on pushes to `main`: restore, Release build, tests on both frameworks, pack, package validation, and a vulnerability scan. Each stage reports explicitly when it was skipped because no project exists; a green run with no projects means "nothing was validated", and the job summary says so.

## Dependency vulnerability scanning

- NuGet Audit runs during restore (`NuGetAuditMode=all`, level `low`). Vulnerability warnings (NU1901-NU1904) are reported but do not break unrelated builds.
- The `vulnerabilities` CI job fails the run when `dotnet list package --vulnerable --include-transitive` reports any finding.
- Findings are fixed by upgrading the package in `Directory.Packages.props`.
