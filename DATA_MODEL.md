# Data Model

## Goals

Preserve original source information, normalise events, support knowledge extraction, and track provenance and access controls. The model must be versioned and portable.

## Core entities

User/Tenant; Project; Source; Connector; Session; Event; Attachment; Claim; Entity; Relationship; Decision; Task/Activity; Audit event; Retention policy.

## Illustrative event envelope

```json
{
  "schema_version": "1.0",
  "event_id": "stable-unique-id",
  "tenant_id": "tenant-reference",
  "user_id": "user-reference",
  "project_id": null,
  "source": {
    "provider": "provider-name",
    "application": "application-name",
    "interface": "browser",
    "model": null,
    "source_session_id": "source-session-reference"
  },
  "session": {"session_id": "synapse-session-id", "type": "conversation"},
  "event": {
    "type": "assistant_message",
    "source_event_id": null,
    "source_sequence": null,
    "occurred_at": "2026-01-01T00:00:00Z",
    "captured_at": "2026-01-01T00:00:02Z",
    "content": {"format": "text", "text": "Synthetic example"},
    "attachments": []
  },
  "capture": {
    "method": "official_export",
    "completeness": "complete",
    "connector_id": "connector-reference",
    "connector_version": "0.1.0"
  },
  "provenance": {"original_record_ref": "internal-object-reference"},
  "classification": {"sensitivity": "personal", "retention_policy_id": "default"}
}
```

This is illustrative, not final. Define required/optional fields, enums, validation, compatibility, and migration rules before implementation. Providers may not expose stable IDs or sequences.

## Event type examples

user_message, assistant_message, exposed_system_event, tool_call, tool_result, agent_handoff, task_started, task_completed, file_created, file_modified, command_executed, test_result, error, voice_transcript, attachment_added, import_record, capture_gap.

## Provenance and epistemic status

Each extracted claim should include source references, exact supporting span when possible, extraction method/model version, claim type (explicit statement, observed event, external source, model inference, hypothesis), evidence quality, first observed/last verified timestamps, temporal status, user review, and sensitivity. A generated summary is not a primary source.

## Identity and deduplication

Use stable internal IDs. Provider IDs are external references, not sole primary keys. Use source identity and stable IDs for idempotency when available. Where they are absent, use cautious documented deduplication and preserve review options. Do not merge merely similar messages without evidence.

## Temporal model

Keep occurrence time separate from ingestion time. Preserve timezone where available. Support late/out-of-order events. Do not overwrite history when a newer statement changes a value.

## Lifecycle

Define storage class, sensitivity, retention, export, deletion, backup, index removal, and audit treatment for every entity. Deletion must address indexes, derived records, attachments, caches, and backups. Keep sensitive values out of Git history.
