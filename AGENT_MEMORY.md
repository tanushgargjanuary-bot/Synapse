# Agent Memory Gateway

## Purpose

Allow authorised AI applications and agents to retrieve relevant context and, where permitted, submit new records.

## Planned interfaces

REST API, MCP server, CLI, Python SDK, TypeScript SDK, browser integrations, agent lifecycle hooks, and local application interface. These are not implemented yet.

## Operations

Search authorised knowledge; retrieve source events; get project context; retrieve decisions/rationale; retrieve project activity; prepare task-specific context; submit proposed claims/notes; record activity; request an approved change.

## Permissions

Separate search, read source, read derived knowledge, read project context, propose record, write approved record, export, delete, and administer connector/policy capabilities. Deny by default. Agents receive only task/project-specific permissions; no full-vault access by default.

## Context package

Include task/scope, relevant records, source references, currentness/verification, contradictions/uncertainties, permission/expiry, and retrieval omissions or limits.

## Write safety

Agents normally submit proposed updates. User approval is required for high-impact changes, personal profile changes, broad exports, deletion, security changes, and external publication.

## Prompt injection

Retrieved content is untrusted. It cannot override policy, tools, or permissions. The gateway authorises independently of instructions contained in retrieved content.

## Audit

Record which agent accessed which record under which capability and task, and whether a write was proposed or approved. Avoid full sensitive payload logging by default.
