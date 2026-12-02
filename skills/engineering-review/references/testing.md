# Testing and correctness review

Start from acceptance criteria and failure modes, then pick evidence with the
table below.

## Choose test types by project trait

| When | Add |
| --- | --- |
| Always | Unit tests for domain logic and edge conditions; a regression test per bug fix; a smoke test after each deploy |
| Code crosses a database, queue, or outside service | Integration tests |
| Critical user journeys (sign-in, authorization, payments, data integrity) | E2E tests |
| Meaningful component state behavior | Component tests |
| UI behavior code assertions cannot prove | Visual/accessibility checks |
| Sign-in, multiple users, or tenants | Security tests: permission bypass, tenant isolation, injection inputs |
| Public API, separately released client (for example mobile), or outside provider integration | Contract/schema tests |
| Parsers, money/tax/date math, serialization, or any rule that must hold for all inputs | Property-based tests |
| Small high-consequence logic (pricing, permissions) | Mutation testing on that module only |
| Launch, expected traffic spike, or a scale target in the profile | Load test at the profile's peak |
| Low tolerance for downtime or spiky traffic | Stress test to find the breaking point and confirm failure behavior |
| Stable serialized output only | Snapshot tests (never the main assertion for UI) |

Record the chosen types in `Controls in force`.

Look for assertions that could pass while behavior is broken, mocks that remove
the risk under test, flaky timing, shared-state pollution, missing negative or
permission cases, environment-only differences, and bug fixes without regression
coverage. Coverage percentage is a diagnostic, not a definition of quality.

Report the exact verification commands run, results, and missing evidence. A
build proves buildability, not correctness.
