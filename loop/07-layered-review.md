# Step 7 — Independent Layered Review (Layers × Lenses)

[← Back to the single-page loop](../README.md)

**Source essays:** [*Should we use open-source models to review the code?*](https://djordjepuzic.com/blog/posts/2026-10-08-should-we-use-open-source-models-to-review-the-code/) · [*One reviewer per layer*](https://djordjepuzic.com/blog/posts/2026-10-27-one-reviewer-per-layer/) · [*Split the work, not the intention*](https://djordjepuzic.com/blog/posts/2026-11-26-split-work-not-intention/) · [*A spec database over MCP, or an intention log in Git?*](https://djordjepuzic.com/blog/posts/2026-12-01-spec-database-vs-intention-log/)

---

## Six semantic layers

Pipeline stages (pre-PR, CI, deploy) are points in time; code also has **six stacked layers of meaning**, each requiring a different mental model and evidence input:

- **Layer 0 (Intent):** Should this change exist, and does the diff match what was proposed? Humans own whether to build; an automated check verifies diff claims against the active `intention/NNN-*.html` (or ticket fallback) + `BDR.md`.
- **Layer 1 (Form):** Syntax, types, formatting, naming, approved tokens, and mechanical conventions — handled by deterministic compilers, linters, and secret scanners ([Step 4](04-layer1-ratchets.md), zero LLM tokens).
- **Layer 2 (Local meaning):** What a single function or module does in isolation — contract fidelity, null/off-by-one/error edge cases, and local cost (blocking calls, queries inside loops). Evidence: function body + unit tests.
- **Layer 3 (Wiring):** How modules connect across boundaries — callers, DTO/API schemas, database migrations, configuration. Reads compact contracts passed up from leaves, never function bodies.
- **Layer 4 (Runtime):** How the system behaves once moving — concurrency, retries, timeouts, resource budgets, and rendered browser cascades. Evidence: `.logs/runs/<correlation_id>.jsonl` and CDP telemetry ([Step 6](06-observed-runtime.md)).
- **Layer 5 (Use):** Real user workflows, defaults, documentation truthfulness (`README.md`), config routing, and adversarial catalog replay ([Step 8](08-misuse-and-recomposition.md)).

---

## The Layers × Lenses matrix

A **layer** defines *what context to load*. A **lens** defines *what question to ask of it*. Crossing Layers 1–5 with **Correctness**, **Security `(S)`**, **History** (`BDR.md` + `adr/` + `git blame`), and **Reversibility** produces twenty narrow review cells from just **five context retrievers + four lens prompts** (Intent stays outside the grid because humans own Layer 0):

| Layer | Correctness | Security `(S)` | History (`BDR.md` / `adr/`) | Reversibility |
|---|---|---|---|---|
| **1 · Form** *(tools first)* | Does it parse, type-check, and follow conventions? | Any secrets, unsafe string building, banned APIs? | Does it bring back a pattern the codebase dropped? | Is the diff small and isolated enough to revert cleanly? |
| **2 · Local meaning** | Does the function do what its name and contract promise? | Does it validate input and fail safely? | Does it undo a deliberate earlier fix? | Does it mutate stored data in a way that cannot be undone? |
| **3 · Wiring** | Do callers' assumptions and schemas still hold? | Is every trust boundary authenticated and checked? | Does it break a recorded `ADR` or `BDR`? | Can old and new versions run side by side? |
| **4 · Runtime** | Races, N+1s, silent retries, timeouts, DOM clipping? | Resource exhaustion, rate limits, secrets in logs? | Has this runtime pattern caused an incident before? | Can it be switched off via flag/config without a redeploy? |
| **5 · Use** | Do journeys work end to end, and are docs still true? | Can a user or tenant see or mutate what they should not? | Do users or integrations depend on the old behavior? | After a rollback, can users recover their state cleanly? |

Adding a new concern (e.g., *Accessibility* or *Regulatory Compliance*) adds one column prompt across the existing five retrievers rather than rewriting monolithic review scripts.

---

## Parnas information hiding for prompts

```mermaid
flowchart BT
  L2A["Layer 2 Leaf: fn calculateRetry() + unit test"] -->|"Compact contract + local cost fact"| L3["Layer 3 Wiring: Checkout <-> Billing boundary"]
  L2B["Layer 2 Leaf: fn chargeCard() + unit test"] -->|"Compact contract"| L3
  L3 -->|"Boundary impact + migration facts"| L4["Layer 4 Runtime: Correlation JSONL + CDP trace"]
  L4 -->|"Hot-path latency / retry evidence"| L5["Layer 5 Use: Checkout journey + catalogs"]
  L3 -.->|"Unresolvable contract conflict"| L0["Layer 0 Human Intent (intention/*.html + BDR.md)"]
```

- **Define every reader by what it is *not* shown (calibrated slice payloads):**
  - *Layer 2 (Local):* one changed module body + its unit test + 1-line declared runtime/language target (`engines`, so leaf readers do not misflag modern stdlib APIs like `import.meta.dirname` or `node:sqlite`) (+ file `git log` and cited `BDR`/`ADR` lines on History) — no sibling modules, routes, or README. *(Empirical proof from `intention-loop-js`: isolating `app/auth.ts` + `auth.test.ts` caught a 0-byte `scrypt` truncation bug where `verifyPassword('anything', 'scrypt$salt$zz')` returned `true` via `timingSafeEqual(Buffer.alloc(0), Buffer.alloc(0))` — missed by 53 green tests, 15 browser scenarios, and a full-repo review pass.)*
  - *Layer 3 (Wiring):* full multi-line exported signatures and union types — skipping inline JSDoc/comment lines between `|` / `&` arms (function bodies stripped) — DB schemas/migrations, config, active intention `#Constraints` & `#Non-Goals` (so human non-goal/cutover rulings resolve Round-2 escalations), upward Layer-2 summaries, and `BDR`/`ADR` digests. On `Reversibility`, explicitly check **cross-process state safety (`BDR-013`)**: leases, rate limits, idempotency, and attempt counts must live in shared durable storage, never process memory.
  - *Layer 4 (Runtime):* correlation JSONL + CDP scenario digest **including served and upstream HTTP status histograms**, active intention `#Constraints` & `#Non-Goals`, upward Layer-3 facts, and deterministic `reinforce` proof status on `History` — never application source code.
  - *Layer 5 (Use):* intention `#journeys` + `#Non-Goals`, `README.md`, active catalog results, deterministic `reinforce` proof status on `History`, and upward Layer-4 facts.
  - *Layer 0 (Intent):* active `intention/NNN` page, **`BDR.md` `Current` + `Open` + `Superseded`** (so intentionally superseded IDs are not misflagged as missing), diff summary, and **upward summaries from Layers 2–5** (giving intent verification verified runtime/UI outcomes without source code).
- **Parnas-withheld context, local warnings, & settled `#Non-Goals` are NOT `ESCALATE`:** Missing artifacts or failed calls belong to deterministic preflight (`UNVERIFIED`), whereas callee implementations hidden by Parnas isolation are *expected*, local non-blocking improvements (`action: "CONFORM_LOCALLY"`) belong on `PASS` as `warning`/`note` findings (combiners must never rewrite `CONFORM_LOCALLY` findings into `ESCALATE_LAYER_0`), and explicit `#Non-Goals` / `#Constraints` are **already-settled Layer-0 human decisions** (do not re-escalate excluded mechanisms unless they violate a `Current BDR`). Reserve `ESCALATE` strictly for cells carrying at least one `warning` or `blocker` with `action: "ESCALATE_LAYER_0"` on a concrete hazard left undecided by `#Constraints`, `#Non-Goals`, and `BDR.md`.
- **Merge-base diff scope (`BDR-012`):** Default review scope is `merge-base(HEAD, origin/main)..HEAD` plus working-tree changes so multi-commit feature branches are reviewed whole rather than `HEAD~1` (using `HEAD` itself — never `HEAD~1` — when `HEAD` equals the merge-base on a dirty working tree, and supporting an empty-tree base for full-repo audits).
- **Two-way pass & origin-cell deduplication (`BDR-011`):** Bottom-up summaries deliberately propagate local facts (e.g., *"in-memory rate limiter resets per process"*) upward so `L3`–`L0` can reason about system impact — which also causes upper cells to re-report a single lower-layer defect 6–8 times. The coordinator **deduplicates upward restatements back to their originating `(layer, file/symbol)` cell** while keeping independent **same-layer cross-lens hits** on the same line as high-confidence corroboration, and **caps automated author-reviewer loops at 3 rounds**.
- **Capability preflight & failure honesty (`UNVERIFIED`):** Probe repository artifacts first ([`review-verdict.schema.json`](../porting/review-verdict.schema.json)). Missing artifacts (`BDR.md`, runtime stack) AND any model-call timeout, transport error, or schema-invalid JSON reply (after at most one repair retry) MUST report `UNVERIFIED` with an explanatory note — never `PASS`. Stamp optional `review_run_id`, `runtime_run_id`, and `diff_fingerprint` on the verdict root (`BDR-014`) to join verdicts directly to `.logs/runs/*.jsonl`.

---

## Model independence and specialized routing

A builder grading its own acceptance criteria — or calling a second login on the **same closed model subscription** that generated the diff — inherits identical blind spots, prompt-injection vulnerabilities, and hidden system priors ("one horse, two seats"; Ken Thompson's *Trusting Trust*).

```mermaid
flowchart LR
  Gen["Builder Model (Vendor A)"] -->|"Produces diff"| Router["Cell & Lens Model Router"]
  Router -->|"Layer 1 Form"| Det["Deterministic Compilers / Linters (0 tokens)"]
  Router -->|"Layer 2 Leaves"| Fast["Different Vendor / Fast Code Model"]
  Router -->|"Security (S) Lens"| Sec["Specialized Security / Deep-Reasoning Model"]
  Router -->|"Private / Auditable Cells"| Open["Open-Weight / Self-Hosted Model (Inspectable Prompt)"]
```

1. **Vendor- & family-level Generator ≠ Reviewer refusal (`BDR-011`):** Coding harnesses (Claude Code, Cursor, Codex) often route across multiple sub-models of a vendor internally. Support **`GENERATOR_FAMILY`** (e.g. `anthropic`, `claude`, `openai`, or comma-separated `anthropic,openai`, with `GENERATOR_MODEL` as a compatible alias) so declaring the generator vendor or family stem excludes the **entire vendor namespace and family** — dynamically resolving vendor↔family links from live `/models` and refusing preflight before any network call if any pinned seat collides. Record the declared family/model in `generator_model` and every cell's `model` in [`review-verdict.schema.json`](../porting/review-verdict.schema.json).
2. **Dynamic 3-tier runtime model selection — mid-to-top tier only, zero hardcoded model IDs (`BDR-015`):** Model leaderboards rot every month, and low-tier/budget models (`nano`, `lite`, `small`, `≤35B`, `:free`) waste more in reasoning-token thrash and stdlib hallucinations than they save. When seats are not pinned, query live `GET ${REVIEW_BASE_URL}/models`, exclude `GENERATOR_FAMILY` / `GENERATOR_MODEL`, require `≥128k` context + structured-output support, **drop the bottom half below median completion price (`< P50`) plus extreme `>25×` research outliers** so only mid-to-top tier models remain, and make **one compact selector call** (`max_tokens ≤ 1024`, cached 24h; `--reselect` to refresh) assigning:
   - **`leaf_fast`** — **top-tier fast** frontier model (flagship-fast / mid-to-upper tier: high intelligence + high throughput for `Layer 2` leaves, never budget/low-tier);
   - **`general`** — frontier top-tier model for `Layer 3`–`Layer 0` and high-risk leaves;
   - **`security_deep`** — frontier deep-reasoning model for the `Security (S)` lens (preferring a second independent vendor from `general` when available, 240s timeout, `max_tokens` ≥ 12288, reasoning budget ≤ 70% of `max_tokens`).
   Persist `model_selection` on the verdict root and the exact chosen `model` on every cell; explicit env pins still override individual tiers for deterministic replay or local air-gapped endpoints.
3. **Open-weight / self-hosted seats:** Use open-weight models under a local, versioned system prompt whenever inspectability, reproducibility, or keeping sensitive diffs off third-party clouds is required.

---

## Partial-run checkpointing & per-box (`layer × lens`) effectiveness ledger (`BDR-015`)

- **Checkpoint & partial resume:** Full-grid reviews span 20–35 isolated model calls. Checkpoint each completed call by `sha256(model + system + slice)` under the current `diff_fingerprint` so a run interrupted by a rate/spend limit (`402`/`403`) or single-cell timeout resumes only the remaining `UNVERIFIED` cells (`resumed: true`, zero duplicate billing; `--fresh` forces a cold run). Because `Layer 2` runs first, restored leaf contracts feed `L3`–`L0` deterministically.
- **Sane-minimum per-box telemetry & generator blind-spot loop:** Record minimal `usage` (`prompt_tokens`, `cached_tokens`, `completion_tokens`, `reasoning_tokens`, `cost_usd`, `latency_ms`) per cell in [`review-verdict.schema.json`](../porting/review-verdict.schema.json) (deriving output throughput as `completion_tokens / (latency_ms / 1000)` tok/s) and append one compact JSONL line per newly executed cell to a persistent ledger (never overwritten across reruns). Tracking **originating blockers (post-dedupe) per 1k tokens and per USD across `(layer × lens)` boxes and `generator_model`** over a project's lifespan reveals:
  1. Which boxes deliver the highest defect yield per token/dollar (informing sparse risk gating and tier routing); and
  2. Recurring **generator blind spots** — showing where to graduate a pattern into a zero-token Layer-1 check or sharpen the generator's workflow/skill.

---

## Day-90 reverse provenance in tests

When a test goes red three months later, the next agent needs instant provenance to know whether an assertion is an accidental leftover or a settled business rule. Stamp zero-infrastructure headers on non-trivial test suites:

```ts
// Intention: intention/014-checkout-retry.html#J1 | BDR-019 | ADR-004
```
