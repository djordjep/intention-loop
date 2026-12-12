# Step 6 — Reproducible Runtime & Single Correlation Log

[← Back to the single-page loop](../README.md)

**Source essays:** [*Written intent, observed runtime*](https://djordjepuzic.com/blog/posts/2026-11-23-written-intent-observed-runtime/) · [*Closing the loop on intention specs*](https://djordjepuzic.com/blog/posts/2026-11-28-closing-the-loop-on-intention-specs/)

---

## Observe reality; never mock or describe runtime in prose

Writing live service behavior into `AGENTS.md` rots immediately, and year-old unit mocks cause the costliest `CAFE(S)` Actionability failure: *stopping in the wrong place* with green tests and broken integration ([`CAFE(S)` split](../concepts/cafes-context-split.md)). Layer 3 (Wiring) and Layer 4 (Runtime) must be **observed on real running dependencies**.

## Single correlation-ID log across the stack

```mermaid
sequenceDiagram
  participant PW as Runner / Playwright + CDP
  participant API as HTTP API (Async Context)
  participant W as Background Worker
  participant DB as Real Database
  participant Log as .logs/runs/<correlation_id>.jsonl

  PW->>API: Request + x-correlation-id: j1_checkout_01
  PW->>Log: dom_geometry + js_profile spans
  API->>Log: request_in span
  API->>DB: SQL queries (tagged j1_checkout_01)
  DB-->>Log: sql_query spans (duration, row_count)
  API->>W: Enqueue job (propagates j1_checkout_01)
  W->>Log: job_attempt / retry spans
  API-->>PW: HTTP 200
  API->>Log: request_out span
```

A test runner printing `1 passed` or `200 OK` hides N+1 query bursts, three silent queue retries, slow DB locks, and dropped DTO fields.

- Stamp one `x-correlation-id` (and optional `x-intention-ref`) at scenario entry (API test runner or browser).
- Propagate **full trace context** (`correlation_id`, `intention_ref`, and `run_id` when run signatures are enabled) across HTTP boundaries, SQL wrappers, **and persisted background job rows** into `.logs/runs/<correlation_id>.jsonl` matching [`trace-span.schema.json`](../porting/trace-span.schema.json) (redacted for `(S)` Security). Persisting only `correlation_id` on a queued job drops `intention_ref` and `run_id` from every downstream worker, SQL, and external span.
- Attach an optional schema-validated **`run` signature** (`{ run_id, commit, process: { role, instance_id, pid }, job?: { id, attempt, lease_epoch } }`) to link multi-process HTTP and worker spans to one execution and commit (`BDR-014`) while keeping `kind` closed at the 11 universal span kinds (encoding domain lifecycle events such as `job.lease_lost` as `kind: "warning"` with `name` + `meta`, and upstream reconciliation lookups as `source: "external"`, `kind: "request_out"`).
- Expose **HTTP status histograms** in the Layer-4 scenario digest — split into **served** (`source: "http"`, e.g. `200=1 401=5 429=35 413=1`) and **upstream** (`source: "external"`) — alongside SQL query counts, retry/attempt counts (recorded **before** outbound side effects start so crash-interrupted calls still count), and error spans. Without status counts, security reviewers see 40 requests with `errors=0` and cannot verify whether rate limiters or payload guards actually rejected abuse.
- Hands the builder, Layer-4 reviewer, and post-mortem reinforcer **100% Fidelity** (real execution) and **high Efficiency** (only the single scenario's causal trace, zero startup noise).

## Two execution regimes

### Regime 1: Instrumented Docker monorepo (1–6 services)
- Check `Dockerfile`s and `docker-compose.yml` into Git alongside the intention and code ([Git determinism](../concepts/git-determinism.md)).
- Boot real Postgres/SQLite migrations, real queues, and real HTTP boundaries locally per run (using isolated ports/project names for parallel agent worktrees). Zero service mocks.
- Where concurrency, rolling deploys, or background leases matter (`BDR-013`), boot **multiple app/worker instances against the same shared database and upstream sandbox** so overlapping leases (`SIGSTOP`/`SIGCONT`), mid-attempt crashes (`SIGKILL`), graceful drain (`SIGTERM`), and shared rate limits are observed rather than assumed.

### Regime 2: Remocal cluster bridge (10+ services)
- Above ~6–10 services (or with external team-owned stateful upstreams), git worktrees isolate files, not shared staging clusters.
- Run the modified service locally inside the agent's sandbox and bridge traffic, env vars, and queues against an isolated slice of Kubernetes/ECS staging (e.g., `mirrord`).

## Browser as a Layer-4 runtime (Playwright + CDP, when UI exists)

Static screenshots miss half of frontend runtime failures, and OS font stacks (FreeType vs. DirectWrite vs. CoreText) break naive pixel diffs. For projects with a web UI, drive headless Chromium/Gecko/WebKit in CI — or attach via CDP to a developer's open debug Chrome — under the same `correlation_id` to assert:

- **Computed DOM geometry:** zero horizontal overflow, clipped text containers, or overlapping interactive bounding boxes, plus minimum touch-target sizes across viewports.
- **CDP JS & resource telemetry:** main-thread CPU long tasks (`Profiler`), heap/detached-listener growth across route transitions, script/network transfer budgets, and layout stability (CLS / forced reflows).
