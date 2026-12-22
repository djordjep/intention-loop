# Intention 003 — Multi-Team Parallel Seams Without Edit-Time File Locks

- **Status:** Active (merged — frozen; never edit after merge; open a new numbered file instead)
- **Date:** 2026-12-22
- **Decisions:** `BDR-016`, `BDR-005`, `BDR-006`, `BDR-010`

Practitioner questions from teams running parallel coding agents across shared repositories highlighted an explicit multi-team gap in `Intention 001..002`: while OOP encapsulation, Open-Closed vertical slices, and single-pass slice builds eliminate ~80% of file collisions that edit-time file-locking wrappers try to referee, **multiple squads shipping adjacent vertical slices in one monorepo** still collide across five genuine seams — shared relational tables/migrations, simultaneously evolving Layer-3 ports, composition roots, zero-file Layer-4 runtime/DOM cascade budgets, and temporal blindness across unmerged Layer-0 intentions. Solving those seams with pessimistic file claims or `300`-token live uncommitted scratchpad deltas couples branches to discarded experiments and still misses zero-file runtime deadlocks. This intention extends Steps 2, 3, 4, 5, and 8 with four Git-deterministic multi-team rules requiring zero external daemons or lock servers.

```mermaid
flowchart LR
  D1["1. Pre-Build Draft Intention PR (#touched-contracts)"] --> G["grill-intention Scans main + Open Draft Intention PRs"]
  G -->|"Shared port/table seam"| CF["2. Merge Tiny Contract-First / Expand-Schema PR to main"]
  G -->|"Disjoint slices"| ISO["3. Isolated Worktree Slice Builds + ESCALATE_LAYER_0 Fence on contracts/ & migrations/"]
  CF --> ISO
  ISO --> MQ["4. Merge Queue Runs Layer-4 Trace Budgets & Layer-5 Catalogs on Combined HEAD"]
```

## Goals

- Close **Layer-0 temporal blindness** across parallel squads by defining an optional `#touched-contracts` (`## Touched Contracts`) hook on intention pages and publishing intention-only Draft PRs *before* Step-5 code generation so `grill-intention` detects seam overlaps in minutes rather than after thousands of generated lines.
- Codify **two-step Contract-First seam commits** (merging a ~20-line agreed interface/port + additive expand-only schema PR to `main` before unleashing isolated parallel slice builders) while forbidding live cross-laptop uncommitted prompt-delta injection.
- Turn edit-time overlap detection from a timestamp race into an **architectural ownership rule** in Step 5: builder edits reaching outside the owned vertical slice into undeclared `contracts/` or `migrations/` trigger `ESCALATE_LAYER_0`.
- Require **merge-queue runtime recomposition** (Steps 6 & 8) on combined multi-PR candidates (`main + PR_A + PR_B`) so zero-file-overlap SQL query bursts, retry/timeout deadlocks, and `360px` DOM geometry collisions fail before landing.

## Non-Goals

- Requiring `#touched-contracts`, Draft Intention PRs, or merge-queue batching for solo developers or single-trio repositories (`BDR-005`).
- Introducing external lock servers, shared live agent session daemons, or non-Git coordination databases (`BDR-006`).
- Turning `README.md` into a multi-page manual (`BDR-004`).

## Constraints

- **`BDR-016`:** Multi-team coordination stays 100% Git-deterministic: vertical-slice import boundaries and additive migrations ratchet at Layer 1; `#touched-contracts` + pre-build Draft Intention PRs expose in-flight work at Layer 0; shared contracts land via tiny Contract-First commits; slice builders escalate (`ESCALATE_LAYER_0`) on undeclared shared-contract edits; merge queues recompose runtime traces on combined candidates.
- **`BDR-005`:** Solo and single-squad workflows incur zero mandatory ceremony — `#touched-contracts` remains optional unless a repository has concurrent squads or enforces slice-ownership hooks.
- **`BDR-006`:** Grounding against in-flight work uses standard Git branches / Git-host Draft PR metadata (`git fetch` / `gh pr list --draft`), never an external spec database.

## Touched Contracts

- `BDR.md` (`BDR-016`)
- `README.md` (Steps 2, 3, 5, 8 one-line pointers)
- `loop/02-intention-and-ledgers.md`, `loop/03-ground-and-spike.md`, `loop/04-layer1-ratchets.md`, `loop/05-build-and-escalate.md`, `loop/08-misuse-and-recomposition.md`
- `concepts/scaling-teams-and-craft.md` & `templates/intention/001-template.{html,md}`

## Journeys

### J1: Two squads detect an overlapping port at Layer 0 before code generation

1. **Given** Squad A opens Draft PR `#104` containing only `intention/041-volume-discounts.html` declaring `contracts/InvoicePort.ts` and `invoices` under `#touched-contracts`.
2. **When** Squad B drafts `intention/042-multi-currency-tax.html` and runs `grill-intention` against `main` plus open `intention/*` Draft PRs.
3. **Then** `grill-intention` flags the in-flight `InvoicePort` / `invoices` overlap before Squad B generates application code and recommends merging a tiny Contract-First / expand-only seam PR first.

### J2: Slice builder hits undeclared shared contract and escalates cleanly

1. **Given** Squad B's active intention owns `slices/tax/**` and does not declare write ownership over `contracts/InvoicePort.ts`.
2. **When** the Step-5 builder attempts to modify `contracts/InvoicePort.ts` to satisfy a local test.
3. **Then** the boundary gate refuses the silent edit and triggers `ESCALATE_LAYER_0` so the human seam owners amend the contract explicitly rather than improvising a workaround.

### J3: Zero-file runtime collision caught in the merge queue

1. **Given** `PR_041` (`slices/discounts/retry.ts`) and `PR_042` (`slices/tax/lookup.ts`) touch zero overlapping files and both pass branch checks individually against `main`.
2. **When** the merge queue runs `verify:runtime` trace budgets and Layer-5 catalogs against the combined candidate `main + PR_041 + PR_042`.
3. **Then** combined SQL-per-request budget overruns, timeout/retry deadlocks, or `360px` DOM overlaps fail deterministically before `main` advances.
