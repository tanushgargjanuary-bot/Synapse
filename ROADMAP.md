# Roadmap

**Status:** Planning roadmap. No phase is complete unless implementation evidence and acceptance results are recorded in `PROJECT_STATUS.md`.

## Current state — paused

The repository contains product documentation only. The project is paused at the architecture and scope definition stage. No implementation work is authorised by this roadmap until the owner resumes the project.

## Phase 0 — Requirements and architecture validation

- Confirm product boundaries and source categories.
- Validate the historical import, continuous capture, and knowledge extraction separation.
- Review security, privacy, consent, retention, export, and deletion requirements.
- Define canonical identities, provenance, and completeness semantics.
- Record unresolved decisions and explicit exclusions.

**Exit evidence:** reviewed architecture, decision records, threat model, and measurable acceptance criteria.

## Phase 1 — Canonical data and local storage design

- Define versioned source, archive, import-job, conversation, message, event, attachment, and provenance records.
- Define schema evolution and migration policy.
- Define idempotency keys and fallback fingerprints.
- Define raw archive retention and deletion behaviour.
- Select a local storage design based on tested requirements.

**Exit evidence:** schema specification, migration design, synthetic fixtures, integrity rules, and reviewed storage decision.

## Phase 2 — Universal ingestion foundation

- Define the adapter interface.
- Define validation and normalisation boundaries.
- Define job lifecycle, checkpoints, retry, cancellation, and error reporting.
- Define deduplication and reconciliation.
- Define import coverage reporting.

**Exit evidence:** contract tests and a reference adapter design.

## Phase 3 — First historical importer

- Select one official export format after inspecting a sanitised real sample.
- Implement a local CLI importer.
- Preserve the original archive.
- Import conversations, messages, metadata, and supported attachments.
- Report unsupported and missing data.
- Verify repeat-import idempotency and integrity.

**Exit evidence:** synthetic test suite, documented limitations, reproducible import report, and verified local test results.

## Phase 4 — Additional import adapters

- Add other provider exports based on demand and format evidence.
- Add generic JSON, Markdown, HTML, text, and selected document formats.
- Add attachment processing with resource limits and safe parsers.
- Maintain adapter compatibility tests.

**Exit evidence:** each adapter has fixtures, compatibility notes, coverage reporting, and failure tests.

## Phase 5 — Continuous capture

- Add opt-in connectors for sources with supported interfaces.
- Add connector permissions, health, pause, revocation, retries, and reconciliation.
- Route events through the same canonical validation and storage path.

**Exit evidence:** tested connector lifecycle, revocation, missing-event detection, and safe recovery.

## Phase 6 — Knowledge extraction

- Extract claims, entities, projects, decisions, tasks, and relationships.
- Preserve evidence links and epistemic status.
- Add review, correction, staleness, and contradiction handling.

**Exit evidence:** evidence-linked extraction tests, false-positive controls, and user correction workflow.

## Phase 7 — Search and project intelligence

- Add full-text search, filters, and source navigation.
- Build project timelines and decision-to-work links.
- Add optional semantic or graph retrieval only when justified.

**Exit evidence:** relevance tests, access-control tests, source traceability, and performance baselines.

## Phase 8 — User and agent interfaces

- Add a local user interface.
- Add scoped API and MCP access.
- Add CLI and SDKs where justified.
- Keep agent read, proposed write, approved write, export, delete, and admin permissions separate.

**Exit evidence:** end-to-end authorisation tests, audit evidence, and user-controlled permission flows.

## Phase 9 — Operations and broader ecosystem

- Add encrypted backup and tested restore.
- Add optional sync and multi-device support.
- Consider multi-user deployment only after tenant isolation is designed and tested.
- Add further source categories and integrations.

**Exit evidence:** recovery drills, isolation tests, operational documentation, and support commitments.

## Priority rules

1. Data integrity before connector count.
2. Security and consent before convenience.
3. Provenance before generated summaries.
4. Export and recovery before lock-in.
5. One tested vertical slice before broad framework work.
6. Avoid premature microservices and infrastructure.
7. Never mark a phase complete based only on documentation or code presence.

## Pause and resume

When work pauses, update `PROJECT_STATUS.md` with the exact state, decisions, unresolved questions, and next action. On resume, inspect the repository and validate the recorded state before changing code.
