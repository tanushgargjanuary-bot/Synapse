# Universal Import Architecture

**Status:** Proposed architecture. No importer, database, or ingestion pipeline is implemented yet.

## 1. Why import is a core engineering problem

Historical import is not a simple file upload. Provider exports differ in structure, identifiers, timestamps, message relationships, attachments, metadata, and completeness. Some exports omit data that users may expect. Formats can change.

Synapse must preserve what the source actually provides, transform it without losing important structure, and report what it could not import. It must not claim that an archive is complete unless the source provides enough evidence to support that claim.

## 2. Separate three concerns

1. **Historical ingestion:** process existing exports and user-selected files.
2. **Continuous capture:** receive future events from authorised connectors.
3. **Knowledge extraction:** derive claims, entities, projects, decisions, and relationships from preserved records.

These concerns share canonical models and storage. They must not be collapsed into one opaque process. A parsing failure must not destroy the original archive. An extraction failure must not make the source conversation unavailable.

## 3. Proposed pipeline

```text
User-selected archive / authorised source
                  |
          Source adapter
                  |
        Immutable raw archive
                  |
       Validation and inventory
                  |
      Parse and normalise records
                  |
      Canonical event/conversation model
                  |
       Integrity + deduplication
                  |
          Local data store
             /       \
      Search index   Knowledge extraction
             \       /
          Scoped retrieval
                  |
        User / API / MCP / agents
```

The same canonical ingestion boundary should accept records from historical importers and continuous-capture connectors.

## 4. Adapter model

Each source adapter owns source-specific parsing and mapping. It must not own a separate long-term database or create a provider-specific data silo.

An adapter should declare:

- Source and adapter identity.
- Supported archive versions and formats.
- Required user permissions and access method.
- Fields and record types it can extract.
- Fields it cannot extract or cannot verify.
- Stable source identifiers, if available.
- Attachment handling and size limits.
- Timestamp and ordering semantics.
- Parser version and compatibility range.
- Known limitations and test fixtures.

The adapter translates source records into canonical records while preserving source-specific metadata. Unknown fields should be retained in a controlled metadata area where safe and useful, not silently discarded.

## 5. Raw archive preservation

Keep the original user-provided archive unchanged in a controlled data store. Record a cryptographic hash, source label, import time, file inventory, and parser version.

Raw archives and attachments must not be committed to Git. They must not be copied to CI or public fixtures. The user must be able to configure retention and deletion.

Preservation supports reprocessing when parsers or extraction logic improve. It also gives the user a reference point when normalisation is disputed.

## 6. Canonical records

The canonical model should represent at least:

- Source and connector.
- Import job and archive.
- Conversation or session.
- Message or event.
- Parent/child relationships and branches where exposed.
- Author/role and content parts.
- Tool calls and tool results where exposed.
- Occurrence time and capture/import time.
- Attachments and external references.
- Source identifiers and provider metadata.
- Parser/schema versions.
- Provenance and completeness state.

Do not assume every provider has the same roles, message tree, tool model, or timestamp precision. Keep provider-specific data where the canonical model cannot represent it without loss.

## 7. Integrity and idempotency

Importing the same archive twice must not create duplicate logical records. Use stable source IDs when available. Where they are absent, use a documented fallback fingerprint and report lower deduplication confidence.

The pipeline must handle:

- Repeated archive import.
- Duplicate messages with different source IDs.
- Out-of-order records.
- Missing or invalid timestamps.
- Broken parent references.
- Edited or branched messages.
- Missing attachments.
- Unsupported content parts.
- Partial extraction and interrupted jobs.
- Parser errors and source format changes.
- Conflicting versions of the same conversation.

Do not silently discard ambiguous records. Preserve them, quarantine them, or report them for review according to an explicit policy.

## 8. Import job lifecycle

A job should expose states such as queued, inspecting, parsing, normalising, validating, completed, completed_with_warnings, failed, and cancelled.

It should support checkpoints and safe retry. A retry must not duplicate records. Errors must identify the source item and stage without leaking sensitive content into ordinary logs.

## 9. Coverage and reconciliation

Each import must produce a report with, where measurable:

- Archives and files discovered.
- Conversations, messages, and events discovered.
- Records imported.
- Attachments discovered and imported.
- Duplicates detected.
- Unsupported record types.
- Parse and validation failures.
- Missing or broken references.
- Records quarantined for review.
- Completeness limitations reported by the source.
- Parser and schema versions used.

Do not show 100% coverage when the source format does not expose a reliable total or completeness signal. Distinguish unknown from zero.

## 10. Storage direction

Keep source archives, structured records, indexes, and derived knowledge logically separate. A local relational database is a reasonable initial target for a single-user deployment. SQLite is a candidate, not a final decision. Evaluate PostgreSQL only when concurrency, server deployment, or multi-user requirements justify it.

Git stores source code, schemas, migrations, documentation, and synthetic test fixtures. Git is not the conversation database or archive store.

## 11. Knowledge extraction is downstream

Extraction may identify projects, decisions, tasks, entities, preferences, and learning records. Every derived item must retain links to source messages and evidence spans where practical.

The extractor must distinguish:
- A question from a belief.
- A possibility from a commitment.
- A plan from a completed action.
- A model suggestion from a user decision.
- A reported fact from a verified fact.
- A stale claim from a current claim.

Extraction errors must not alter the original source record. User review and correction must be possible.

## 12. Continuous capture convergence

Historical import and continuous capture should converge on the same canonical event model and validation path. They differ in delivery mechanics:

- Imports are usually batch-oriented and may contain large archives.
- Capture is often incremental, streaming, interruptible, and permission-sensitive.

Both need provenance, idempotency, validation, completeness reporting, and reconciliation.

## 13. First proposed vertical slice

Do not begin with a universal connector framework. First validate one real export format and build a narrow local importer.

Proposed slice:

1. Inspect a sanitised sample of one official export format.
2. Document its actual structure and limitations.
3. Define the minimum canonical conversation/message schema.
4. Build a local CLI importer for that format.
5. Preserve the original archive unchanged.
6. Parse conversations and messages without losing ordering or exposed relationships.
7. Report unsupported records and missing attachments.
8. Make repeated imports idempotent.
9. Add synthetic fixtures and adversarial tests.
10. Verify export and integrity checks.

Do not commit a real personal export. Do not invent the export schema from memory. The user should run the importer locally against their own archive.

## 14. Open decisions for later

- Which export format is the first supported source?
- What is the exact canonical event and content-part schema?
- Which archive storage and database are selected?
- What are retention and deletion semantics for raw archives and derived records?
- How are conflicting imports reconciled?
- Which attachment types are supported in the first slice?
- Which source identifiers can be trusted for deduplication?
- What does a user-visible completeness score mean?
- Which local encryption and key-management design fits the target deployment?

Resolve these decisions with evidence before implementation.
