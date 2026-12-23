# Roadmap

Modules are delivered one task at a time, in this order. Each module task begins with an architecture and requirements review that the owner approves before implementation (see [DEVELOPMENT.md](DEVELOPMENT.md)). The next task starts only after the owner approves the previous one.

| Order | Task | Module | Notes |
|---|---|---|---|
| 1 | T-001 | Foundation | Build infrastructure, CI/CD, documentation |
| 2 | T-002 | Files | |
| 3 | T-003 | Notifications | |
| 4 | T-004 | Exception Handling | Also settles the shared exception conventions referenced in [CODING_STANDARDS.md](CODING_STANDARDS.md) |
| 5 | T-005 | Auditing | |
| 6 | T-006 | Caching | |
| 7 | T-007 | Background Jobs | |
| 8 | T-008 | Identity | |
| 9 | T-009 | Permissions | |
| 10 | T-010 | Documentation, Repository Cleanup & Delivery Readiness | Final task; no cleanup happens before it |

## Open questions for the reviews

These are intentionally not decided now and are resolved in the relevant module review:

- Whether and how modules depend on each other (for example whether Auditing, Permissions or Notifications build on Identity or Exception Handling). The default is no inter-module dependency.
- Whether a module needs provider packages (storage backends, delivery channels) and how they are split.
- Which third-party libraries, if any, each module justifies.
- The `PackageReadmeFile`, license, authors and copyright values (owner decisions, see [PACKAGING.md](PACKAGING.md#pending-owner-decisions)).
