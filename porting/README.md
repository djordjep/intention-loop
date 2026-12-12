# Porting Guide — Implementing an Intention Loop Harness for Any Stack

**Purpose:** Enable an engineer working in **JavaScript/TypeScript, Python, Go, Rust, Ruby, Java, or .NET** to build a compliant review, runtime-logging, and bug-reinforcement layer without coupling to a specific framework.

*(Reference implementation for JS/TS + Playwright/CDP lives in the sibling repository [`intention-loop-js`](https://github.com/djordjep/intention-loop-js).)*

---

## Harness architecture at a glance

```mermaid
flowchart LR
  Probe["1. Preflight Probe"] --> L1["2. Layer-1 Zero-Token Gates"]
  L1 --> Run["3 & 4. Runtime + Correlation JSONL + Purpose-Scoped Catalogs"]
  Run --> Rev["5a. Multi-Model Isolated Reviewer (Layers x Lenses)"]
  Rev --> Verdict["review-verdict.json"]
  Bug["Escaped Production Trace"] -.-> Reinforce["5b. Three-Door Reinforcer"]
  Reinforce -.-> L1
  Reinforce -.-> Run
```

## Five components of a compliant stack harness

1. **Capability Preflight Probe (`preflight`)**
   - Inspect the repo before running checks: detect `intention/`, `BDR.md`, `adr/`, Layer-1 linters, bootable runtime (`docker-compose.yml` or cluster bridge), whether a browser UI exists, and which **purpose-scoped Layer-5 catalogs** (`misuse/`, `owasp/`, `ops-and-docs/`, etc.) are configured.
   - **Rule:** Any layer whose ground-truth artifact is absent MUST emit `"status": "UNVERIFIED"` in [`review-verdict.schema.json`](review-verdict.schema.json) — never silently report `"PASS"`. An API-only project skips browser checks cleanly rather than failing on missing UI harnesses.

2. **Layer-1 Deterministic Gate Runner (`verify:layer1`)**
   - Wrap the ecosystem's native compiler, typechecker, linter, formatter, architectural import-boundary checker, frozen-intention merge-base check, and secret scanner (e.g., `tsc` + `eslint` + `stylelint` in JS; `ruff` + `mypy` + `import-linter` in Python; `cargo check` + `clippy` in Rust; `golangci-lint` in Go).
   - Fail fast in milliseconds before spending LLM review tokens or booting runtime containers.
   - Compute branch scope from **`merge-base(HEAD, origin/main)`** (`BDR-012`, never `HEAD~1`): reject edits to intention pages present at the merge-base, lift **brownfield quarantine** for every file touched since the merge-base, and scan **tracked plus unignored untracked files** for secrets so gitignored local `.env` files do not trip setup.

3. **Correlation-Scoped Runtime Logger (`logger`)**
   - Accept or generate an incoming `x-correlation-id` (and optional `x-intention-ref`) per scenario or journey run.
   - Propagate **full trace context** (`correlation_id`, `intention_ref`, and optional `run_id`) through async/thread context (`AsyncLocalStorage` in Node, `contextvars` in Python, `context.Context` in Go, `tokio::task_local!` in Rust) **and across persisted background job rows** so worker, SQL, and upstream `external` spans retain their provenance.
   - Emit redacted JSONL spans matching [`trace-span.schema.json`](trace-span.schema.json) (keeping `kind` closed at its 11 universal values and optionally populating `run: { run_id, commit, process, job? }`) into `.logs/runs/<correlation_id>.jsonl`.

4. **Layer 4 & Layer 5 Runtime + Purpose-Scoped Catalog Runner (`verify:runtime`)**
   - Boot the real stack (`docker compose up` or multi-instance shared-DB harness in Regime 1; remocal cluster bridge in Regime 2).
   - Replay `#journeys` from `intention/NNN-*` plus the **active catalogs matching the project's purpose** (`owasp/`, `ops-and-docs/` including multi-worker lease fencing, timeout reconciliation, crash-loop parking, and `N-1 -> N` migration upgrade; plus Playwright + CDP `misuse/` and computed DOM/CPU/heap checks when a web UI exists).
   - Summarize per-scenario JSONL spans into a compact Layer-4 digest including **served (`http`) and upstream (`external`) HTTP status histograms** alongside SQL, retry/pre-call attempt, and error counts.

5. **Multi-Model Context-Isolated Reviewer (`review`) & Three-Door Reinforcer (`reinforce`)**
   - Slice context per cell ([`07-layered-review.md`](../loop/07-layered-review.md)) across the `merge-base..HEAD` diff (using `HEAD` when `HEAD` equals the merge-base on a dirty working tree, never `HEAD~1`):
     - *Layer 2 (Local):* single changed module + unit test (+ file git log / cited `BDR`s on History).
     - *Layer 3 (Wiring):* full multi-line exported signatures (no function bodies), schemas/migrations, config, upward L2 summaries, and cross-process shared-state checks (`BDR-013`).
     - *Layer 4 (Runtime):* `.logs/runs/<correlation_id>.jsonl` digest (with HTTP status histograms) + browser/CDP digest + `reinforce` proof status on History — no source code.
     - *Layer 5 (Use):* `#journeys`, `README.md`, catalog outcomes, `reinforce` status, and upward L4 summaries.
     - *Layer 0 (Intent):* active `intention/NNN-*`, `BDR.md` (`Current` + `Open` + `Superseded`), diff summary, and upward L2–L5 summaries.
   - Enforce **vendor-prefix-insensitive generator ≠ reviewer refusal before any network call** (`BDR-011`), support a **24h-cached 1-call 3-tier runtime model selector** (`leaf_fast`, `general`, `security_deep`) over live `GET /models` pre-filtered against `generator_model` (`BDR-015`, with optional explicit pins), checkpoint completed cells by diff/slice hash for **partial-run resume**, degrade any timeout or invalid JSON reply to `UNVERIFIED` (never `PASS`), deduplicate upward-propagated findings to their **originating cell**, cap fix-review cycles at **3 rounds**, and persist `model`, `model_selection`, `usage` (`tokens`, `cost_usd`, `latency_ms`), `review_run_id`, and `runtime_run_id` in [`review-verdict.schema.json`](review-verdict.schema.json) plus an append-only per-box ledger for lifespan yield/blind-spot analytics.
   - Verify escaped-bug bundles (`reinforce` / `lock-three-doors`, `BDR-014`) by replaying `pre-fix.patch` in an isolated scratch tree to prove Door 1 (run alone), Door 2, and Door 3 all **fail** on the bug and **pass** on `HEAD`.
