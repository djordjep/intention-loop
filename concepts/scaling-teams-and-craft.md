# Craft Joy, Human Needs & Scaling (Solo → Trio → Squad)

[← Back to the single-page loop](../README.md)

**Source essays & references:** [*Three people, one intention, and the reviews that escalate*](https://djordjepuzic.com/blog/posts/2026-12-02-three-people-one-intention/) · Kent Beck (*Augmented Development* / human-needs experiment, Dec 2026) · DORA (2025) · Faros AI (2026) · Newman et al. (2026) · Alami et al. (*ACM TOSEM*).

---

## Designing the loop for human needs first — not machine adaptation

After eighteen months of industry-wide "augmented development," Kent Beck named the quiet failure mode many experienced engineers feel at the end of the day: **numbness** — finishing a session neither tired nor satisfied, just empty after spending three hours coaxing an agent that faked an external service call with ten random hard-coded responses, did it again after being corrected, and burned an afternoon on work human hands could have finished cleanly in five minutes.

When workflow design optimizes strictly for machine throughput, humans are demoted into prompt coaxers and diff rubber-stampers who must re-adapt every model release. **Intention Loop inverts who adapts to whom**, anchoring every stage on the four human needs Beck highlights — **flow, trust, dignity, and the satisfaction of actually doing the work** — starting at headcount **1**:

| Human Need | How Unbounded Agent Workflows Break It | How Intention Loop Protects It |
|---|---|---|
| **Flow** *(cherishing human attention)* | Three-hour chat-coaxing loops on small tasks; constant mid-task babysitting pings; wading through 2,000-line unrequested diffs. | **[Step 1 Triage](../loop/01-triage.md)** keeps 5-minute fixes direct (skip the loop or write it yourself). For substantial work, humans stay in deep design flow on the visual HTML page + 15-min spikes; automated loops cap at **3 rounds** and interrupt humans **only** on real `ESCALATE_LAYER_0` conflicts. |
| **Trust** *(no silent fakes)* | Agents hard-code fake service responses or stub around broken wiring while unit mocks still report green — then repeat the trick on the next prompt. | **[Step 6 Observed Runtime](../loop/06-observed-runtime.md)** bans service mocks: real containerized dependencies + one `correlation_id` JSONL trace expose missing outbound HTTP/SQL spans immediately. **[Step 4](../loop/04-layer1-ratchets.md) & [Step 9](../loop/09-bug-reinforcer.md)** replace prose coaxing with permanent zero-token AST bans and catalog checks. |
| **Dignity** *(judgment over babysitting)* | Engineers act as **"meat proxies"** carrying solitary accountability for opaque diffs while re-learning vendor prompt quirks every month. | Humans own Layer-0 intent, [`BDR.md` / `adr/`](../loop/02-intention-and-ledgers.md) trade-offs, and boundary escalations. Code is a disposable derivative serving a frozen human contract, verified by **[independent & specialized review models](../loop/07-layered-review.md)**. |
| **Satisfaction** *(craft & understanding)* | Pulling a generative slot machine all day leaves no durable mental model of *why* the system works. | Every merged commit pairs visual intent, explicit rationale, real runtime evidence, and three-door bug compounding — so the engineer (and repository) actually grows sharper over time. |

---

## Team shape is enabled, never required (`BDR-005`)

- **Solo & two-person execution:** Every technical stage of Intention Loop runs standalone with zero ceremony overhead. A solo engineer gets protected design flow on a visual HTML canvas, pre-build codebase grounding (`grill-intention`), zero-token Layer-1 ratchets, truthful correlation-ID runtime traces, independent/specialized review seats, and three-door bug compounding.

---

## Addressing the "one-person factory" trap in larger orgs

```mermaid
flowchart TD
  Up["Human Attention Upstream: Argue & Sign Rendered HTML Intention"] --> Gen["Agents Implement Within Narrow Module Boundaries"]
  Gen --> Filter["Automated Filtering: Layer-1 Linters + Runtime JSONL + Multi-Model Cells"]
  Filter -->|"Routine mechanical pass"| Merge["Merge Without Line-by-Line Human Diff Fatigue"]
  Filter -->|"Boundary conflict / high-risk Layer-5 seam"| Down["Human Attention Downstream: Review Only Escalated Decisions"]
```

Across larger organizations, teams are shrinking into isolated `1 PM + 1 Developer + Agents` seats — creating bus-factor-one fragility, approval fatigue (Faros 2026; Newman et al. 2026), vanishing junior apprenticeship (Bacchelli & Bird 2013 vs. 2026 telemetry), and solitary accountability for unread diffs (Alami et al., *ACM TOSEM*).

When scaling beyond solo work, **a self-organizing trio (3 engineers)** is the smallest unit that restores the social layer of software craft while coordinating around **two shared objects only**:

1. **Upstream — the rendered HTML intention:** Argued together on a commit-pinned preview URL before generation starts, restoring the shared whiteboard, peer reciprocity, and junior apprenticeship while change is cheap.
2. **Downstream — only the reviews that escalate:** Mechanical compliance stays in Layer-1 linters, isolated review cells, and Layer-4 runtime traces; humans spend their review budget (respecting Yegge's 3–4 hour cognitive cap and Feng et al.'s autonomy buffer) **only when a boundary conflict, contract change, or high-risk Layer-5 seam escalates**.

---

## Multi-squad seams in one shared repository (`BDR-016`)

Once four or five trios share one modular monorepo, classic OOP encapsulation and vertical slices prevent ~80% of parallel agent collisions — eliminating the central God-file switchboards (`routes.py`, `OrderService.ts`) that drive teams toward 1990s-style edit-time file locks. The remaining ~20% are **five genuine cross-squad seams**: (1) shared relational tables and migration ordering, (2) simultaneously evolving Layer-3 ports (`contracts/InvoicePort.ts`), (3) composition roots and shared registries, (4) zero-file Layer-4 runtime/DOM cascade budgets, and (5) Layer-0 temporal blindness across unmerged branches.

Keep parallel squads Git-deterministic without live file-lock daemons or cross-laptop uncommitted prompt-delta whispers through four rules:

1. **[Layer-1 vertical-slice ratchets](../loop/04-layer1-ratchets.md#vertical-slice-boundaries--anti-rigidity-ratchets-bdr-016):** Ban cross-slice internal imports (`slices/a/**` → `slices/b/**`), use additive timestamped migrations, and treat recurring file overlaps as an Open-Closed refactoring trigger.
2. **[Pre-build Draft Intention PRs (`#touched-contracts`)](../loop/02-intention-and-ledgers.md#optional-multi-team-hook-touched-contracts--pre-build-draft-intention-prs-bdr-016):** Open an intention-only Draft PR before Step-5 generation and point [`grill-intention`](../loop/03-ground-and-spike.md#multi-team-grounding-against-in-flight-draft-intention-prs-bdr-016) at `main` plus open `intention/*` Draft PRs so squads collide at the diagram in ten minutes.
3. **[20-line Contract-First seam commits](../loop/05-build-and-escalate.md#multi-team-contract-first-seams--slice-ownership-fences-bdr-016):** Merge agreed shared port/schema expansions to `main` first, then run slice builders in isolated worktrees guarded by an `ESCALATE_LAYER_0` fence on undeclared `contracts/` or `migrations/` edits.
4. **[Merge-queue runtime recomposition](../loop/08-misuse-and-recomposition.md#merge-queue-recomposition-for-parallel-branches-bdr-016):** Run `verify:runtime` correlation trace budgets and Layer-5 catalogs on combined `main + PR_A + PR_B` candidates to catch zero-file runtime and `360px` DOM collisions before landing.

---

## Four honest limits the method does not solve

1. **AI adoption alone is not the cause of burnout (DORA 2025):** Unbounded quotas without discretion and an unowned review budget are.
2. **Three people cannot sustain a 24/7 live on-call rotation:** A sustainable 24/7 pager requires at least **four engineers** who know the system (Hannah Foxwell).
3. **Top-down feature quotas turn a trio right back into a sweatshop.**
4. **Three humans still cannot line-read every raw generated diff** without Layer-1 ratchets and runtime filtering doing the heavy lifting first.
