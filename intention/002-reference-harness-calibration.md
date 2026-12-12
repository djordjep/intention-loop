# Intention 002 — Reference Harness Calibration & Run Provenance

- **Status:** Active (merged — frozen; never edit after merge; open a new numbered file instead)
- **Date:** 2026-12-11
- **Decisions:** `BDR-011` *(supersedes `BDR-008`)*, `BDR-012`, `BDR-013`, `BDR-014`, `BDR-015`

Running the closed loop live against `intention-loop-js` with independent generator and reviewer models (`claude-opus-4-7` generating; `moonshotai/kimi-k3.1-pro` and `minimax/minimax-m4` reviewing across 27–37 Parnas-isolated cells) surfaced fourteen operational edge cases where high-level rules needed exact mechanical definitions: merge-base branch boundaries (including dirty working trees where `HEAD` equals the merge-base), gitignore-aware secret scanning, full trace-context propagation across async queues, HTTP status visibility in Layer-4 digests, prefix-insensitive model refusal, deep-reasoning seat timeouts and output-reservation caps, upward-finding deduplication, cross-process shared-state safety, replay-proven bug reinforcement, run-to-verdict schema provenance, dynamic 3-tier runtime model selection, partial-run cell checkpointing, and per-box (`layer × lens`) spend/effectiveness telemetry.

```mermaid
flowchart LR
  MB["Merge-Base Scope (BDR-012)"] --> L1["Layer 1: Frozen Check + Unquarantine + Tracked/Unignored Secret Scan"]
  L1 --> RT["Layer 4 Runtime: Persisted Trace Context + Status Histograms + Multi-Worker Ops (BDR-013)"]
  RT --> RV["Layer 7 Review: Prefix-Insensitive Refusal + Seat Timeouts + Origin Dedupe (BDR-011)"]
  RV --> RF["Layer 9 Reinforce: Pre-Fix Patch Replay Proof + Isolated Red Test (BDR-014)"]
  RT & RV --> SC["Porting Schemas: Optional span.run + verdict.{review_run_id, runtime_run_id}"]
```

## Goals

- Define **merge-base with the integration branch** (`BDR-012`) as the single mechanical boundary for PR-frozen intention enforcement, brownfield quarantine lifting, and multi-commit review scope, while scoping Layer-1 secret scans to tracked plus unignored untracked files.
- Harden **multi-model layered review** (`BDR-011`) with vendor-prefix-insensitive pre-network refusal, per-seat timeout/schema failure degradation to `UNVERIFIED`, calibrated per-layer slice payloads (including `BDR.md` `Superseded` at Layer 0 and HTTP status histograms at Layer 4), and origin-cell deduplication of upward-propagated findings.
- Codify **cross-process and unknown-outcome runtime rules** (`BDR-013`) across Layer-3 wiring review, Regime-1 multi-instance runtime verification, and the `ops-and-docs/` catalog (durable leases with epoch fencing, shared-store rate limits/attempts, pre-call attempt counting, and timeout reconciliation before retry).
- Require **pre-fix replay proof** (`BDR-014`) for `lock-three-doors` (all three doors fail on `pre-fix.patch` and pass on `HEAD`, with Door-1 regression tests proven red in isolation) and add optional `run` / `review_run_id` / `runtime_run_id` provenance fields to `porting/*.schema.json` without widening `trace-span.schema.json`'s domain-agnostic `kind` enum.
- Eliminate hardcoded reviewer model names and opaque spend (`BDR-015`) via a **24h-cached 1-call 3-tier runtime model selector** over live `GET /models`, **content-addressed partial-run checkpoint resume**, and an **append-only per-box (`layer × lens`) spend & originating-blocker ledger** that tracks cell yield per token/dollar and exposes generator blind spots across the project's lifespan.

## Non-Goals

- Adding framework- or language-specific runtime dependencies to the open specification (`BDR-006`).
- Turning `README.md` into a multi-page manual (`BDR-004`); detailed mechanics belong in `loop/02..09`, `concepts/git-determinism.md`, and `porting/`.
- Mandating `run` signatures on minimal single-process adopters — `run`, `review_run_id`, and `runtime_run_id` remain optional schema properties.

## Constraints

- **`BDR-011` *(supersedes `BDR-008`)*:** Generator ≠ reviewer separation strips vendor/router prefixes and refuses before any network request; failed, timed-out, or schema-invalid model seats report `UNVERIFIED` rather than `PASS`; upward-propagated findings deduplicate to their originating cell.
- **`BDR-012`:** Merge-base with the integration branch governs frozen-page immutability, brownfield unquarantine, and review diff scope; Layer-1 secret scanning inspects tracked files plus unignored untracked files.
- **`BDR-013`:** Cross-process invariants (leases + fencing tokens, rate limits, idempotency, pre-call attempt counts) must live in shared durable storage rather than process memory, and unknown upstream outcomes reconcile before retrying side effects.
- **`BDR-014`:** Reinforcement doors (`lock-three-doors`) are `UNPROVEN` until replaying `pre-fix.patch` makes all three fail (with Door 1 failing in isolation) and `HEAD` makes all three pass; `trace-span.schema.json` keeps its 11-value `kind` enum closed while exposing optional `run` provenance joining to `review-verdict.schema.json`.
- **`BDR-015`:** Reviewer seats need not be hardcoded: a 24h-cached 1-call selector over live `GET /models` (filtered against `generator_model`) assigns 3 task tiers (`leaf_fast`, `general`, `security_deep`), completed cells checkpoint by diff/slice hash for zero-rebill partial resume, and every cell records minimal `model` + `usage` (`prompt_tokens`, `cached_tokens`, `completion_tokens`, `reasoning_tokens`, `cost_usd`, `latency_ms`) into `review-verdict.schema.json` and an append-only ledger so teams can rank box effectiveness per token/dollar and expose generator blind spots over time.

## Journeys

### J1: Multi-commit PR authoring without false freezes or local `.env` trips

1. **Given** `intention/001-*.html` exists at `merge-base(HEAD, origin/main)` and a developer authors `intention/002-*.md` across multiple commits on a feature branch with a gitignored local `.env` holding `REVIEW_API_KEY`.
2. **When** Layer-1 gates and layered review run.
3. **Then** edits to `001` fail Layer 1 while `002` stays editable on the branch, every file touched since the merge-base leaves brownfield quarantine, gitignored `.env` does not trip secret scan (while a force-tracked `.env.local` still fails), and review evaluates the full `merge-base..HEAD` diff.

### J2: Independent multi-model review under real router prefixes and reasoning latency

1. **Given** a diff generated by `claude-opus-4-7` and reviewed by routed models (`moonshotai/kimi-k3.1-pro` default, `minimax/minimax-m4` on Security).
2. **When** `GENERATOR_MODEL` matches any reviewer seat after stripping `<vendor>/` prefixes, or when a deep-reasoning seat exceeds its timeout / returns malformed JSON.
3. **Then** matching models exit before any network call, timed-out or malformed cells degrade to `UNVERIFIED` (never `PASS`), Layer 4 sees served + upstream HTTP status counts, Layer 0 sees `BDR.md` `Superseded` plus upward L2–L5 summaries, and repeated upward restatements collapse to their originating cell.

### J3: Multi-worker lease fencing and timeout reconciliation

1. **Given** two app/worker instances sharing one durable database and an upstream dependency that can pause or time out after applying a side effect.
2. **When** Worker A pauses past lease expiry (`SIGSTOP`) while Worker B takes over and completes, or an outbound call times out after landing upstream.
3. **Then** epoch fencing blocks Worker A's stale write on `SIGCONT` (emitting a `warning` span with `run` provenance), timeout recovery reconciles upstream status before retrying, and `SIGKILL` crash loops increment durable pre-call attempts until bounded parking.

### J4: Replay-proven three-door bug reinforcement

1. **Given** an escaped defect captured with a `pre-fix.patch`, a Door-1 regression test, a Door-2 deterministic/review check, and a Door-3 catalog scenario.
2. **When** the harness verifies the reinforcement bundle.
3. **Then** applying `pre-fix.patch` in an isolated scratch tree makes Door 1 fail when run alone and makes Doors 2 and 3 fail, while `HEAD` makes all three pass.

### J5: Dynamic 3-tier model selection, partial resume, and per-box effectiveness analytics

1. **Given** `REVIEW_BASE_URL`, `REVIEW_API_KEY`, and `GENERATOR_FAMILY=anthropic` (or `claude`, without needing the exact internal sub-model routed by the coding harness) and a review run interrupted mid-way by a key spend limit (`HTTP 403`) after completing a subset of cells.
2. **When** the selector filters live `GET /models` to mid-to-top tier (`>=128k` context, structured-output capable, `>= P50` median completion price, excluding `:free`/roleplay/`nano`/`lite`/`small`/`<=35B` and the entire generator vendor/family), assigns `leaf_fast` (flagship-fast), `general`, and `security_deep` (cached 24h), and the operator raises the key limit and reruns review on the same diff.
3. **Then** completed cells restore from checkpoints with `resumed: true` (`0` duplicate API calls or ledger entries), remaining cells finish, every cell persists its `model` and `usage` (`tokens`, `cost_usd`, `latency_ms`) in `verdict.json` and the append-only ledger, and project-lifespan stats rank `(layer × lens)` boxes by originating blockers per 1k tokens / USD alongside generator blind spots.
