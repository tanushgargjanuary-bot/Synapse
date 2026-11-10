# Testing Strategy

## Objective

Test normal behaviour, adversarial inputs, privacy boundaries, data integrity, and recovery. Happy-path tests alone are insufficient.

## Categories

Unit; protocol/schema contract; connector compatibility; integration; end-to-end; authorization/isolation; security; prompt-injection/adversarial; ingestion integrity/deduplication; sync/retry; performance/resource limits; backup/restore; migration; privacy/deletion; regression.

## Mandatory scenarios

1. Repeated event delivery.
2. Out-of-order events.
3. Missing source identifiers.
4. Interrupted ingestion and retry.
5. Partial capture/gap reporting.
6. Expired or revoked credential.
7. Unknown permission.
8. Malformed or oversized event.
9. Prompt injection in conversation.
10. Malicious document/parser exhaustion.
11. Cross-project access attempt.
12. Cross-user/tenant access attempt.
13. Agent requests broader access.
14. Export includes restricted data.
15. Secret appears in content/log.
16. Mid-batch sync failure.
17. Migration failure.
18. Backup restore with wrong/missing key.
19. Deletion propagation.
20. Provider interface changes or permission loss.
21. Connector reports success but misses events.
22. Public build includes private fixture/config.
23. Concurrent writes/duplicate jobs.
24. Clock drift/invalid timestamps.

## Quality gates

No release with failing required tests, unresolved critical/high security findings, unreviewed breaking schema changes, secret scan alerts, missing migration/rollback plan, unverified restore for data-changing releases, or unexplained capture completeness regression.

## Test data and reports

Use synthetic identities, conversations, and credentials. Never use personal exports in public CI. Report commands, counts, pass/fail, skipped tests, gaps, and environment. Never claim tests passed unless actually executed.
