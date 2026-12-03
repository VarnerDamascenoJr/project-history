# React Dash

A frontend-only analytics dashboard for the `sales-analytics-export.v1` contract produced by Sales Event. The default experience uses a versioned local fixture; an optional API path loads operational analytics for viewing and browser-side export.

**Source:** [VarnerDamascenoJr/react-dash](https://github.com/VarnerDamascenoJr/react-dash)  
**History imported:** 2026-11-07; updated 2026-12-03

**Source baseline:** [`3beb799`](https://github.com/VarnerDamascenoJr/react-dash/commit/3beb79917e5da51db82073897652cfb6b172b68c), the merge of [PR #44](https://github.com/VarnerDamascenoJr/react-dash/pull/44) into `main` on 2026-12-03 in `America/Fortaleza`.

## Reading guide

| Record | Coverage |
| --- | --- |
| [October 2023](2023-10.md) | Create React App initialization and package setup |
| [November 2023](2023-11.md) | Administrative dashboard components, navigation, and mock tables |
| [December 2023](2023-12.md) | Original pages, forms, global styling, and theme context |
| [April 2024](2024-04.md) | README update |
| [August 2024](2024-08.md) | Initial TypeScript configuration |
| [May 2026](2026-05.md) | Vite/TypeScript migration |
| [June 2026](2026-06.md) | Demo authentication, shell redesign, and architecture documentation |
| [September 2026](2026-09.md) | Sales analytics, exports, responsive UI, style checks, and browser coverage |
| [October 2026](2026-10.md) | Integrated-demo findings, fallback, localization, CI, and stacked refactors |
| [November 2026](2026-11.md) | Main-branch integrations and optional Sales API evidence automation |
| [December 2026](2026-12.md) | Live-stack rehearsal, clean browser verification, and cross-repository checks |
| [Activity archive](completed-activities/README.md) | Four broad areas, task boundaries, validation, and the 44-PR delivery register |

## Technical context and decisions

React 18, TypeScript, Vite, MUI/Data Grid, Recharts, Sass, i18next, Vitest, and Playwright form the current stack. The active routes are the demo login and protected `/` dashboard; sidebar domain entries navigate to sections. Legacy users/products/forms remain in source but are outside the active product.

- Keep fixture loading deterministic and API integration optional, with readable fallback.
- Keep analytics types, transformers, client, and exporters in their domain; share UI and utilities only where responsibilities match.
- Store non-secret filters and language preferences safely; keep the API key in memory. `VITE_*` values are browser-visible.
- Treat client-side login as a demonstration, not a server-enforced security boundary. This repository has no backend, database, ORM, or migrations.
- Bundle Portuguese/English catalogs, translate feedback at render time, preserve BRL and raw export data, and use context-owned type contracts.
- Keep baseline browser tests independent of the Sales service; run real-API evidence as an explicit optional path.

## Latest recorded validation

On **2026-12-01**, an isolated Sales stack generated 50 sales and 470 events. The real API evidence capture passed, as did all 32 E2E cases with the API enabled on desktop and mobile. The unit suite passed 82 tests with one worker after two initial timeouts under concurrent load. A clean Ubuntu 24.04 Playwright container run passed 30 browser tests, with two live API cases skipped. The container supplied system dependencies; the Ubuntu 20.04 host required a compatibility override. See [December](2026-12.md) and [validation](completed-activities/validation-and-publication.md#december-verification) for boundaries and sources.

On **2026-12-03**, focused table-order tests passed in desktop and mobile, and the backend API, CLI, and dashboard loaded a 470-event dataset with `limit=10000`. The CFX1–CFX4 and CFX9 cross-repository checks were reported in [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45), which was **open, not merged**, when this history was updated. The limit was 10,000; the dataset contained 470 events. No application tests were rerun to create this history update.

## Import boundary and open work

The original import covered 34 merged PRs through `fa02c9d`; this update adds PRs #35–#44 through `3beb799`, for 44 merged PRs. PRs #35–#40 changed code or tooling in November; PRs #41–#44 recorded subsequent verification in December. Earlier uncertainty about CFX5–CFX8 is historical, not the status at the updated baseline. See the [active source backlog](https://github.com/VarnerDamascenoJr/react-dash/blob/3beb79917e5da51db82073897652cfb6b172b68c/docs/analytics-dashboard-backlog.md) for merged status; the cross-repository closure report is proposed in open PR #45.

## Original import assessment (2026-11-07)

The following assessment records the state understood at the original import and is superseded by the later verification above.

The source backlog mixes original planning with later progress. RD1, RD3, RD4, and RD5 explicitly describe completion; RD0 retains a completion criterion. RD2's technical base and later UI controls are delivered, but its original wiring note remains. RD4.1 is still described as in progress despite its completed sub-deliveries. This history does not rewrite those statuses.

| Correction | Imported evidence and boundary |
| --- | --- |
| CFX1 | Numeric/JSON correction belongs to Sales Event; no backend completion imported here. |
| CFX2 | Frontend empty-response fallback delivered in PR #22; backend HTTP serialization behavior is outside this import. |
| CFX3 | Dashboard demo-key documentation/tests aligned in PR #23; no cross-repository completion inferred. |
| CFX4 | Dashboard generator instructions delivered in PR #24; generator ownership remains Sales Event. |
| CFX5 | Automation delivered in PR #25; latest execution used a simulated API, not the real backend. |
| CFX6 | Browser installation is documented; latest local validation still used a host-specific Chrome workaround. |
| CFX7 | Recharts JSDOM warning remains in the latest validation. |
| CFX8 | Newest-first table ordering is a recorded request; no verified completion imported. |
| CFX9 | Demo-state reset is cross-repository planning; no verified completion imported. |


## Source documentation at the original import

- [Project README](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/README.md)
- [Architecture](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/architecture.md)
- [Localization](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/localization.md)
- [Type ownership](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/type-organization.md)
- [Shared UI and utilities](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/reusability.md)
- [Testing and optional API evidence](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/testing.md)
- [Demo checklist](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/demo-checklist.md)
- [Actual frontend CI scope](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/.github/workflows/ci.yml)
