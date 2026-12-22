# Step 5 — Asymmetric Build Context & In-Loop Escalation

[← Back to the single-page loop](../README.md)

**Source essays:** [*Written intent, observed runtime*](https://djordjepuzic.com/blog/posts/2026-11-23-written-intent-observed-runtime/) · [*Split the work, not the intention*](https://djordjepuzic.com/blog/posts/2026-11-26-split-work-not-intention/) · [*Closing the loop on intention specs*](https://djordjepuzic.com/blog/posts/2026-11-28-closing-the-loop-on-intention-specs/)

---

## Code is a disposable derivative; no Markdown telephone game

- Never chain `intent.md → spec.md → plan.md` where each document paraphrases the last and original intent drops out before review.
- Builders read the **original PR-frozen HTML intention** directly. Multiple models or runs can attempt implementations against that frozen page; keep the derivative that passes verification and discard the rest.

## Asymmetric context & in-loop escalation

```mermaid
flowchart TD
  Oracle["Shared Input: intention/NNN-*.html + BDR.md + Neighboring Contracts"] --> B1["Builder Agent (Broad Context, Narrow Module Ownership)"]
  B1 --> Hook{"In-Loop Local Gate / MCP Constraint Hit?"}
  Hook -->|"No violation"| Out["Candidate Diff"]
  Hook -->|"Unjustified drift"| Conform["Exit 1: CONFORM_LOCALLY (Snap back to Layer 1-4 rule)"]
  Conform --> B1
  Hook -->|"Requirement truly needs new token / boundary / budget"| Esc["Exit 2: ESCALATE_LAYER_0 (Pause & surface evidence to human)"]
  Esc -->|"Approved"| Amend["Update PR HTML + BDR.md/ADR + Layer-1 Config"]
  Amend --> B1
```

Generation and review require **opposite** context shapes:

- **Builders synthesize:** Give each builder broad relevant context (full `intention/NNN-*.html`, active `BDR.md` + `adr/`, and neighboring module interfaces) alongside **narrow architectural write ownership** (*"Read the full intention and these interfaces; you own the billing module and its tests"*).
- **Split along architectural seams, never prompt convenience:** Default to **one pass by one capable agent** whenever a coherent change fits. Split work only along real domain boundaries with testable contracts — never `agent-1: types`, `agent-2: API`, `agent-3: UI` where nobody owns the user journey.
- **Plans & task DAGs are transient execution state:** Use task graphs only for multi-session handoffs or mid-flight blocks, pinned to the intention commit — never as a competing source of product truth.

## Two exits only on mid-task constraint conflicts

Do not wait until pull-request review to discover an agent routed around an architectural rule across three files. Wire Layer-1 gates and contract hooks directly into the authoring loop (pre-save, test hook, or MCP):

1. **Conform locally (`CONFORM_LOCALLY`, stay in Layers 1–4):** Snap back to an approved token, module contract, adaptive CSS primitive, or query/runtime budget.
2. **Escalate upward (`ESCALATE_LAYER_0`, return to humans):** Pause generation, surface the violated constraint and rendered evidence, and wait for human approval. Approved departures update `intention/NNN-*.html` + `BDR.md`/`adr/` and promote the new rule into Layer-1 config. Silent local workarounds are forbidden.

## Multi-team Contract-First seams & slice-ownership fences (`BDR-016`)

When multiple squads build adjacent vertical slices in one repository:

- **Synthesize against committed contracts — never live uncommitted scratchpad whispers:** Streaming `300`-token live edit deltas across uncommitted developer laptops couples Branch B to an experiment Branch A may `git checkout .` ten minutes later, breaking [Git determinism](../concepts/git-determinism.md).
- **Two-step Contract-First seam PRs:** When [Step-3 grounding](03-ground-and-spike.md#multi-team-grounding-against-in-flight-draft-intention-prs-bdr-016) spots two in-flight intentions touching the same shared port (`contracts/InvoicePort.ts`) or relational table, separate **contract evolution** from **slice synthesis**: merge a ~20-line Contract-First / expand-only schema PR (with contract stub/test) to `main` first, rebase both worktrees onto that real Git commit, and run each squad's slice builders in complete isolation.
- **Architectural boundary fence (`ESCALATE_LAYER_0` on undeclared `contracts/` or `migrations/`):** Instead of timestamp-racing edit-time file locks, wire local pre-write hooks or MCP gates to check whether the active branch's intention declares write ownership (`#touched-contracts`) over `contracts/**` or `migrations/**`. If a slice builder working inside `slices/discounts/` attempts to tweak an undeclared shared contract to make local tests pass, block the edit immediately and force `ESCALATE_LAYER_0`.
