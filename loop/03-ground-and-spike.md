# Step 3 — Codebase Grounding & 15-Minute Agentic Spikes

[← Back to the single-page loop](../README.md)

**Source essay:** [*A spec database over MCP, or an intention log in Git?*](https://djordjepuzic.com/blog/posts/2026-12-01-spec-database-vs-intention-log/#5-two-ideas-from-hadfields-workflow-i-am-stealing-immediately)

---

```mermaid
sequenceDiagram
  actor H as Human Author
  participant G as grill-intention Skill
  participant R as Repo (Interfaces + BDR.md + adr/)
  participant S as Throwaway Spike Branch

  H->>G: Draft intention/NNN-slug.html
  G->>R: Cross-check contracts & Current/Open BDRs
  G-->>H: Surface hidden clashes & candidate decisions
  opt Empirical technical uncertainty
    H->>S: Run 15-min probe against live container / API
    S-->>H: Observed trace & hard limit
    Note over S: Delete spike branch
  end
  H->>R: Lock settled constraints into HTML + BDR.md + adr/
```

## Pre-build codebase grounding (`grill-intention`)

Adapted from Matt Pocock's `grill-me` workflow and Memex's `ground_spec` gate:

1. Point the grounding skill at the draft `intention/NNN-*.html` page *before* any builder agent writes production code.
2. Sub-agents inspect live repository interfaces, schemas, [`BDR.md`](02-intention-and-ledgers.md) (`Current` + `Open`), and `adr/`.
3. Surface hidden clashes and unmade architectural branches, interviewing the human in short rounds until no branch is left assumed.
4. Write settled decisions back into the active PR's intention page, `BDR.md`, and `adr/` prior to generation.

### Multi-team grounding against in-flight Draft Intention PRs (`BDR-016`)

When two squads run `grill-intention` against `main` five minutes apart, neither branch has merged yet — creating **Layer-0 temporal blindness** across unmerged work.

In multi-squad repositories, teams open an intention-only Draft PR declaring `#touched-contracts` ([Step 2](02-intention-and-ledgers.md#optional-multi-team-hook-touched-contracts--pre-build-draft-intention-prs-bdr-016)) before Step-5 code generation, and `grill-intention` inspects **`main` plus open `intention/*` Draft PRs** (`gh pr list --draft` / remote `intention/` branches):

- If an open Draft PR declares an overlapping port (`contracts/InvoicePort.ts`), relational table (`invoices`), or `#journeys` flow, surface the overlap immediately during grounding.
- Coordinate at the diagram in five minutes and merge a [tiny Contract-First / expand-only seam PR](05-build-and-escalate.md#multi-team-contract-first-seams--slice-ownership-fences-bdr-016) to `main` before generating isolated vertical slices — zero live file locks, zero external spec databases.

## 15-minute disposable agentic spikes

Adapted from Barrie Hadfield's *Which Ceremonies Survive*:

- When drafting or grounding hits an empirical unknown (third-party API quirk, SQL lock behavior, CSS/browser engine edge case), **never guess inside `BDR.md` or `adr/`**.
- Open a throwaway spike branch, give an agent 15–20 minutes to probe the live dependency or container, and observe the execution trace.
- **Delete the spike branch.** Record only the proven constraint in the active PR's intention page and `adr/`.
