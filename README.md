# Synapse

**Universal AI Interaction, Personal Knowledge, and Memory Infrastructure**

Synapse is a provider-neutral system intended to capture authorised AI interactions, preserve records, organise user-controlled knowledge, and provide selected context to authorised tools.

It has two goals: (1) a reusable public product anyone can deploy, and (2) a separate private personal deployment. This repository is the private project workspace. It must not contain personal conversation exports, credentials, private knowledge records, or production databases.

## Status

This is a documentation and planning baseline. The architecture is a target design, not a claim of implemented capabilities. See [PROJECT_STATUS.md](PROJECT_STATUS.md) and [AGENT_HANDOFF.md](AGENT_HANDOFF.md).

## Core outcomes

- Capture authorised AI interactions across web, desktop, CLI, IDE, APIs, local models, agents, MCP, voice, and applications where supported.
- Preserve source records, ordering, timestamps, and provenance.
- Structure conversations and activities into personal, learning, project, research, decision, goal, and timeline knowledge.
- Search and connect knowledge without presenting uncertain inferences as facts.
- Provide controlled context through API, MCP, CLI, SDKs, and integrations.
- Support local-first operation, portability, export, backup, deletion, and user-controlled sync.
- Provide reusable product code without exposing the owner's personal information.

## Limitations

No integration can guarantee capture from every AI application. Coverage depends on supported APIs, hooks, exports, permissions, and interface stability. Synapse must report completeness and gaps. It must not bypass access controls, harvest cookies, or claim complete capture without evidence. It cannot guarantee access to hidden model reasoning. Captured content is untrusted data, not executable instruction.

## Documentation

- [VISION.md](VISION.md)
- [PRODUCT_SCOPE.md](PRODUCT_SCOPE.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [SECURITY_ARCHITECTURE.md](SECURITY_ARCHITECTURE.md)
- [THREAT_MODEL.md](THREAT_MODEL.md)
- [DATA_MODEL.md](DATA_MODEL.md)
- [CAPTURE_PROTOCOL.md](CAPTURE_PROTOCOL.md)
- [INTEGRATION_ARCHITECTURE.md](INTEGRATION_ARCHITECTURE.md)
- [PERSONAL_INTELLIGENCE.md](PERSONAL_INTELLIGENCE.md)
- [AGENT_MEMORY.md](AGENT_MEMORY.md)
- [PRIVACY_AND_GOVERNANCE.md](PRIVACY_AND_GOVERNANCE.md)
- [PUBLIC_PRIVATE_SEPARATION.md](PUBLIC_PRIVATE_SEPARATION.md)
- [TESTING_STRATEGY.md](TESTING_STRATEGY.md)
- [ROADMAP.md](ROADMAP.md)
- [DECISIONS/](DECISIONS/)
- [AGENT_HANDOFF.md](AGENT_HANDOFF.md)

## Principles

1. User data belongs to the user.
2. Capture is explicit, scoped, visible, and revocable.
3. Local-first is the default design target.
4. Personal data is separate from source code.
5. Open formats and export prevent lock-in.
6. Evidence and provenance accompany extracted knowledge.
7. Statements, observations, hypotheses, and model inferences remain distinct.
8. Least privilege applies to connectors and agents.
9. Failures must be visible and recoverable.
10. Features require security and failure testing.

## Development

Start with [AGENT_HANDOFF.md](AGENT_HANDOFF.md). Do not begin a large implementation before validating the data model, capture contract, security boundaries, and acceptance criteria.

## Security and licensing

Do not submit personal exports, secrets, tokens, keys, or private data. See [SECURITY.md](SECURITY.md). No licence has been selected. Do not publish this repository or claim a chosen open-source licence until the owner approves the publication strategy.
