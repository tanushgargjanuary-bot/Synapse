# Threat Model

## Scope and assets

Covers capture, ingestion, storage, extraction, retrieval, agents, integrations, sync, backups, and public distribution. Assets include conversations/attachments, personal claims, project history, agent records, credentials, keys, indexes, backups, audit records, and release artifacts.

## Threat actors

Malicious webpage/document authors, compromised connector authors, compromised accounts/apps, host malware, malicious agents, unauthorised users/tenants, stolen GitHub/cloud credentials, malicious dependencies, operator error, and recipients of over-broad exports.

## Threats and mitigations

| Threat | Required mitigation |
|---|---|
| Prompt injection in captured content | Treat retrieval as untrusted; policy and permissions remain separate |
| Malicious attachment | Safe parsers, size limits, scanning, isolation |
| Compromised connector | Least privilege, provenance, isolation, revocation |
| Cookie/credential theft | No cookie or credential access |
| Cross-project/user/tenant access | Server-side authorization and adversarial tests |
| Database/backup theft | Encryption and key separation |
| Secret committed to Git | Ignore rules, scanning, rotation and history response |
| Malicious dependency | Lockfiles, review, scanning, SBOM |
| False extraction | Source evidence, uncertainty labels, user correction |
| Corruption/loss | Transactions, integrity checks, backups, restore drills |
| Duplicate/out-of-order events | Idempotency keys, source order, timestamps |
| Partial sync | Checkpoints, retry, reconciliation |
| Accidental public release | Separate stores, release review, history inspection |
| Malicious agent request | Per-agent capabilities and approval |
| Malicious update | Release verification, pinned versions, rollback |

## Assumptions

Host devices may be compromised. APIs/exports and browser interfaces change. Connectors can report incomplete metadata. AI extraction can be wrong. User information changes. GitHub privacy settings do not protect data copied into logs/artifacts. Encryption at rest does not protect against malware running as the unlocked user.

## Connector review

For each connector document data accessed, consent surface, authentication, permissions, collected fields, external transmission, storage, failure/revocation, abuse cases, and tests.

This is a baseline, not proof that every threat is mitigated.
