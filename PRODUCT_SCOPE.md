# Product Scope

## Definition

A modular, provider-independent platform for capturing authorised AI interactions and selected digital activity, structuring user-controlled knowledge, and making relevant context available to users and authorised tools.

## Users

Individuals using multiple AI products; developers using coding agents, CLIs, IDE assistants, and local models; researchers/students; project teams; and organisations deploying controlled multi-user systems.

## Functional pillars

1. **Universal capture:** conversations, messages, attachments, tool events, agent actions, and supported execution records from permitted sources.
2. **Preservation:** source records, order, timestamps, identities, attachments/references, provenance, completeness, idempotent ingestion, reconciliation, backup, restore, export.
3. **Personal knowledge:** education, learning, skills, interests, preferences, projects, career, business, goals, decisions, research, resources, activities, problems, relationships, history.
4. **Project intelligence:** objectives, requirements, architecture, decisions, code references, issues, milestones, tests, activity, status, dependencies, open questions.
5. **Knowledge graph:** evidence-backed relationships, provenance, temporal validity, sensitivity, user correction.
6. **Search and retrieval:** full-text, filters, optional semantic retrieval, relationship-aware retrieval, source links.
7. **AI memory gateway:** scoped retrieval and approved writes through API, MCP, CLI, SDKs, and hooks.
8. **Intelligence assistant:** evidence-based answers, comparisons, contradictions, briefings, proposed updates.
9. **Knowledge integrity:** duplicates, stale data, contradictions, missing provenance, incomplete capture, broken references; propose changes, never silently rewrite history.
10. **Automation:** user-defined rules, schedules, triggers, workflows; approval for high-impact or external actions.
11. **Administration:** capture status, permissions, health, audit, retention, export, deletion, backup/restore.
12. **Extensibility:** versioned connector interface, schemas/migrations, plugin boundaries, compatibility checks, synthetic examples.

## Source categories

AI websites; desktop AI apps; CLI and coding agents; IDE assistants; provider APIs/SDKs; local model runtimes; MCP systems; voice AI; AI-enabled applications; automation tools; other user-authorised sources. Every source declares actual capture mechanisms and limitations. Unsupported sources remain labelled unsupported.

## Non-functional requirements

Privacy-preserving defaults; local-first core; portable formats; reliable and idempotent ingestion; secure authentication/authorisation; project/tenant isolation; encryption for sensitive data; safe observability; accessibility; maintainability; upgrade safety; testability.

## Explicit boundaries

No covert or unauthorised capture; no cookie/session harvesting; no bypass of controls, rate limits, or provider terms; no hidden chain-of-thought extraction; no assumption all platforms expose the same data; no execution of captured instructions; no automatic publishing of personal data; no default cross-user/project access; no unsupported claims of legal compliance or perfect security.

## Future scope

Broader digital sources, personal analytics, learning progress, cross-model comparison, team deployments, multi-device sync, community connectors, advanced timelines and idea evolution. These must follow a reliable core.
