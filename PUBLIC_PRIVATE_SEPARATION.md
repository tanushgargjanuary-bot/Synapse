# Public and Private Separation

## Objective

Develop one reusable product while keeping the owner's personal knowledge and deployment data separate from public source code.

## Public product repository (planned)

Reusable source code, protocols/schemas, connector SDKs/integrations, tests and synthetic fixtures, docs, CI/release workflows, deployment templates, example configuration without real credentials.

## Private personal workspace/deployment

Owner-specific planning, deployment docs, private configuration references, operational notes, private integration mappings, and user automation definitions. Raw personal records, databases, exports, keys, and credentials belong in a separate controlled data store, not Git.

## Prohibited public data

Raw personal conversations; personal profiles/knowledge graph exports; private project discussions; keys/tokens/passwords/cookies; production DBs/backups; private attachments; sensitive logs/crash dumps; identifying test fixtures.

## Code sharing

Avoid a permanently divergent private fork. Public product owns reusable code. Private deployments consume versioned releases and keep configuration separate.

## Promotion checklist

Inspect file content and Git history; scan secrets/personal data; confirm reusable product scope; replace real data with synthetic fixtures; review dependencies/licence; verify build/tests; obtain owner approval. Do not change visibility or publish this private repository without explicit approval.

## Separation tests

Public build works without private files; public CI has no private credentials; private data is excluded from builds; logs redact sensitive values; examples are synthetic; export/sync requires explicit destination and permission.
