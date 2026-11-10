# Integration Architecture

## Goal

Support many AI systems without coupling the core to one provider.

## Source categories

| Source | Preferred method | Limitation |
|---|---|---|
| AI websites | Official export/API; permitted browser extension | DOM can change; capture may be partial |
| Desktop apps | Documented API, local export, supported extension | Some expose no capture interface |
| CLI agents | Opt-in hooks/logs/wrappers | Logs may omit events |
| Coding agents | Supported lifecycle hooks/tool events | Hidden reasoning is unavailable |
| IDE assistants | Official extension/API surface | Scope varies |
| Provider APIs | SDK middleware/API adapter | Only traffic routed through adapter is visible |
| Local models | Runtime API/logs | Metadata varies |
| MCP systems | Explicit MCP client/server integration | Payloads need limits and redaction |
| Voice AI | Authorised transcripts and metadata | Audio requires explicit consent |
| Automation tools | Webhooks/workflow events | Logs may contain secrets |
| AI-enabled apps | Official APIs and authorised exports | Scope is application-specific |

## Connector lifecycle

Discover/configure; explain data and permissions; obtain consent; authenticate; validate capabilities/protocol; capture/normalise; send to local ingestion; report health/completeness/gaps; support pause, revocation, credential removal, and data cleanup.

## Connector contract

Unique ID/version; supported app/platform versions; event types; permissions; authentication; fields collected; transmission/destination; limitations; health; backfill/import; pause/shutdown; revocation/cleanup.

## Extension security

Community connectors are untrusted code. Use process isolation, narrow capabilities, verified packages where practical, compatibility checks, quotas, and explicit installation approval. Do not give plugins unrestricted database or filesystem access.

## Coverage registry

Maintain supported, experimental, partial, import-only, unsupported, and deprecated states. Coverage statements must be based on tested behaviour and connector version.
