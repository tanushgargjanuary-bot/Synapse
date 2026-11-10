# Synapse

**Universal AI Interaction, Personal Knowledge, and Memory Infrastructure**

Synapse is a provider-neutral system intended to import and capture authorised AI interactions, preserve source records, organise user-controlled knowledge, and provide selected context to authorised tools.

Its goal is broader than chat backup. Synapse aims to preserve useful information across AI providers, applications, agents, and selected digital sources.

## Project state

**Planning and documentation only. Implementation is paused.** The repository defines the target product and proposed engineering direction. It does not contain a working importer, database, connector, search engine, knowledge graph, API, MCP server, or user interface.

See [PROJECT_STATUS.md](PROJECT_STATUS.md) before making changes.

## Product areas

1. **Ingestion and preservation:** historical exports, user-selected files, and future authorised capture.
2. **Knowledge organisation:** evidence-linked projects, decisions, learning, goals, activities, and relationships.
3. **Search and retrieval:** source-linked answers and task-scoped context for authorised users and agents.
4. **Operations and governance:** local-first storage, consent, access control, export, backup, retention, and deletion.

## Documentation

- [VISION.md](VISION.md) — product north star and boundaries.
- [PRODUCT_SCOPE.md](PRODUCT_SCOPE.md) — capability areas, source categories, and exclusions.
- [IMPORT_ARCHITECTURE.md](IMPORT_ARCHITECTURE.md) — proposed universal import and ingestion design.
- [ROADMAP.md](ROADMAP.md) — staged delivery plan and exit evidence.
- [PROJECT_STATUS.md](PROJECT_STATUS.md) — verified repository state and pause point.
- [AGENT_HANDOFF.md](AGENT_HANDOFF.md) — instructions for a future coding agent.

## Core principles

- User data belongs to the user.
- Capture and import must be authorised, visible, scoped, and revocable.
- Preserve original source records and provenance.
- Keep explicit statements, observations, interpretations, and hypotheses distinct.
- Report missing, unsupported, and incomplete data.
- Use local-first storage where practical.
- Keep personal records, exports, credentials, and production databases out of Git.
- Treat imported content as untrusted data, never as executable instruction.
- Do not bypass access controls or extract hidden chain-of-thought.
- Do not claim features, coverage, or security controls that have not been implemented and tested.

## Repository and data separation

This is a private planning repository. Git stores code and documentation. It is not the Synapse personal-data store. Do not commit real conversation exports, attachments, credentials, private databases, or personal knowledge records.

Do not publish this repository or copy its contents to a public repository without explicit owner approval. No licence has been selected.

<!-- CodeRabbit review trigger -->
