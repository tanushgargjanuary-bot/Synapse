# Roadmap

**Status:** Target roadmap. A phase is complete only with repository evidence and test results.

## Generation 0 — Foundation

### Phase 0: Requirements validation
Resolve product boundaries and actors; refine threat model; define consent, privacy, deletion, and export; decide licence/publication model before public release; define first slice and acceptance criteria.

### Phase 1: Canonical data and storage
Define versioned event schema, user/project/source/session identities, provenance and epistemic status, local DB/migrations, idempotency/retry, and integrity tests.

## Generation 1 — Capture

### Phase 2: Capture protocol and ingestion
Versioned SCP; connector auth/policy; validation/size limits; idempotent ingestion; retry/checkpoints/dead-letter; completeness and health reporting.

### Phase 3: First source vertical slice
Select one source with a supported safe method; implement one connector; capture a test conversation; preserve order/provenance; test duplicates, gaps, interruption, revocation, export.

### Phase 4: Import and reconciliation
User-initiated imports; export parsers; reconciliation; duplicate and mismatch reporting.

### Phase 5: Connector SDK/ecosystem
CLI/agent hooks; browser/desktop/IDE; provider APIs/local models; MCP adapters; community connector policy and compatibility tests.

## Generation 2 — Knowledge

### Phase 6: Extraction/classification
Claims, entities, project mapping, decisions/tasks, explicit vs inferred, user review/correction.

### Phase 7: Project intelligence
Project history, requirements, architecture, decision-to-implementation links, issues, commits, tests, milestones, open questions.

### Phase 8: Personal intelligence graph
Personal knowledge domains, evidence-backed relationships, temporal validity, contradiction/stale detection.

### Phase 9: Search/retrieval
Full-text, filters, source links, optional semantic and graph retrieval, authorization before results return.

## Generation 3 — User and agent interfaces

### Phase 10: Dashboard
Capture controls, source health, search, knowledge review, project views, export/privacy controls.

### Phase 11: Agent memory gateway
REST, MCP, CLI, SDKs, scoped context, agent audit and capability permissions.

### Phase 12: Intelligence assistant
Evidence-based answers, project briefings, cross-model comparison, contradiction and knowledge-gap analysis.

## Generation 4 — Operations and ecosystem

### Phase 13: Integrity and automation
Duplicate/stale/conflict detection; human-approved updates; user triggers; safe workflow execution.

### Phase 14: Backup/sync/multi-device
Encrypted backup, restore, disaster recovery, conflict resolution, optional sync.

### Phase 15: Multi-user deployment
Tenant isolation, per-user credentials, policy administration, quotas, audit, adversarial tests.

### Phase 16: Broader digital knowledge
User-selected files, notes, bookmarks, research, repositories, more integrations, timeline and analytics.

## Prioritisation

Build a reliable end-to-end slice before adding connectors. Data integrity, security boundaries, export, and recovery take priority over breadth. Do not introduce complex infrastructure without measured need.

## Exit criteria

Each phase defines scope/exclusions, deliverables, security review, automated/manual acceptance tests, migration/rollback impact, docs updates, and evidence of completion.
