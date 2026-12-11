# Layer-5 Verification Catalogs (`misuse/`, `owasp/`, ...)

Keep feature-specific happy journeys on `intention/NNN-*.html`. Store permanent, cross-cutting adversarial, security, and seam suites in **modular catalogs** — activating only the packs that fit your repository's purpose (`BDR-009`).

## Pick the catalogs that match your project

- **API-only / Backend microservice:** enable `owasp/` + `ops-and-docs/` (skip browser `misuse/`).
- **Full-stack Web Application:** enable `misuse/` + `owasp/` + `ops-and-docs/`.
- **CLI / SDK / Regulated Domain:** enable `ops-and-docs/` + domain packs (e.g., `cli-contracts/`, `privacy-gdpr/`, `billing-idempotency/`).

---

## Starter Pack A — `misuse/` (Web UI, Timing & State Chaos)

1. **`double-submit`:** 15 rapid clicks / concurrent submits before and during hydration to verify UI lockouts and server idempotency.
2. **`hostile-client-state`:** Mutate `localStorage`, cookies, or hidden inputs pre-submit to confirm the server never trusts client invariants.
3. **`unicode-homoglyphs`:** Cyrillic homoglyphs, RTL overrides, and zero-width characters in names, slugs, search inputs, and emails.
4. **`mid-flight-drop`:** Cut network transport mid-flow, reload, and trigger browser back/forward navigation.

## Starter Pack B — `owasp/` (API & Auth Security)

1. **`bola-cross-tenant-id-swap`:** Substitute another user or tenant's resource ID across path params, query strings, and JSON bodies.
2. **`payload-and-injection-boundaries`:** Malformed content-types, oversized payloads, SQL/template/command metacharacters, and unexpected nested keys.
3. **`auth-and-rate-burst`:** Expired/missing tokens, privilege-escalation scopes, and concurrent burst requests probing rate limits and DB locks.

## Starter Pack C — `ops-and-docs/` (Operational & Docs Truthfulness)

1. **`readme-commands`:** Execute literal install, migration, and CLI commands from `README.md` after configuration changes.
2. **`dependency-timeout-retry`:** Verify bounded retries and clean correlation trace spans when an upstream dependency slows down or fails.

---

## Growing your catalogs (`lock-three-doors`)

Whenever an escaped production bug comes from an unanticipated input sequence, auth edge case, or timing race, promote a reproducible check into the matching catalog as Door 3 of the post-mortem ([`09-bug-reinforcer.md`](../../loop/09-bug-reinforcer.md)).
