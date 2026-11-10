# ADR 0001: Product and Personal Deployment Separation

- **Status:** Proposed baseline
- **Date:** 2026-11-10

## Context

Synapse serves both as a private personal knowledge infrastructure and a reusable product. Mixing personal data and public source creates disclosure and maintenance risks.

## Decision

Maintain separate public product source and private deployment configuration. Keep raw personal data, databases, credentials, keys, and exports outside Git. Public product must be independently deployable and must not require the owner's private repository.

## Consequences

Versioned releases; deployment-specific configuration; synthetic public fixtures; review files and Git history before public promotion; GitHub is not the primary personal data store.
