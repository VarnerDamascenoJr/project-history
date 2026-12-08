# Application Security — React Dash

[Archive index](README.md) · [Project overview](../README.md)

## Demo login and route boundaries

June 2026 added client-side demo authentication and protected/public route guards. Browser coverage later exercised invalid login, redirects, authenticated login-page access, logout, and session cleanup. These are demo UI/session behaviors, not backend authentication or authorization guarantees.

PR #31 improved required fields, pending-submit locking, retry feedback, and complete query/fragment return destinations. Its description also records regression coverage for malformed state, external destinations, and login loops; the server-side security boundary remains outside this frontend repository.

**References:** [June journal](../2026-06.md), [PR #19](https://github.com/VarnerDamascenoJr/react-dash/pull/19), [PR #31](https://github.com/VarnerDamascenoJr/react-dash/pull/31), [auth coverage and limits](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/testing.md).

On 2026-12-05, PR #46 increased the logout test timeout to 60 seconds and retained failure traces for the auth tests. Login, logout, and session-cleanup coverage was exercised on desktop and mobile. The timeout investigation remains open under CFX10. [PR #46](https://github.com/VarnerDamascenoJr/react-dash/pull/46) · [December journal](../2026-12.md#2026-12-05--improve-logout-test-diagnostics-and-update-the-backlog)

## API-key handling and fallback

The optional API sends `X-API-Key`; only non-secret settings are selected for persistence. The key remains in page memory through loading/localization and is not included in preference storage. `VITE_*` settings are browser-visible and unsuitable for secrets. CFX3 aligned documentation and tests with the seeded development convention; it did not introduce real credentials into the history.

CFX2's empty-response handling provides readable frontend fallback. At the original November 7 import, the related Sales Event serialization correction had not been verified here. Later checks covered the API's JSON `500` on encoding failure and the dashboard's fallback on an empty `200`. The report merged on December 5. [December journal](../2026-12.md) · [PR #45](https://github.com/VarnerDamascenoJr/react-dash/pull/45)

**References:** [PR #2](https://github.com/VarnerDamascenoJr/react-dash/pull/2), [PR #6](https://github.com/VarnerDamascenoJr/react-dash/pull/6), [PR #22](https://github.com/VarnerDamascenoJr/react-dash/pull/22), [PR #23](https://github.com/VarnerDamascenoJr/react-dash/pull/23), [PR #28](https://github.com/VarnerDamascenoJr/react-dash/pull/28), [PR #29](https://github.com/VarnerDamascenoJr/react-dash/pull/29), [PR #32](https://github.com/VarnerDamascenoJr/react-dash/pull/32).

## Evidence capture without retaining the key

CFX5's PR #25 clears the API-key field before screenshots, disables traces/video in API and evidence specs, ignores generated evidence, and keeps the real-API path opt-in. The default browser suite uses an intercepted response rather than requiring credentials or a running backend.

The November 4 optional-scenario run and five PNGs used a simulated HTTP server. Later, PR #36 reported an isolated real-stack run and PR #41 recorded a further real-stack rehearsal; neither establishes every possible credential-exposure path.

**References:** [PR #25](https://github.com/VarnerDamascenoJr/react-dash/pull/25), [evidence execution boundaries](https://github.com/VarnerDamascenoJr/react-dash/blob/fa02c9d6a0c42cbcc02a8532e3efc25b60df49e2/docs/testing.md).

## Security evidence scope

No dependency-security remediation campaign, clean audit result, or production-authentication implementation is imported for React Dash. This history records the documented boundaries and delivered regressions; it does not infer security guarantees from a passing UI suite.
