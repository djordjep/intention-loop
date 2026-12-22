# Step 2 — PR-Frozen Intention & Decision Ledgers

[← Back to the single-page loop](../README.md)

**Source essays:** [*An intention spec*](https://djordjepuzic.com/blog/posts/2026-11-13-intention-spec/) · [*Living specs rot; intentions compound*](https://djordjepuzic.com/blog/posts/2026-11-24-living-specs-rot-intentions-compound/)

---

## PR-frozen lifecycle (what is non-optional)

- **Editable on the branch, frozen at the merge-base (`BDR-010`, `BDR-012`):** Mechanically, "frozen" means **present at the merge-base with the integration branch** (`git merge-base HEAD origin/main`). Any intention page that already existed at the merge-base fails Layer 1 if modified, renamed, or deleted. A page added on the current feature branch (along with `intention/index.{html,md}`) remains freely editable in place across grounding, spikes, multi-commit builds, and review escalations until the PR merges as [one atomic package](09-bug-reinforcer.md#atomic-git-merge). Once on `main`, `014` is **immutable history** paired forever with that commit's derived code and runtime ([Git determinism](../concepts/git-determinism.md)); later changes open `intention/027-...` and update status in `intention/index.{html,md}`.
- **No chat dumps in the proposal:** Discord, Slack, or call transcripts never go into the page; distill them into `BDR.md` or `adr/` first.

## Format is optional: HTML visual canvas vs. Markdown

The **lifecycle and semantic structure** of an intention are load-bearing; the **file format** is an adopter choice (`BDR-010`):

| Format | Why & when to pick it | Review surface |
|---|---|---|
| **Static HTML (`intention/NNN-*.html`)** *(default human-centric canvas)* | Spatial UI/UX proposals, side-by-side wireframes + SVG diagrams beside prose, exact layout independent of any Git host's stylesheet ([template](../templates/intention/001-template.html)). | Publish to a **commit-pinned static preview URL** so reviewers argue the rendered picture rather than raw tags. |
| **Markdown + Mermaid (`intention/NNN-*.md`)** *(zero-setup Git-native option)* | Backend/API/CLI proposals, or teams standardized on a single Git host (GitHub, GitLab) where everyone already sees the exact same rendered Markdown + Mermaid diagrams natively inside PR diffs ([template](../templates/intention/001-template.md)). | Native Git-host PR rich diff / rendered view — zero preview-hosting setup required. |

Both formats obey the exact same rule: **PR-scoped and frozen on merge**, never mutated into a living `SPEC.md`.

## Semantic hooks for agents and runners

To make proposals deterministic for both human eyes and automated Layer-0 / Layer-5 tools (and to guide skills assisting in page creation), every page exposes four standard sections and named journey IDs (`J1`, `J2`, ...):

- **In HTML (`001-template.html`):** `id="goals"`, `id="non-goals"`, `id="constraints"` (with `data-bdr="BDR-NNN"` / `data-adr="ADR-NNN"`), and `id="journeys"` containing `<article data-journey="J1">` — plus optional `id="touched-contracts"` in multi-team repositories (`BDR-016`).
- **In Markdown (`001-template.md`):** `## Goals`, `## Non-Goals`, `## Constraints` (citing `BDR-NNN` / `ADR-NNN` inline), and `## Journeys` containing `### J1: <Title>` — plus optional `## Touched Contracts` in multi-team repositories (`BDR-016`).

Layer-5 runners execute each journey and cite it in correlation logs and test provenance (`intention/014-checkout-retry.html#J1` or `intention/014-checkout-retry.md#j1`).

### Optional multi-team hook: `#touched-contracts` & pre-build Draft Intention PRs (`BDR-016`)

In solo and single-squad repositories, the four core sections above suffice. When multiple squads work concurrently in one shared repository:

- Add `id="touched-contracts"` / `## Touched Contracts` listing any shared Layer-3 ports/interfaces (`contracts/InvoicePort.ts`), relational tables/migrations (`invoices`), or shared catalogs this change expects to touch.
- Open a lightweight **intention-only Draft PR** right after Step 2/3 *before* unleashing Step-5 code generation so neighboring squads running [`grill-intention`](03-ground-and-spike.md#multi-team-grounding-against-in-flight-draft-intention-prs-bdr-016) spot shared-seam overlaps at the diagram in minutes rather than after thousands of generated lines.

## BDR and ADR ledgers

```mermaid
flowchart LR
  Call["1. Client / Product Call"] -->|"Approve BDR first"| BDR["BDR.md (BDR-NNN)"]
  BDR -->|"Cited by"| Page["Active PR: intention/NNN-slug.{html,md}"]
  Owner["2. Idea Owner Draft"] --> Page
  Page -->|"Distill & approve"| BDR
  Page -->|"If structure moves"| ADR["adr/ADR-NNN-slug.md"]
  Limit["3. Technical Limit / Spike"] --> ADR
  ADR -->|"Cited by"| Page
  Page -->|"Reviewed as rendered view"| Merge["Frozen together on PR Merge"]
```

- **`BDR.md` (Business Decision Records):** Product and domain rules (`## Current`, `## Open`, `## Superseded`), numbered sequentially (`BDR-001 | YYYY-MM-DD | decision|constraint|question | ... | from: ...`). Splits older superseded entries into `BDR-HISTORY.md` once `Current` + `Open` exceed 150 lines so agent context stays compact.
- **`adr/ADR-NNN-slug.md` (Architecture Decision Records):** Technical and structural choices.
- **Three write-paths keeping proposal and ledgers aligned:**
  1. *Client / product call moved intent* → approve `BDR.md` line first → author/update active PR intention citing `BDR-NNN` (and `ADR-NNN` if structure moves).
  2. *Idea owner leads visually/directly* → draft active PR intention first → extract and approve matching `BDR.md` / `adr/` lines before merge.
  3. *Implementation discovers a hard technical limit* → record `ADR-NNN` → update active PR intention citing `ADR-NNN` (plus `BDR.md` if product promise changed).
- **`AGENTS.md` check line:** Instruct agents to read `BDR.md` (`Current` and `Open`) in full before changing scope or behavior, and scan `Superseded` / `BDR-HISTORY.md` newest-first only when checking historical rationale.
