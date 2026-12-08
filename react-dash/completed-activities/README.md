# Recorded Activities — React Dash

[Project overview](../README.md) · [September journal](../2026-09.md) · [October journal](../2026-10.md) · [November journal](../2026-11.md) · [December journal](../2026-12.md)

Imported on **2026-11-07** through `fa02c9d` (34 merged PRs) and updated on **2026-12-03** through `3beb799` (44 merged PRs). The **2026-12-08** update extends the source baseline to `91c14bd` (46 merged PRs) using source Git, PR descriptions, CI results, and dated verification reports.

## Areas

| Area | Coverage |
| --- | --- |
| [Frontend](frontend.md) | Original dashboard, analytics product, exports, responsive layout, localization, and shared UI |
| [Application security](application-security.md) | Demo authentication boundaries, redirects, API-key handling, and credential-safe evidence |
| [Dependencies and tooling](dependencies-and-tooling.md) | Vite/TypeScript migration, style checks, repository workflows, types, and CI |
| [Validation and publication](validation-and-publication.md) | Historical results, execution limits, and the complete PR delivery register |

Specific problems are sections within these four areas. Frontend replaces Backend because this project has no server-side implementation. Delivery summaries can refer to the same PR when it addresses several concerns; the complete delivery register lists each PR exactly once.

## Task and evidence boundaries

The updated source baseline records verification of CFX1–CFX9. PR #46 delivered the test mitigation for CFX10, and the cause of the intermittent desktop timeout remains under investigation. [Backlog status](../README.md#backlog-at-the-2026-12-05-baseline) · [December journal](../2026-12.md#2026-12-05--improve-logout-test-diagnostics-and-update-the-backlog)

The November 4 API evidence used a simulated server; the later December 1 rehearsal used a real isolated Sales stack. Validation counts belong to their dated candidates and are not new runs for this history update.
