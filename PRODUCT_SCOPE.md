# Product Scope

**Status:** Planning baseline. No product capability in this document is implemented unless the project status says otherwise.

## Product definition

Synapse is a provider-neutral system that ingests authorised interactions and selected digital records, preserves source evidence, organises useful knowledge, and exposes controlled retrieval to users and compatible agents.

The product has three connected work areas:

1. **Ingestion and preservation** — import historical records and capture future activity.
2. **Knowledge organisation** — extract, classify, connect, review, and maintain derived information.
3. **Retrieval and interfaces** — search records and provide scoped context through user and agent interfaces.

## In-scope capability areas

### 1. Historical ingestion

- User-selected exports and archives.
- Provider-specific import adapters.
- Generic supported formats such as JSON, Markdown, HTML, CSV, and text.
- Attachments and linked assets where the source archive contains them.
- Validation, normalisation, deduplication, reconciliation, and import reports.
- Re-import without creating duplicate records.

### 2. Continuous capture

- Official APIs and webhooks.
- Opt-in browser extensions and documented desktop interfaces.
- CLI and coding-agent hooks.
- IDE integration APIs.
- Local model runtime logs or APIs.
- MCP integrations and supported automation interfaces.
- Visible capture state, permission scope, pause, revocation, retry, and health reporting.

Browser interface automation is a fallback where appropriate. It must not be the only foundation for the product.

### 3. Knowledge organisation

- Conversations, messages, sessions, and source metadata.
- Projects, goals, tasks, decisions, requirements, and rationale.
- Learning topics, resources, progress, and open questions.
- Research findings and source references.
- User-stated preferences and profile facts, with suitable sensitivity controls.
- Observable agent actions and outcomes.
- Relationships, timelines, conflicts, currentness, and confidence.

Derived knowledge must link to supporting source records. Explicit statements, observed events, interpretations, and hypotheses must remain distinct.

### 4. Search and retrieval

- Full-text search and structured filters.
- Source-linked conversation and activity retrieval.
- Project and topic context.
- Optional semantic and graph retrieval after baseline correctness is proven.
- Task-scoped context packages for agents.
- Permission checks before data is returned.

### 5. Interfaces and integrations

Potential interfaces include a local application, CLI, API, MCP server, SDKs, browser/desktop extensions, and agent hooks. These are planned interfaces, not existing features.

### 6. Operations and user control

- Local-first storage.
- Export and portability.
- Backup and tested restore.
- Retention and deletion controls.
- Connector health and import coverage reports.
- Optional sync only after local data integrity and security are established.

## Data-source categories

| Category | Examples | Ingestion approach |
|---|---|---|
| AI conversations | ChatGPT, Gemini, Claude, Perplexity, other providers | Official export/API or user-supplied archive |
| Local AI | Ollama and other runtimes | Supported runtime API or local logs |
| Coding activity | Coding agents, IDEs, CLI tools | Opt-in hooks, exposed logs, Git metadata |
| Repositories | GitHub and other Git hosts | Authorised APIs and repository data |
| Documents | PDF, DOCX, Markdown, text, CSV, JSON | User-selected file import |
| Research | Papers, websites, bookmarks | User-selected sources and permitted APIs |
| Voice | Transcripts and supported recordings | Explicit user import or supported integration |

A source name in this table does not imply an existing connector or guaranteed access.

## Out of scope for the initial release

- Guaranteed capture from every AI service.
- Covert monitoring or background collection without clear consent.
- Authentication bypass, cookie harvesting, or undocumented access methods.
- Hidden chain-of-thought extraction.
- Automatic execution of instructions found in imported content.
- Unrestricted agent access to the personal data store.
- Multi-tenant cloud infrastructure before isolation requirements are designed and tested.
- Complex microservices, distributed queues, or mandatory cloud hosting without measured need.
- Storing personal exports, production databases, credentials, or private attachments in Git.

## Product quality requirements

Every ingestion path must define supported formats, required permissions, provenance, failure handling, duplicate behaviour, completeness reporting, resource limits, and deletion implications. Every retrieval path must enforce access policy and preserve source references.

The product must distinguish planned, experimental, partial, supported, and unsupported capabilities. Marketing and documentation must not overstate coverage or security.

## Scope control

The broad vision is not a commitment to build every connector at once. Prioritise the shared ingestion and preservation core. Add sources through adapters only after the core contract and test strategy are stable.
