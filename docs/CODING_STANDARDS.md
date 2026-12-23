# Coding Standards

Style is enforced by `.editorconfig` and the build (warnings are errors in CI). This document covers what tooling cannot.

## Language and compatibility

- C# 12 baseline (`LangVersion` 12.0) so one source tree compiles identically for `net8.0` and `net10.0`. Module-level overrides require prior owner approval and a justification.
- Nullable reference types are enabled. No `!` suppression without a comment explaining the invariant.
- Code must compile for both target frameworks. Use `#if` only when a BCL difference demands it and keep it local.

## API design

- Minimal public surface. Default to `internal`, `sealed` classes, and no public setters unless required.
- Public API is a compatibility contract: do not remove or change members in a minor or patch release (see [PACKAGING.md](PACKAGING.md)).
- No abstraction without a justified need. Do not add interfaces "for later".
- Register services through a single `Add<Module>(...)` extension on `IServiceCollection` where DI integration is needed. Libraries never create a `ServiceProvider`.
- Avoid static mutable state and hidden global configuration.

## Async and cancellation

- I/O-bound operations are async and return `Task`/`ValueTask`; no sync-over-async.
- Public async methods accept a trailing `CancellationToken cancellationToken = default` and pass it down.
- `ConfigureAwait(false)` is not required by the build (CA2007 is off); add it only where a module's review documents a reason.

## Configuration

- Use the Options pattern (`IOptions<T>`, validated at startup with `ValidateOnStart`).
- Options types validate themselves; invalid configuration fails fast with a clear message.
- No secrets in code, samples, tests, or defaults. Defaults must be the secure choice.

## Validation and exceptions

- Validate public arguments at the boundary with `ArgumentNullException.ThrowIfNull` and `ArgumentException.ThrowIf*`.
- Throw the most specific built-in exception that fits. Introduce a custom exception only when callers need to catch it distinctly; the shared approach is decided in T-004 (Exception Handling).
- Never swallow exceptions. Do not use exceptions for expected control flow.

## Security

- Secure by default: least privilege, TLS verification on, no insecure fallbacks.
- Never log secrets or personal data.
- Treat all external input as untrusted; avoid path traversal, injection, and unsafe deserialization.
- No credentials, tokens or keys in the repository (see `.gitignore`).

## Comments and documentation

- Code explains itself through naming. Do not add comments that restate the code, change logs, or generated commentary.
- Comment only non-obvious reasons (a workaround, an invariant, a protocol quirk).
- XML documentation is generated but not mandatory (CS1591 is suppressed); write it for public API where it adds information.

## Tests

- Every behavior change comes with tests. See the testing strategy in [DEVELOPMENT.md](DEVELOPMENT.md).
- Test names describe behavior: `Method_Condition_Expected`.
