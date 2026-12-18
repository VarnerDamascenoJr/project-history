# Recorded Activities — Sales Event

[Project overview](../README.md) · [September journal](../2026-09.md) · [October journal](../2026-10.md) · [November journal](../2026-11.md) · [December journal](../2026-12.md)

The **2026-11-10** collection covered 36 merged PRs through `d542ee3`. The register grew to 44 through `0c671f5` on **2026-12-09** and **51 through `83a1df3`** on **2026-12-17**. The archive uses source Git, PR descriptions, CI results, and shared backlogs.

## Areas

| Area | Coverage |
| --- | --- |
| [Backend](backend.md) | Sales lifecycle, [ticket delivery and retries](backend.md#ticket-delivery-refactor), correlation, planning/statistical exports, forecasting, and stockout baselines |
| [Application security](application-security.md) | API-key roles, signed callbacks, rate limits, redacted context, safe JSON responses, and demo boundaries |
| [Dependencies and tooling](dependencies-and-tooling.md) | Go/container tooling, migrations, CI, trace integration, demo generator, and [local project Q&A](dependencies-and-tooling.md#local-project-questions-and-citations) |
| [Validation and publication](validation-and-publication.md) | Candidate-specific results, original evidence locations, all merged PRs, and direct-commit delivery boundaries |

Specific problems remain sections within these four areas. A PR may support more than one concern; the complete integration register lists each merged PR exactly once.

## Task sources and ownership

| Source | Identifiers preserved here | Import boundary |
| --- | --- | --- |
| [Portfolio backlog](https://github.com/VarnerDamascenoJr/OptiFlow/blob/b96520fec39e2b865104e45b5c8e6dfeb511c096/docs/portfolio-project-backlog.md) | P1.1–P1.7, P4.1, P4.3, P5.4 | P1 is Sales-owned. The archive records the Sales contribution to P4/P5. |
| [Statistical backlog](https://github.com/VarnerDamascenoJr/OptiFlow/blob/b96520fec39e2b865104e45b5c8e6dfeb511c096/docs/portfolio-statistics-masters-backlog.md) | S1.1–S1.6 | Tracks the statistical work, including the S1.5 stockout model refined in PR #38. |
| [React Dash correction backlog](https://github.com/VarnerDamascenoJr/react-dash/blob/91c14bd08770d593ed9b65f22f1432b89035d49c/docs/analytics-dashboard-backlog.md) | CFX1–CFX4, CFX9 | Records the December verification of the Sales corrections and the cross-repository demo. |

The [project overview](../README.md#backlog-at-the-2026-12-17-baseline) records shared backlog statuses and later Sales changes. The [ticket delivery table](backend.md#ticket-delivery-refactor) maps the seven original commits in PR #47 to follow-ups in PRs #50–#52.

Of 52 PRs, 51 merged. PR #15 closed without a merge. The [delivery register](validation-and-publication.md#delivery-register) lists the integrations in merge order, including PR #45 after PR #46.
