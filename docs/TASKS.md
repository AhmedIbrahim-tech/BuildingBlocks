# Tasks

Statuses: `Pending`, `In Progress`, `Development Completed`, `Verified`, `Blocked`.

Only the owner sets `Verified`. Status `Development Completed` means the work is done and verification evidence has been reported, awaiting owner review.

| ID | Task | Status | Gate before implementation |
|---|---|---|---|
| T-001 | Project Foundation & Repository Setup | Development Completed | Approved plan |
| T-002 | Files | Pending | Architecture and requirements review |
| T-003 | Notifications | Pending | Architecture and requirements review |
| T-004 | Exception Handling | Pending | Architecture and requirements review |
| T-005 | Auditing | Pending | Architecture and requirements review |
| T-006 | Caching | Pending | Architecture and requirements review |
| T-007 | Background Jobs | Pending | Architecture and requirements review |
| T-008 | Identity | Pending | Architecture and requirements review |
| T-009 | Permissions | Pending | Architecture and requirements review |
| T-010 | Documentation, Repository Cleanup & Delivery Readiness | Pending | All previous tasks verified |

## T-001 notes

- Scope: build infrastructure, workflows, documentation, `CLAUDE.md`. No modules, no packages published, no remote repository.
- Pending owner decisions: GitHub owner/URL, authors and copyright, license ([PACKAGING.md](PACKAGING.md#pending-owner-decisions)).
- Not verifiable until a remote exists: workflow execution on GitHub, SourceLink and repository URL in the real repository, GitHub Packages push.
