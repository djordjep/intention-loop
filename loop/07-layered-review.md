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

- **Define every reader by what it is *not* shown:** Leaf readers never see routing tables or `BDR.md` discussions; Wiring readers never read function bodies.
- **Two-way pass:** Top-down fans boundary questions out to affected callers; bottom-up carries local facts (e.g., *"helper now makes synchronous network call"*) up to Runtime and Use readers without spilling noise into sibling leaves.
- **Sparse risk gating & 3-round cap:** Almost all of Layer 1 belongs to zero-token tools. A risk classifier selects which cells execute (copy fix = 1–2 cells; auth/billing = full grid). Coordinator deduplicates findings (treating multi-lens hits on the same line as high-confidence signal) and **caps automated author-reviewer loops at 3 rounds** before escalating.
- **Capability preflight (`UNVERIFIED`):** Probe repository artifacts first ([`review-verdict.schema.json`](../porting/review-verdict.schema.json)). If `BDR.md` is missing, the History column reports `UNVERIFIED`; if no runtime stack boots, Layers 4–5 report `UNVERIFIED` — never falsely `PASS`.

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

1. **Generator ≠ Reviewer (`BDR-008`):** Every LLM review cell MUST run on a model/provider distinct from the model session that authored the diff, and record its `model` identifier in [`review-verdict.schema.json`](../porting/review-verdict.schema.json).
2. **Specialized models per lens or layer:** Route specialized models where their training or reasoning depth pays off — for example, a dedicated security-tuned or deep-reasoning model on the `Security (S)` column and `Layer 3` trust boundaries, and fast narrow code models on `Layer 2` function leaves.
3. **Open-weight / self-hosted seats:** Use open-weight models under a local, versioned system prompt whenever inspectability, reproducibility, or keeping sensitive diffs off third-party clouds is required.

---

## Day-90 reverse provenance in tests

When a test goes red three months later, the next agent needs instant provenance to know whether an assertion is an accidental leftover or a settled business rule. Stamp zero-infrastructure headers on non-trivial test suites:

```ts
// Intention: intention/014-checkout-retry.html#J1 | BDR-019 | ADR-004
```
