# Synapse Vision

**Status:** Target vision. This document describes intended outcomes, not implemented capabilities.

## North star

Synapse is provider-neutral, user-controlled infrastructure for preserving authorised AI interactions and selected digital knowledge, organising that information with evidence, and delivering relevant context to authorised applications and agents.

The goal is not only to back up chat histories. The goal is to prevent useful knowledge, decisions, project history, and observable work from becoming trapped in separate providers and tools.

## Product roles

1. **Interaction archive:** preserve source conversations and observable AI activity.
2. **Knowledge system:** organise evidence-backed information about projects, learning, interests, goals, decisions, research, resources, and history.
3. **Intelligence layer:** search, connect, reconcile, and explain information while showing its evidence and uncertainty.
4. **Memory interface:** deliver task-scoped context to authorised AI applications and agents.

## Intended experience

A user can work across multiple AI providers and tools. Synapse can import or capture supported records, preserve their original form, organise them, and retrieve relevant context later. A new agent can receive a limited context package without receiving unrestricted access to the user's entire history.

Users can inspect where a derived fact came from, correct it, mark it stale, or remove it. Synapse reports missing or unsupported source data instead of claiming complete coverage.

## Long-term source coverage

Potential sources include AI chat exports, provider APIs, browser and desktop applications, CLI and IDE agents, local model runtimes, MCP integrations, Git repositories and collaboration systems, voice transcripts, and user-selected files or notes.

Support depends on lawful access, provider interfaces, permissions, technical feasibility, and maintenance cost. Universal intent does not mean guaranteed universal capture.

## Design values

- User ownership and portability over provider lock-in.
- Original evidence over unsupported summaries.
- Explicit consent over covert collection.
- Local-first operation where practical.
- Least privilege and reversible actions.
- Modular components without premature distributed complexity.
- Honest reporting of coverage, uncertainty, and failure.

## Explicit non-goals

Synapse is not a way to bypass authentication, access controls, rate limits, or provider restrictions. It does not extract hidden chain-of-thought. It is not an unquestionable psychological profile. It is not a replacement for secure databases or backups. Personal records do not belong in Git.

## Delivery constraint

The vision is broad. Delivery must remain incremental. First prove safe, loss-aware ingestion and preservation. Add extraction and retrieval only after the underlying records can be trusted.
