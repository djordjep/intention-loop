# Porting Guide — Implementing an Intention Loop Harness for Any Stack

**Purpose:** Enable an engineer working in **JavaScript/TypeScript, Python, Go, Rust, Ruby, Java, or .NET** to build a compliant review, runtime-logging, and bug-reinforcement layer without coupling to a specific framework.

*(Reference implementation for JS/TS + Playwright/CDP lives in the sibling repository `intention-loop-js`.)*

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
   - Wrap the ecosystem's native compiler, typechecker, linter, formatter, architectural import-boundary checker, and secret scanner (e.g., `tsc` + `eslint` + `stylelint` in JS; `ruff` + `mypy` + `import-linter` in Python; `cargo check` + `clippy` in Rust; `golangci-lint` in Go).
   - Fail fast in milliseconds before spending LLM review tokens or booting runtime containers.
   - Support a **brownfield quarantine baseline** so legacy violations stay frozen while touched/new diffs ratchet forward strictly.

3. **Correlation-Scoped Runtime Logger (`logger`)**
   - Accept or generate an incoming `x-correlation-id` header/context token per scenario or journey run.
   - Propagate `correlation_id` through async/thread context (`AsyncLocalStorage` in Node, `contextvars` in Python, `context.Context` in Go, `tokio::task_local!` in Rust) across HTTP handlers, background jobs, and SQL driver hooks.
   - Emit redacted JSONL spans matching [`trace-span.schema.json`](trace-span.schema.json) into `.logs/runs/<correlation_id>.jsonl` so Layer-4 review sees **only the causal execution trace of that scenario**.

4. **Layer 4 & Layer 5 Runtime + Purpose-Scoped Catalog Runner (`verify:runtime`)**
   - Boot the real stack (`docker compose up` in Regime 1, or remocal cluster bridge in Regime 2).
   - Replay `#journeys` (`data-journey` IDs) from `intention/NNN-*.html` plus the **active catalogs matching the project's purpose** (e.g., `owasp/` + API seam checks for an API-only service; adding Playwright + CDP `misuse/` + multi-engine computed DOM geometry and CPU/memory profiling when the project includes a web frontend).

5. **Multi-Model Context-Isolated Reviewer (`review`) & Three-Door Reinforcer (`reinforce`)**
   - Slice context per cell ([`07-layered-review.md`](../loop/07-layered-review.md)):
     - *Layer 2 (Local):* changed function/file + unit test only.
     - *Layer 3 (Wiring):* module interfaces, schemas, migrations, and upward leaf contracts — no function bodies.
     - *Layer 4 (Runtime):* `.logs/runs/<correlation_id>.jsonl` (+ browser/CDP digest if applicable).
     - *Layer 0 & 5 (Intent & Use):* active `intention/NNN-*.html` (`#goals`, `#non-goals`, `#journeys`), `BDR.md` (`Current`), and E2E/catalog output.
   - Enforce **generator ≠ reviewer** separation and support **per-cell/per-lens model routing** (e.g., `REVIEW_SECURITY_MODEL` for the `Security` lens, `REVIEW_DEFAULT_MODEL` for general cells, open-weight local endpoints for private/inspectable cells), recording each cell's `model` in [`review-verdict.schema.json`](review-verdict.schema.json).
   - Cap automated fix-review cycles at **3 rounds**, deduplicate findings, and provide a post-mortem helper (`lock-three-doors`) pairing a failing `.jsonl` trace + original `intention/NNN-*.html` to scaffold (a) the regression test, (b) a Layer-1 or retriever rule, and (c) a new scenario in the appropriate catalog (`misuse/`, `owasp/`, etc.).
