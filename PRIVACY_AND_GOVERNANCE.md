# Privacy and Data Governance

## Ownership

Users control their data. Provide understandable controls for collection, access, retention, export, correction, and deletion.

## Consent

Capture is opt-in and source-specific. Explain what is collected and why. Show active/paused/partial/failing state. Support immediate pause and revocation. Capture only permitted content. Do not bypass controls. Respect other participants' privacy and applicable consent requirements.

## Minimisation and classification

Do not collect fields/files without purpose. Configure attachments and tool logs independently. Redact likely credentials. Suggested handling classes: Public, Personal, Confidential, Sensitive, Restricted secret. Classification is not a legal conclusion.

## Retention

Support per-source/project/data-class retention. Distinguish source records, derived records, indexes, caches, audit records, and backups. Explain deletion timing and limitations including immutable external backups.

## Export and deletion

Provide documented machine-readable and human-readable export with IDs, timestamps, provenance, attachments/references, and relationships. Allow selective export without GitHub. Deletion propagates to derived knowledge, indexes, caches, and controlled replicas. Disclose limits.

## Multi-user use

Support account and tenant boundaries, connector credentials, project scopes, policies, and audit. Do not assume an organisation administrator should read all personal content. Define transparent admin access.

## Third parties

Cloud extraction, vector services, telemetry, and external backup are optional and disclosed. Do not send personal data to external services without configuration and consent. Provide local-only mode.

## Public repositories and issues

Never put real conversation exports, personal profiles, tokens, private attachments, or sensitive logs in public issues, fixtures, tests, or CI. Use synthetic data.

## Legal posture

Design for responsible use, but do not claim universal legal compliance. Users must obtain required permissions and comply with applicable laws, provider terms, and organisational rules.
