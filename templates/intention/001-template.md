# Intention 001 — [Short Proposal Title]

- **Status:** Draft on PR *(freezes on merge — never edit after merge; open a new numbered file instead)*
- **Date:** YYYY-MM-DD
- **Decisions:** `BDR-001`, `ADR-001`

One-paragraph problem statement and why this change exists now.

```mermaid
flowchart LR
  Caller["Caller / User"] --> Boundary["Changed Module Boundary"]
  Boundary --> Store["Real Store / Dependency"]
```

## Goals

- Explicit positive outcome 1.

## Non-Goals

- Explicit boundary that must NOT move in this change.

## Constraints

- **`BDR-001`:** Product or business invariant this implementation must obey.
- **`ADR-001`:** Technical, latency, or architectural boundary constraint.

<!-- Optional in multi-team repos (BDR-016): list shared ports/tables before opening a pre-build Draft PR
## Touched Contracts

- `contracts/ExamplePort.ts`
- `migrations/` (`example_table`)
-->

## Journeys

### J1: Primary happy path

1. **Given** initial state...
2. **When** actor performs action...
3. **Then** observable outcome in UI / API and `.logs/runs/<correlation_id>.jsonl`...
