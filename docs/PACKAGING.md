# Packaging, Versioning and GitHub Packages

## Pending owner decisions

Not set anywhere in the repository and must not be invented:

- GitHub owner (user or organization) and repository URL.
- Package `Authors`, `Company`, `Copyright`.
- License (`PackageLicenseExpression` or file).

Until decided, `<OWNER>` below is a placeholder. The publish workflow derives the owner from `github.repository_owner`, so no owner is hardcoded in the repository.

## Versioning

Semantic Versioning 2.0, independently per package.

| Change | Bump |
|---|---|
| Breaking public API or behavior change | major |
| Backward-compatible feature | minor |
| Backward-compatible fix | patch |
| Not yet stable | `-preview.N` suffix, or `0.x` |

The version lives in each library project as `<Version>`. There is no shared repository-wide version. A version, once pushed to the feed, is never reused.

## Release procedure

1. Open a pull request that changes `<Version>` in the package's `.csproj` (and updates changelog notes in the PR description).
2. Merge to `main`; CI must be green.
3. Create the tag `<PackageId>/<version>` on the merge commit, for example `BuildingBlocks.Files/1.2.0`. **Creating a tag never publishes anything.**
4. In GitHub, run the **Publish** workflow manually from `main` with `package_id`, `version` and `publish` left **unchecked** (dry run). It checks out the tag, validates, tests on both frameworks, packs, and verifies the package without pushing.
5. If the dry run is green, run the workflow again with `publish` checked. A second job, which holds the only `packages: write` permission, pushes the exact package validated in the first job (SHA-256 compared).

The workflow refuses to run unless: it is dispatched from `main`; the inputs are well-formed; the tag exists and is reachable from `main`; exactly one `src/**/<PackageId>.csproj` exists; the project `<Version>` equals the requested version; the matching `tests/<PackageId>.Tests` project exists and passes on `net8.0` and `net10.0`; and the package contains both target frameworks and repository metadata. Duplicate versions are rejected by the feed and never skipped silently.

This design uses only features available on GitHub Free for private repositories: no environment protection rules or required reviewers. The gate is the manual dispatch and the default-off `publish` input; the `main`-only rule in the workflow is an accident guard, not a security boundary (anyone who can push a branch can dispatch an edited copy of the workflow from it). Limit who has write access to the repository, since write access allows running workflows. Branch protection and rulesets for private repositories may require a paid plan; without them, rely on pull-request discipline.

## Authentication

GitHub Packages NuGet registry authenticates with a **personal access token (classic)**; fine-grained tokens are not supported for this registry.

### CI (this repository)

Publishing uses the built-in `GITHUB_TOKEN` with `packages: write` granted to the push job only. No secret is stored. Workflow-level permissions are empty by default.

### CI (a consuming repository)

Use `GITHUB_TOKEN` if the consuming repository was granted read access in the package's settings (Package settings > Manage Actions access); otherwise store a classic PAT with `read:packages` as an Actions secret. Never echo it.

### Local development (consuming projects)

1. Create a classic PAT with the `read:packages` scope only (add `write:packages` only if you must push manually, which is not the supported path). Set an expiration.
2. Keep the token out of the repository. Store it in an environment variable such as `BB_PACKAGES_TOKEN`, or let `dotnet nuget` store it in your user-level NuGet config:

   ```bash
   dotnet nuget add source "https://nuget.pkg.github.com/<OWNER>/index.json" \
     --name github-buildingblocks --username <GITHUB_USERNAME> --password "$BB_PACKAGES_TOKEN" \
     --configfile "<path to your user-level NuGet.Config>"
   ```

   On Windows the password is encrypted by default; on Linux and macOS it can only be stored in clear text (`--store-password-in-clear-text`), so prefer the environment-variable form there.
3. Never commit a `NuGet.Config` that contains a token. This repository's `NuGet.Config` deliberately has no GitHub feed.

## Installing packages in an external project

Add a repository-level `NuGet.Config` with package source mapping. Mapping `BuildingBlocks.*` **only** to the GitHub feed matters: these IDs are not reserved on nuget.org, so an unmapped client could resolve a same-named public package (dependency confusion).

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="github-buildingblocks" value="https://nuget.pkg.github.com/OWNER/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="github-buildingblocks">
      <package pattern="BuildingBlocks.*" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
  <packageSourceCredentials>
    <github-buildingblocks>
      <add key="Username" value="%GITHUB_USERNAME%" />
      <add key="ClearTextPassword" value="%BB_PACKAGES_TOKEN%" />
    </github-buildingblocks>
  </packageSourceCredentials>
</configuration>
```

Replace `OWNER` with the GitHub owner. The `%VAR%` placeholders are expanded from environment variables, so the file is safe to commit. Then:

```bash
dotnet add package BuildingBlocks.Files --version 1.2.0
```

Pin explicit versions. Update through pull requests, reviewing release notes for major bumps.

## Package contents and metadata

- Each package contains `lib/net8.0` and `lib/net10.0`; CI and the publish workflow fail otherwise.
- Symbols are embedded in the assemblies (`DebugType=embedded`) with SourceLink and untracked-source embedding, so debugging works without a separate symbol package. A separate `.snupkg` is not produced because the GitHub Packages NuGet documentation describes no symbol-package support.
- The repository URL is written into the package from the git `origin`. Setting it links the package to the repository on GitHub Packages. It is passed explicitly in the publish workflow from `github.repository`.
- `EnablePackageValidation` is on. After a package's first release, set `PackageValidationBaselineVersion` to the previous stable version to fail the build on breaking API changes.
- A package README (`PackageReadmeFile`) is added per package when it is prepared for release; NuGet warns until then.

## Source mapping and vulnerability scanning

- This repository's `NuGet.Config` clears inherited sources, uses nuget.org only, and maps `*` to it.
- Vulnerability scanning conventions are described in [DEVELOPMENT.md](DEVELOPMENT.md#dependency-vulnerability-scanning). Recommended once the repository exists: enable Dependabot version and security updates for NuGet and GitHub Actions (actions are pinned to commit SHAs with the version in a comment).
