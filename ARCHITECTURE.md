# Architecture

**Status:** Target architecture, not implemented software.

## Rules

Modular monolith first; local-first default; provider-specific logic in adapters; versioned canonical events; original records linked to normalised records; portable data/export formats; security at every trust boundary; integrations cannot access arbitrary data by default.

## Layers

1. Source systems and user-selected data.
2. Connectors: browser, desktop, CLI, IDE, APIs, import, MCP, webhooks.
3. Capture/event processing: consent, auth, validation, normalisation, idempotency, ordering, retry, dead-letter handling.
4. Core data: identity, users, projects, sources, sessions, events, attachments, provenance, retention, encryption, audit, migrations.
5. Knowledge: extraction, claims, entities, decisions, relationships, temporal validity, review.
6. Retrieval: full-text, optional vector search, filters, ranking, source links, graph traversal.
7. Access: dashboard, API, MCP, CLI, SDKs, agent interfaces.
8. Operations: backup, restore, export, deletion, migrations, health, jobs, optional sync.

## Flow

User enables connector → connector declares permissions → authorised event captured → event validated with source metadata → idempotent storage → optional evidence-linked extraction → authorised retrieval → user/agent access → audit.

## Storage direction

Start with a local relational database and repository abstraction. SQLite is a reasonable first single-user choice. Evaluate PostgreSQL when concurrency or server needs justify it. Use database full-text search first; vector search is optional and replaceable. Graph relationships can start as relational tables. Git stores code, docs, schemas, migrations, and selected human-readable exports; it is not the primary event database or location for sensitive archives.

## Module boundaries

capture; events; identity; policy; storage; knowledge; projects; search; gateway; automation; audit; backup.

## Deployment profiles

Personal local; personal user-managed server; multi-user server with authenticated accounts, tenant isolation, per-user connector credentials, scoped jobs, quotas, and audited administration. Do not implement multi-tenant deployment before defining and testing tenant boundaries.

## Resilience

Idempotent ingestion, observable/retryable failures, resumable sync, separate source and ingestion timestamps, clock drift and out-of-order handling, versioned migrations with backups, tested restore.
