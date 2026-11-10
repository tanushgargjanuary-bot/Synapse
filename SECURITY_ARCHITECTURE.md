# Security Architecture

## Objective

Protect conversations, activity records, personal knowledge, files, credentials, and integrations against unauthorised access, disclosure, modification, and loss. A private Git repository is not a security boundary for personal records.

## Trust boundaries

External provider→connector; connector→local service; connector→core; untrusted content→extractor; extractor→knowledge store; user/agent→API/MCP; user/project/tenant boundaries; store→backup/export; private deployment→public source; build/dependencies→release.

## Required controls

### Identity and access
Authenticate users and integrations. Enforce server-side authorization on every operation. Deny by default. Scope by tenant, user, project, sensitivity, and action. Separate read/write/export/delete/admin. Use revocable short-lived credentials. Require approval for broad export, destructive actions, permission changes, and external publication.

### Connectors
Declare capabilities and requested permissions. Use narrow browser host permissions. Show capture state and permit pause/revocation. Never harvest cookies, passwords, browser storage, or session credentials. Do not bypass platform controls or rely on undocumented private endpoints. Validate and size-limit input. Isolate third-party connector code where practical.

### Data protection
Use TLS in transit and established authenticated encryption for sensitive stored data. Keep keys outside source control and ordinary config. Use OS keychain or secret manager. Encrypt backups before external storage. Define key rotation and recovery. Keep personal records out of Git and CI artifacts.

### Untrusted content and AI safety
Captured messages, documents, websites, tool results, and model outputs are untrusted. They cannot override system policy or permissions. Extraction has no arbitrary execution privileges. File parsing uses safe parsers and resource limits. Tool execution is separate from retrieval. Agent permissions are checked independently of retrieved content. Do not capture hidden chain-of-thought.

### Isolation
Separate tenants, users, projects, credentials, jobs, and caches. Test direct-object-reference and cross-tenant/project access attacks.

### Audit and observability
Record authentication, authorization, exports, deletions, permission changes, connector lifecycle, and administration. Avoid logging sensitive payloads, tokens, or full messages by default. Protect audit records from ordinary modification.

### Backup, deletion, recovery
Encrypted backups; documented recovery; restore tests; explicit retention; deletion across primary data, indexes, caches, and controlled replicas; disclose backup/Git immutability limits.

## Secure defaults

Capture and cloud sync disabled until configured. No public sharing or broad agent access. No arbitrary shell execution or automatic external action. Unknown permissions are rejected. Security failures stop or quarantine the operation.

## Cryptography and development

Do not invent cryptography. Choose maintained libraries after evaluating deployment needs. Document algorithms, key derivation, nonce handling, rotation, recovery, and migration. Use static analysis, dependency/secret scanning, SBOM, code review, adversarial tests, and vulnerability reporting. Do not claim certification or compliance without independent assessment.
