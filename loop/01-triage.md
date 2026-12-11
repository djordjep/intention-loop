# Step 1 — Triage the Change

[← Back to the single-page loop](../README.md)

**Source essay:** [*An intention spec — workflow for the agentic dev cycle*](https://djordjepuzic.com/blog/posts/2026-11-13-intention-spec/)

---

## Core rule

Do not force every change through the heaviest artifact. **Specification**, **Intention**, and **Ticket** perform three distinct jobs:

```mermaid
flowchart TD
  Start["Incoming Change or Request"] --> Q1{"Clear defect, support bug, or small bounded fix?"}
  Q1 -->|"Yes"| Ticket["Ticket or Error-Log Artifact (Skip intention/*)"]
  Q1 -->|"No — complex, non-obvious, or spatial"| Intent["Author PR-Frozen Intention (intention/NNN-slug.{html,md})"]
  Q2["Client, Audit, or Cold Onboard Needs Full System Contract?"] -->|"On demand only"| Spec["Derive / Refresh Full Specification from Log + BDR.md + Tests"]
```

- **Ticket / Error Trace (skip the intention page):** Clear defects, support reports, and bounded routine fixes — including changes human hands can finish cleanly in five minutes ([protecting developer flow](../concepts/scaling-teams-and-craft.md)). Track them in an issue tracker or let an error-log artifact stand in directly as the oracle for Layer 0 and Layer 5.
- **Intention Page (`intention/NNN-slug.html` or `.md`):** One substantial, non-obvious, or spatial proposal where humans and agents need to align on boundaries, trade-offs, journeys, and non-goals before code exists.
- **Specification (derived on demand):** A full system or module contract view. Write a Day-0 spec if starting greenfield; after Day 30, derive or refresh the full contract view from the append-only intention log + [`BDR.md`](02-intention-and-ledgers.md) + tests whenever a client, auditor, or cold onboard earns its cost.

---

## Quick triage examples

| Change | Right path | Why |
|---|---|---|
| Off-by-one tax rounding bug with a stack trace | **Ticket / Error Trace** | Expected behavior is already settled; trace + regression test are the complete oracle. |
| Renaming a button label or fixing a 5-minute CSS padding typo | **Direct edit / Ticket** | Ceremony would cost 10× more than the change and break flow. |
| Adding idempotent checkout retries across UI, HTTP API, and Stripe webhook | **Intention Page (`014-checkout-retry`)** | Crosses trust and state boundaries; needs explicit non-goals, retry invariants (`BDR` / `ADR`), and end-to-end journeys. |
| Redesigning multi-tenant workspace permissions | **Intention Page (`015-tenant-rbac`)** | High security blast radius; requires upfront review before any agent touches routes or migrations. |
| External enterprise partner asks for current REST & webhook guarantees | **Derived Specification** | Project a fresh contract document from `BDR.md`, `adr/`, OpenAPI schemas, and passing Layer-5 tests. |

## Error-log ingestion vs. issue trackers

Automated observability pipelines can turn recurring runtime errors directly into self-contained bug artifacts (correlation trace + failing boundary) that feed straight into Layer-1..5 verification without human ticket grooming. User-facing issue trackers still earn their place for human-reported confusion, UX friction, and feature requests where the system did not throw an exception.
