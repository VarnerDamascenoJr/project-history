# React Dash

A frontend-only analytics dashboard for the `sales-analytics-export.v1` contract produced by Sales Event. The default experience uses a versioned local fixture; an optional API path loads operational analytics for viewing and browser-side export.

**Source:** [VarnerDamascenoJr/react-dash](https://github.com/VarnerDamascenoJr/react-dash)  
**History imported** on 2026-11-07 and updated on 2026-12-08.

**Source baseline** is the 2026-12-05 merge of PR #45 into `main` in `America/Fortaleza`. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) · [`91c14bd`](https://github.com/VarnerDamascenoJr/react-dash/commit/91c14bd08770d593ed9b65f22f1432b89035d49c)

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
| [December 2026](2026-12.md) | Live-stack rehearsal, browser verification, logout test diagnostics, and cross-repository checks |
| [Activity archive](completed-activities/README.md) | Task boundaries, validation, and the 46-PR delivery register |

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

On **2026-12-03**, focused table-order tests passed on desktop and mobile. The backend API, CLI, and dashboard loaded a 470-event dataset with `limit=10000`. The cross-repository results were merged into the backlog on **2026-12-05**. [December journal](2026-12.md) · [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45)

The logout test change merged on **2026-12-05** reports passing repeated desktop and mobile runs, including runs alongside a frontend build. The original timeout did not recur during those checks, and its cause remains open under CFX10. [December journal](2026-12.md#2026-12-05--improve-logout-test-diagnostics-and-update-the-backlog) · [PR #46](https://github.com/VarnerDamascenoJr/react-dash/pull/46)

## Backlog at the 2026-12-05 baseline

The active source backlog records CFX1–CFX9 as verified. CFX10 remains open after the logout test mitigation. The original RD0–RD5 plan, including RD4.1, is preserved in the historical planning snapshot. [Active source backlog](https://github.com/VarnerDamascenoJr/react-dash/blob/91c14bd08770d593ed9b65f22f1432b89035d49c/docs/analytics-dashboard-backlog.md) · [Historical planning snapshot](https://github.com/VarnerDamascenoJr/react-dash/blob/91c14bd08770d593ed9b65f22f1432b89035d49c/docs/archive/analytics-dashboard-history.md)

| ID | Status | Recorded evidence |
| --- | --- | --- |
| CFX1 | Verified | Sales Event serialization tests and a 470-event export requested with `limit=10000`. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX2 | Verified | Sales Event returns a JSON `500` on encoding failure. React Dash handles an empty `200` response with a fallback. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX3 | Verified | The isolated Sales API returned `200` for the seeded support key and `401` for an invalid key. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX4 | Verified | Generator tests passed and the isolated run produced 50 sales. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX5 | Verified | The live Sales API rehearsal produced screenshots and browser exports. [PR #41](https://github.com/VarnerDamascenoJr/react-dash/pull/41) |
| CFX6 | Verified | A fresh checkout with an empty browser cache passed in the Playwright container. [PR #42](https://github.com/VarnerDamascenoJr/react-dash/pull/42) |
| CFX7 | Verified | Unit tests passed without Recharts dimension warnings. Browser chart exports passed on desktop and mobile. [PR #43](https://github.com/VarnerDamascenoJr/react-dash/pull/43) |
| CFX8 | Verified | The table starts newest first, supports manual sorting, and preserves source order in JSON and CSV exports. [PR #44](https://github.com/VarnerDamascenoJr/react-dash/pull/44) |
| CFX9 | Verified | The Postgres integration test covered scoped, repeatable, atomic demo reset and run isolation. [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX10 | Open, test mitigated | The logout test allows 60 seconds and retains auth traces on failure. The original desktop timeout still needs a confirmed cause. [PR #46](https://github.com/VarnerDamascenoJr/react-dash/pull/46) |

The history includes all 46 merged PRs through this baseline, including the three PRs that originally merged into intermediate branches. [Delivery register](completed-activities/validation-and-publication.md#delivery-register)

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
