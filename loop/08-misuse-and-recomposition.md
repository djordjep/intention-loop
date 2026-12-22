# Step 8 — End-to-End Recomposition & Purpose-Scoped Verification Catalogs

[← Back to the single-page loop](../README.md)

**Source essays:** [*Living specs rot; intentions compound*](https://djordjepuzic.com/blog/posts/2026-11-24-living-specs-rot-intentions-compound/#a-catalog-for-strange-misuse-cases) · [*Split the work, not the intention*](https://djordjepuzic.com/blog/posts/2026-11-26-split-work-not-intention/#every-decomposition-needs-recomposition)

---

## Mandatory recomposition verdict

Every function can satisfy its contract, every schema can typecheck, and every isolated task can report complete while the product breaks in the state transition between two components. After any build (and especially after parallel decomposition), verify the **assembled system** against three questions together:

1. **Intention:** Does the assembled change fulfill `intention/NNN-*.html`, including `#non-goals` and `#constraints`?
2. **Runtime:** Do real boundaries stay clean in `.logs/runs/<correlation_id>.jsonl` (and CDP profiles when a UI exists), including retries, timeouts, and query budgets?
3. **Use:** Do real callers/users complete every `#journeys` path end to end without breaking active verification catalogs?

### Merge-queue recomposition for parallel branches (`BDR-016`)

Zero overlapping files between two pull requests does **not** mean zero collision: Squad A can raise payment retry attempts in `slices/billing/retry.ts` while Squad B tightens checkout timeouts in `slices/checkout/timeout.ts` — touching zero shared files, passing every isolated branch check, and deadlocking or blowing SQL/DOM budgets the moment both land together.

In multi-team repositories, run [Step-6 runtime correlation trace budgets](06-observed-runtime.md) (`verify:runtime`) and active Layer-5 catalogs in the **merge queue** against the combined candidate (`main + PR_A + PR_B`) before advancing `main`.

---

## Modular, purpose-scoped catalogs

Coding agents are relentlessly optimistic about happy paths, yet pasting adversarial and security checklists into every feature proposal turns intention pages into unreadable boilerplate.

Keep feature-specific happy journeys on `intention/NNN-*.html`, and maintain **modular, permanent Layer-5 verification catalogs** in the repository — **enabling only the catalogs that match the project's actual surface (`BDR-009`)**:

```mermaid
flowchart TD
  Profile["Project Surface Profile"] -->|"API-only / Backend service"| API["Enable: owasp-api/ + seam-chaos/ (Skip browser DOM packs)"]
  Profile -->|"Full-stack Web App"| Web["Enable: misuse-ui/ + owasp-api/ + seam-chaos/"]
  Profile -->|"CLI / Library / Regulated"| Dom["Enable: cli-contracts/ or domain-compliance/ (GDPR, PCI, ...)"]
  API --> Gate["Assembled-System Recomposition Gate"]
  Web --> Gate
  Dom --> Gate
  Intent["intention/NNN-*.html (#journeys)"] --> Gate
```

### Example catalog packs (adopt and extend by project type)

1. **`misuse/` (UI, state & seam chaos — for web and interactive apps):**
   - *Pre-hydration & timing spam:* 15 clicks/sec before scripts hydrate to test UI and API idempotency.
   - *Hostile client state:* mutating `localStorage`, cookies, or DOM inputs pre-submit.
   - *Unicode & homoglyphs:* Cyrillic, RTL, and zero-width characters in names, slugs, and emails.
   - *Mid-flight network drops:* cutting transport mid-checkout, refreshing, and using browser back/forward.
2. **`owasp/` (API & application security catalog — for API-only and web backends):**
   - *Broken object/tenant authorization (BOLA/IDOR):* swapping resource and tenant IDs across URL paths, query strings, and JSON payloads.
   - *Injection & payload abuse:* oversized payloads, malformed content-types, SQL/command/template metacharacters, prototype-pollution keys.
   - *Auth & rate boundaries:* expired/replayed tokens, missing scopes, concurrent burst requests probing rate limiters and lock contention.
3. **`ops-and-docs/` (Operational, multi-process & documentation truthfulness — universal):**
   - *README / CLI truthfulness:* executing literal setup, migration, and CLI commands from `README.md` after config changes, while verifying diagnostic `doctor` checks stay strictly read-only.
   - *Overlapping workers & lease fencing (`BDR-013`):* pausing an active lease-holder (`SIGSTOP`) past lease expiry while a second worker claims and finishes the job, then resuming (`SIGCONT`) to prove epoch fencing rejects stale writes and duplicate side effects.
   - *Unknown upstream outcomes & crash-loop parking (`BDR-013`):* timing out an outbound call after the upstream side effect already landed (verifying reconciliation lookup prevents double execution, and final-attempt timeouts enter lookup-only reconciliation rather than blind failure) plus `SIGKILL` mid-attempt crash loops proving durable pre-call attempt counters park poisoned jobs cleanly.
   - *In-place schema upgrade:* opening a fixture database populated at schema version `N-1`, running forward migrations to `N`, and verifying existing rows survive intact.
4. **Domain-specific catalogs (optional, e.g., `billing-invariants/`, `privacy-gdpr/`):**
   - Added only when the domain warrants permanent cross-feature invariants (idempotent webhook replay, PII redaction in `.logs/runs/*.jsonl`).

Not every repository needs every catalog. An internal REST/gRPC service runs `owasp/` + `ops-and-docs/` with zero browser dependencies; a customer-facing web app adds `misuse/` via Playwright + CDP.
