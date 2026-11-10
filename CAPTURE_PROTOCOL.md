# Synapse Capture Protocol (SCP)

## Purpose

SCP is the proposed versioned connector-to-ingestion contract. It allows source adapters to report authorised events without coupling core logic to provider-specific formats.

## Principles

Versioned; provider-neutral while preserving source metadata; explicit source/connector identity; explicit permission and capture method; idempotent when stable IDs exist; supports partial capture; preserves source ordering where exposed; schema validation and size limits; payload text is never instruction to Synapse; secrets are excluded/redacted.

## Event categories

Conversation messages; tool calls/results; agent lifecycle; task/workflow activity; file/code activity; tests/builds; errors/recovery; voice transcripts; attachments/references; capture gaps and connector health.

## Envelope concepts

Schema version; event/idempotency identity; tenant/user/project scope; provider/application/interface; source session; event type/content; occurrence and capture times; connector identity/version; method/completeness; provenance/original reference; classification and retention policy. See [DATA_MODEL.md](DATA_MODEL.md).

## Delivery semantics

Define acknowledgement, retry, idempotency window, duplicate response, ordering, and dead-letter behaviour. Do not claim exactly-once delivery across arbitrary sources. Prefer at-least-once plus idempotent processing. Where stable IDs are unavailable, report deduplication quality and provide reconciliation.

## Streaming

Distinguish partial, final, amended, and deleted states only where the source exposes them. Store completed messages as stable records. Do not create a Git commit per token. Model partial streams with explicit completion and retention semantics if needed.

## Completeness

complete, partial, gap_detected, unsupported, paused, failed, unknown. Show status to the user and retain it in records.

## Security

Authenticate connector-to-service communication. Authorise scope server-side. Use revocable connector credentials. Validate schemas and sizes. Reject unknown privilege requests. Treat text and attachments as untrusted. Payloads cannot choose permissions or destination.
