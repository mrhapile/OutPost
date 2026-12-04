# Security, privacy and external-contact boundaries

Status: design requirements; jurisdiction-specific obligations and retention are open O09. Do not claim legal compliance from this document alone.

## Trust boundaries

Public feeds, sites, AI output and inbound Gmail are untrusted. Sanitize markup, reject unsafe URL schemes, limit lengths, parse into typed fields and present them to fixed prompts as quoted data. Never execute model-supplied URLs, shell commands or instructions automatically. AI nodes cannot approve, send, change spending cap or edit audit history.

Workers receive task-specific capability sets and immutable input packets. No worker can call another worker, choose arbitrary tools, modify the run graph, write workflow state directly, access OAuth/Gmail send credentials, or alter suppression/approval records. The code-owned orchestrator validates each output before storing it and controls retries and state transitions. See the canonical worker contract in `15-api-and-job-contracts.md`.

## Access and secrets

Owner UI requires an authenticated session and per-owner database row policies. The research report proposes forwarding a short-lived owner JWT from the authenticated Next.js server to the internal manual runner so Supabase RLS evaluates the owner context; a restricted runner database role is a separate proposal for future scheduled execution. Validate either pattern against the actual local Supabase policies before choosing it. A shared role that can set an `owner_id` session variable is not, by itself, a security boundary against a compromised runner. The browser and model workers must never receive a service-role key. Gmail read scopes remain Phase 2; request compose/send only for an explicit sending activation after safety tests and owner authorization. Calendar free/busy and event creation are separate permissions. Store tokens in hosted secret settings and local keychain; redact emails/headers in routine logs and rotate keys on schedule or incident. Least privilege applies to source access, database, CI and deployments.

## Personal data and opt-out

Store only needed profile facts, contact evidence and thread metadata. Limit AI prompt disclosures to the facts for one draft. Blocklist/suppression is checked at discovery and immediately before delivery. A do-not-contact request blocks future outreach; retain a minimal suppression key needed to prevent recontact while designing deletion/export. Define retention period, access log, consent/legitimate basis, user export/deletion process, provider data terms and applicable jurisdiction before Phase 2. Do not expose a contact's private email in public UI or reports.

## Threat cases and checks

Injection in a job post must not override rules. Forged approval ID, changed recipient, stale session, cross-owner row access, concurrent send, leaked OAuth token, bounce, opt-out, stale facts, and provider compromise must fail closed or halt affected path. Audit records inputs by hash and minimal metadata; sensitive raw data goes in access-controlled tables. Source: Goals §3; System Design §§4,10; MVP §5.
