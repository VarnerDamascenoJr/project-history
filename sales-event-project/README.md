# Sales Event

An event-driven ticket sales backend covering asynchronous reservations, payments, ticket issuance, email delivery, check-in, distributed observability, and operational analytics for React Dash and OptiFlow.

**Source:** [VarnerDamascenoJr/sales-event-project](https://github.com/VarnerDamascenoJr/sales-event-project)

**History collected** on 2026-11-10 and updated on 2026-12-09.

**Source baseline** is the **2026-12-05** merge of PR #46 into `main` in `America/Fortaleza`. [PR #46](https://github.com/VarnerDamascenoJr/sales-event-project/pull/46) · [`0c671f5`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/0c671f532c0eeffec97bb0f9136b4f271dd2f53c)

## Reading guide

| Record | Coverage |
| --- | --- |
| [May 2026](2026-05.md) | Original sales backend, payments, tickets, outbox, check-in, retention, migrations, and access controls |
| [June 2026](2026-06.md) | Architecture, domain, operational documentation, and agent guide |
| [August 2026](2026-08.md) | Initial OpenTelemetry implementation before its September integration |
| [September 2026](2026-09.md) | Correlation, dedicated retry worker, reliable publication, failure demos, portfolio integration, statistical exports, and HTTP refactors |
| [October 2026](2026-10.md) | Analytics corrections, demo generator, responsibility splits, and observability/database-reader coverage |
| [November 2026](2026-11.md) | Stockout regression, analytics access and error coverage, isolated demo generation, and RabbitMQ/OTLP verification |
| [December 2026](2026-12.md) | Cross-repository analytics verification and email retry fixture correction for OptiFlow |
| [Activity archive](completed-activities/README.md) | Four broad areas with original task identifiers and delivery boundaries |
| [Integration register](completed-activities/validation-and-publication.md#delivery-register) | All 44 merged PRs, local merge dates, target branches, integration commits, and available checks |

## Technical context and decisions

Go 1.22, Gin, PostgreSQL through `pgx/v5`, and RabbitMQ form the backend. Separate API, sales/ticket worker, email retry worker, and migration commands run through Docker Compose. Prometheus, Loki, Promtail, Grafana, and optional OpenTelemetry/OTLP provide observability. There is no frontend in this source repository.

- Accept `POST /sales` asynchronously; a successful acceptance does not mean the worker has persisted the sale or reserved inventory yet.
- Reserve inventory before payment, restore it on failed payment, and record completion/failure events transactionally in the outbox.
- Issue QR tickets after `SALE_COMPLETED`; use persisted state and uniqueness constraints for replay and duplicate check-in handling.
- Publish with RabbitMQ confirms and `mandatory=true`; unbound routes, negative acknowledgements, and confirmation errors keep outbox events in retry/dead-letter processing.
- Run email retries in a dedicated process while retaining the existing five-attempt policy, capped exponential backoff, and locking behavior.
- Preserve request, correlation, transaction, and W3C trace context across HTTP, RabbitMQ, outbox, workers, and logs.
- Keep `sales-event-optiflow-export.v1` planning history separate from the statistical `sales-analytics-export.v1` contract. Share analytics database reading between CLI and HTTP.
- Expose uncertainty through funnel intervals/posteriors, censored timing observations, temporal demand evaluation, stockout estimates, and simulation priors. These are documented baselines, not new research conclusions.
- Serialize analytics JSON before sending HTTP 200; sanitize non-finite numbers and return a contextual, safe HTTP 500 on remaining serialization failures.

## Latest recorded validation

The December 5 main CI run at `0c671f5` succeeded. PR #46 reports that the full Sales integration suite passed against isolated PostgreSQL and RabbitMQ. All three integration-test sales were exported without filtering, both completed sales had items, and the resulting export imported and ran in OptiFlow. [PR #46](https://github.com/VarnerDamascenoJr/sales-event-project/pull/46) · [Main CI](https://github.com/VarnerDamascenoJr/sales-event-project/actions/runs/47562921919)

On December 3, the integrated React Dash rehearsal used Sales Event at `3c7e7dc`. A 50-sale dataset produced 470 events, and the API, CLI, and desktop dashboard loaded the export with `limit=10000`. The shared backlog records the scoped demo reset, launcher, serialization, and key checks alongside that result. [December journal](2026-12.md) · [Shared verification report](https://github.com/VarnerDamascenoJr/react-dash/pull/45)

## Earlier recorded validation

[PR #37](https://github.com/VarnerDamascenoJr/sales-event-project/pull/37) reports a shuffled full Go test run through Docker and **100% statement coverage for `internal/analyticsdb`**. Database-reader tests use `Queryer`/`pgx.Rows` doubles without external PostgreSQL. The PR also reports that both extracted SQL statements remained byte-identical and that the new behavior tests passed against the original implementation before refactoring.

[PR #36](https://github.com/VarnerDamascenoJr/sales-event-project/pull/36) separately reports **98.2% statement coverage for `internal/observability`**, including an `httptest` OTLP collector for traces, metrics, and logs. Remaining uncovered paths concern exporter construction failures. These percentages apply to their named packages and candidates, not the whole application.

The October main run at `d542ee3` passed unit tests, lint, integration tests, and runtime image builds, with Compose cleanup succeeding. Its timestamp is October 15 in UTC and **2026-10-14** in Fortaleza. [PR #37 check](https://github.com/VarnerDamascenoJr/sales-event-project/actions/runs/38667791073) · [October main CI](https://github.com/VarnerDamascenoJr/sales-event-project/actions/runs/38668042281)

The [validation archive](completed-activities/validation-and-publication.md) preserves earlier limits, including PR #3's missing local Compose plugin and PR #22's failed Docker image pull. No application tests, build, dependency audit, data generation, or integrated demo were rerun for this collection.

## Backlog at the 2026-12-05 baseline

Sales Event tracks these tasks in shared backlogs. The table records the Sales contribution and the status reported by each source. [Portfolio backlog](https://github.com/VarnerDamascenoJr/OptiFlow/blob/b96520fec39e2b865104e45b5c8e6dfeb511c096/docs/portfolio-project-backlog.md) · [Statistical backlog](https://github.com/VarnerDamascenoJr/OptiFlow/blob/b96520fec39e2b865104e45b5c8e6dfeb511c096/docs/portfolio-statistics-masters-backlog.md) · [React Dash correction backlog](https://github.com/VarnerDamascenoJr/react-dash/blob/91c14bd08770d593ed9b65f22f1432b89035d49c/docs/analytics-dashboard-backlog.md)

| Tasks | Recorded status and Sales evidence |
| --- | --- |
| P1.1–P1.7 | Completed in the portfolio backlog. PR #44 adds real-broker coverage for trace continuity, baggage, and correlation metadata under P1.3/P1.4. PR #46 corrects the P1.1 retry test fixture. [PR #44](https://github.com/VarnerDamascenoJr/sales-event-project/pull/44) · [PR #46](https://github.com/VarnerDamascenoJr/sales-event-project/pull/46) |
| P4.1 | Completed in the portfolio backlog. PR #43 corrects the Loki query for OTLP structured metadata and reports a correlated API/worker smoke. [PR #43](https://github.com/VarnerDamascenoJr/sales-event-project/pull/43) |
| P4.3 | Completed in the portfolio backlog. PR #46 reports that an unfiltered Sales export from the integration database imported and ran in OptiFlow after the fixture correction. [PR #46](https://github.com/VarnerDamascenoJr/sales-event-project/pull/46) |
| P5.4 | Completed in the portfolio backlog. The December 5 Sales main CI run succeeded. [Main CI](https://github.com/VarnerDamascenoJr/sales-event-project/actions/runs/47562921919) |
| S1.1–S1.6 | Checked in the statistical backlog. PR #38 corrects the stockout calculation under S1.5 for large expected demand. [PR #38](https://github.com/VarnerDamascenoJr/sales-event-project/pull/38) |
| CFX1 | Verified. Large-demand stockout tests passed and the 470-event live export loaded through API, CLI, and dashboard. [PR #38](https://github.com/VarnerDamascenoJr/sales-event-project/pull/38) · [Shared verification](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX2 | Verified. Backend coverage checks a safe JSON `500` and contextual logging on serialization failure. [PR #39](https://github.com/VarnerDamascenoJr/sales-event-project/pull/39) · [Shared verification](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX3 | Verified. The seeded role matrix was exercised against a live analytics endpoint, and the December rehearsal confirmed `200` for the seeded support key and `401` for an invalid key. [PR #40](https://github.com/VarnerDamascenoJr/sales-event-project/pull/40) · [Shared verification](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX4 | Verified. The launcher works from outside the repository root, and an isolated run produced 50 sales. [PR #41](https://github.com/VarnerDamascenoJr/sales-event-project/pull/41) · [Shared verification](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| CFX9 | Verified for atomic, repeatable reset of seeded inventory and current-run check-ins. The reset preserves prior sales. [PR #42](https://github.com/VarnerDamascenoJr/sales-event-project/pull/42) · [Shared verification](https://github.com/VarnerDamascenoJr/react-dash/pull/45) |
| Correlated sales journey test | PR #45 remains open as of 2026-12-09. The candidate adds Tempo assertions for the approved journey, complementing the merged RabbitMQ test. [Sales Event PR #45](https://github.com/VarnerDamascenoJr/sales-event-project/pull/45) |

## Import boundary

The original November 10 collection covered 36 merges through `d542ee3`. The December 9 update adds PRs #38–#44 and #46 through `0c671f5`, for 44 merged PRs. The register also records the status of the closed PR #15 and open PR #45. [Integration register](completed-activities/validation-and-publication.md#delivery-register)

Earlier architecture/agent notes retain pre-confirm RabbitMQ descriptions, and some testing documentation refers to old router filenames. The later implementation, README, PRs, and dated journals establish the subsequent behavior without rewriting those historical documents.

Original evidence paths under `/Users/varnerdamasceno/github-varner/evidence/` and `/home/varner/.codex/reports` were unavailable here. Their contents and screenshots were not inspected or copied; descriptions and shared backlog notes supply the attributed historical evidence.

The November 10 draft was published from `docs/sales-event-project-history` with one file per commit after authorization on November 11. December evidence comes from Git, the source PRs and CI, and the shared backlogs.

## Source documentation at the October baseline

- [Project README](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/README.md)
- [Architecture](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/architecture.md)
- [Domain and invariants](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/domain.md)
- [Database](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/database.md)
- [Analytics export](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/analytics-export.md)
- [OptiFlow planning export](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/optiflow-export.md)
- [Controlled failure scenarios](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/failure-scenarios.md)
- [Business journey dashboard](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/business-journey-dashboard.md)
- [Platform integration](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/observability-platform-integration.md)
- [Testing](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/testing.md)
- [CI scope](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/.github/workflows/ci.yml)
