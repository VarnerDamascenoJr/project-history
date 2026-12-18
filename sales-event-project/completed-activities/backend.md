# Backend — Sales Event

[Archive index](README.md) · [Project overview](../README.md)

## Original sales, payment, and ticket lifecycle

May's direct commits established HTTP acceptance, asynchronous reservation, event-scoped queries, customer contact capture, pending payment, QR-ticket issuance/email, transactional payment outbox, check-in, retention, retry state, and payment intents/webhooks. API acceptance precedes persistence; failed payments restore inventory. Historical changes to broker and retry behavior are recorded at their actual later dates.

**References:** [May journal](../2026-05.md), [domain at the baseline](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/domain.md).

## Dedicated email retries and reliable publication

| Original task | Problem and delivered behavior | Evidence and limits |
| --- | --- | --- |
| P1.1 | Retry processing shared the main worker lifecycle. Added a separately deployable retry command, health/metrics, Compose target, and integration smoke while retaining backoff, locking, and dead-letter policy. | [PR #4](https://github.com/VarnerDamascenoJr/sales-event-project/pull/4), [PR #5](https://github.com/VarnerDamascenoJr/sales-event-project/pull/5); shared backlog reports completion and later 2026-09-16 validation |
| P1.5 | Successful publish calls did not prove routing/acknowledgement. Enabled confirms and mandatory routing; `nack`, returns, and confirmation failures preserve outbox retry/dead-letter state. | [PR #9](https://github.com/VarnerDamascenoJr/sales-event-project/pull/9); broker acknowledgement does not establish consumer processing |

The five-attempt retry policies cap exponential backoff at one hour. `SALE_FAILED` still has no local consumer binding; its deliberate unbound route demonstrates failed publication instead of silent success.

## Correlation and observability across the journey

| Original task | Delivered behavior | Reference |
| --- | --- | --- |
| P1.2 | Persist request/correlation/transaction IDs and preserve context through reservation, payment, outbox, ticket/email, retry, and check-in | [PR #6](https://github.com/VarnerDamascenoJr/sales-event-project/pull/6), preceded by [PR #2](https://github.com/VarnerDamascenoJr/sales-event-project/pull/2)/[PR #3](https://github.com/VarnerDamascenoJr/sales-event-project/pull/3) |
| P1.3 | Carry correlation headers with W3C trace headers through RabbitMQ and derived events | [PR #7](https://github.com/VarnerDamascenoJr/sales-event-project/pull/7) |
| P1.4 | Optional OTLP plus shared business spans for sales, payment, outbox, messaging, delivery, email, and check-in | [PR #1](https://github.com/VarnerDamascenoJr/sales-event-project/pull/1), [PR #8](https://github.com/VarnerDamascenoJr/sales-event-project/pull/8) |
| P1.7 | Grafana business journey panels and explicit duplicate-payment/check-in metrics | [PR #11](https://github.com/VarnerDamascenoJr/sales-event-project/pull/11) |
| P4.1 | Distinct service identities/namespace, tested trace propagation, and documented shared-platform setup | [PR #12](https://github.com/VarnerDamascenoJr/sales-event-project/pull/12) |

The shared portfolio backlog reports these tasks completed. Platform-side collection/dashboards remain owned by the platform; this collection records the Sales contribution and attributed integrated smoke.

## Planning history for OptiFlow

P4.3 added `cmd/optiflow-export` and `sales-event-optiflow-export.v1` with sales/items, payment, email, tickets/check-ins, and correlation fields. The shared backlog separately records OptiFlow's importer, fixture, validation, and reproducible scenario. Export implementation and consumer acceptance are separate responsibilities.

**References:** [PR #13](https://github.com/VarnerDamascenoJr/sales-event-project/pull/13), [planning export documentation](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/optiflow-export.md).

## Statistical export and baseline models

| Original task | Delivered behavior and relevant limits | Reference |
| --- | --- | --- |
| S1.1 | Versioned events, UTC timestamps, status counts, and 1m/5m/1h/1d windows; some events derive from current entity state rather than a complete transition log | [PR #16](https://github.com/VarnerDamascenoJr/sales-event-project/pull/16) |
| S1.2 | Conditional funnel stages with Wilson intervals and Beta(1,1) posterior summaries, grouped by cohort/dimensions | [PR #17](https://github.com/VarnerDamascenoJr/sales-event-project/pull/17) |
| S1.3 | Payment/email/check-in timing, censored observations at export time, hazard buckets, and observed-event percentiles; percentiles exclude censored observations | [PR #18](https://github.com/VarnerDamascenoJr/sales-event-project/pull/18) |
| S1.4 | Moving-average demand with temporal evaluation, MAE/RMSE, and next-window forecasts; densified series capped at 500 windows per ticket | [PR #20](https://github.com/VarnerDamascenoJr/sales-event-project/pull/20) |
| S1.5 | Poisson stockout probability from current inventory and filtered demand; baseline sensitivity to sparse history/narrow filters remains documented | [PR #21](https://github.com/VarnerDamascenoJr/sales-event-project/pull/21) |
| S1.6 | `optiflow-sales-priors.v1` conversion, cancellation, demand, timing, and stockout parameters within the analytics export; consumer integration remains separate | [PR #22](https://github.com/VarnerDamascenoJr/sales-event-project/pull/22) |

PR #19 supplied the protected HTTP export and shared `analyticsdb` reader. S1.1–S1.6 are checked in the shared statistical backlog; this import preserves that source status without independently repeating its original bank/fixture, model, or cross-project acceptance checks. The synthetic fixture is contract evidence, not an empirical operational finding.

**References:** [PR #19](https://github.com/VarnerDamascenoJr/sales-event-project/pull/19), [analytics contract and limitations](https://github.com/VarnerDamascenoJr/sales-event-project/blob/d542ee346bcd3ededc746b6cb31cec33ee7d0eac/docs/analytics-export.md), [October corrections/refactors](../2026-10.md).

## November and December follow-ups

- **S1.5 and CFX1.** Large expected demand could underflow the Poisson recurrence and report full stockout risk with ample inventory. The calculation now sums the shorter tail from the inventory boundary and uses a continuity-corrected normal approximation for demand above 10 billion. [PR #38](https://github.com/VarnerDamascenoJr/sales-event-project/pull/38)
- **P4.1 and P1.3/P1.4.** The platform runbook now filters Loki's OTLP `correlation_id` metadata directly. The real RabbitMQ integration test separately verifies publish-to-consume trace continuity, baggage, and correlation IDs. Sales Event PR #45 added the Tempo assertions for an approved sale on 2026-12-09. [PR #43](https://github.com/VarnerDamascenoJr/sales-event-project/pull/43) · [PR #44](https://github.com/VarnerDamascenoJr/sales-event-project/pull/44) · [Sales Event PR #45](https://github.com/VarnerDamascenoJr/sales-event-project/pull/45)
- **P1.1 and P4.3.** The email retry integration fixture now seeds the sale item corresponding to the issued ticket. The full export from the isolated integration database imported and ran in OptiFlow after that test data correction. [PR #46](https://github.com/VarnerDamascenoJr/sales-event-project/pull/46) · [December journal](../2026-12.md)

## Ticket delivery refactor

All seven activities from `refactor/ticket-delivery-isolation` reached `main` in [PR #47](https://github.com/VarnerDamascenoJr/sales-event-project/pull/47) on **2026-12-14**. The original commits date to **2026-10-13**. The last column tracks how the implementation evolved through [`83a1df3`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/83a1df359c004685f9ce9c237b82d8efa8085a7e) on **2026-12-17**.

| Activity | Original commit | Result through PR #52 |
| --- | --- | --- |
| Isolate ticket delivery processing | [`376680a`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/376680ad658aad22c82fcfc342a1639aebaa53a3) | [PR #47](https://github.com/VarnerDamascenoJr/sales-event-project/pull/47) separated AMQP decoding from the delivery workflow and PostgreSQL store. |
| Separate ticket issuance | [`7b1e607`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/7b1e60701c1809cd8ce3cc9f307fee92191ad64b) | [PR #50](https://github.com/VarnerDamascenoJr/sales-event-project/pull/50) isolated issuance and its SQL while keeping the transaction in email preparation. |
| Separate email retries | [`d2aa201`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/d2aa201f9af937a4ceaaeae8aa9f6daaf7a7cc04) | [PR #51](https://github.com/VarnerDamascenoJr/sales-event-project/pull/51) moved batch processing to the dedicated retry processor. |
| Separate email status updates | [`cd5d664`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/cd5d6644fa6abb9f3d9a358b96413bddaf5921cc) | [PR #51](https://github.com/VarnerDamascenoJr/sales-event-project/pull/51) shared `recordEmailSent` and `recordEmailFailure` across initial delivery and retries. |
| Reorganize processor tests | [`378a151`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/378a1510a54bdb6eb5f94ecd2b43b6f461437a2e) | [PR #52](https://github.com/VarnerDamascenoJr/sales-event-project/pull/52) split handler and workflow cases and extracted shared test helpers. |
| Test issued ticket IDs | [`5e7b8ec`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/5e7b8ecc7c22a2a7bcee80a017229607b7767d4a) | The first tests checked ID stability and distinct sequences. Quantity, replay, and QR image tests followed in [PR #50](https://github.com/VarnerDamascenoJr/sales-event-project/pull/50). |
| Separate retry tests | [`0aa7f4a`](https://github.com/VarnerDamascenoJr/sales-event-project/commit/0aa7f4af7a58bf352fa8fbc5225f576d3053d12e) | [PR #51](https://github.com/VarnerDamascenoJr/sales-event-project/pull/51) extended the retry and backoff suite with batch failures, per-sale metadata, and database locking checks. |

### Issuance and replay

The [issuance code](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_issue.go) derives each ID from the sale ID, ticket type ID, and a sequence starting at one for that type. It generates a 256 × 256 PNG for the QR code. The [PostgreSQL adapter](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_issuance_postgres.go) uses the transaction owned by [email preparation](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_prepare.go) and ignores duplicate inserts on replay.

### Retry and delivery state

The [retry query](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/email_retry_postgres.go) selects due `FAILED` notifications with `FOR UPDATE OF en SKIP LOCKED`. The [retry processor](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_retry.go) rebuilds QR codes from existing tickets and retains exponential backoff capped at one hour. The fifth failed attempt moves the notification to `DEAD_LETTER`. The [shared status functions](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_status.go) use the initial delivery connection pool or the retry transaction. A successful external send can still precede a failed database update.

### Delivery tests

The [handler tests](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_processor_test.go) reject malformed input before any store or sender call. The [workflow tests](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_workflow_test.go) cover success, skipped delivery, preparation failure, send failure, failure to record a send error, and failure to persist success. Both suites use [shared fixtures and call tracking](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/internal/worker/ticket_delivery_helpers_test.go). The [retry integration tests](https://github.com/VarnerDamascenoJr/sales-event-project/blob/83a1df359c004685f9ce9c237b82d8efa8085a7e/tests/integration/email_retry_test.go) exercise the lock and persistence behavior against PostgreSQL.
