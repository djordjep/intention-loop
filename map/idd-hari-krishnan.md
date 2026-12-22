# Hari Krishnan's Intent-Driven Development (IDD / OpenSpec) and Intention Loop

**Audience:** engineers reading *Spec-Driven Development: Engineering with Intent*, running [OpenSpec](https://github.com/Fission-AI/OpenSpec), or comparing intent-first workflows alongside [GitHub Spec Kit](spec-kit.md).

Hari Krishnan's writing and talks on **Intent-Driven Development (IDD)** and **OpenSpec** start from the exact same diagnosis that produced **Intention Loop (Intention Driven Delivery)**: vibe coding breaks down once context compacts, unwritten chat agreements evaporate, and no human or agent retains a durable mental model of *why* the system behaves the way it does.

This page maps where the two approaches converge and the three structural design choices where they intentionally fork.

## Shared diagnosis

Both approaches agree on seven load-bearing habits:

- **Operationalize intent outside chat:** Private prompt threads are not specifications; durable intent belongs in versioned repository artifacts and executable tests.
- **Clarify *what* before synthesizing *how*:** Separate human intent and boundary grounding from mechanical code generation.
- **Interview and ground up front:** Surface unstated policy calls (audit logging, failure semantics, tenant scope) before an agent touches fourteen files.
- **Treat defects as missing intent or missing gates:** Resist hotpatching generated code when the underlying contract or test harness left an invariant implicit.
- **Multi-model / adversarial review with human escalation:** Do not let the authoring session silently self-approve every trade-off.
- **Just-in-time brownfield characterization:** Characterize legacy seams as you touch them (Michael Feathers-style) rather than stalling for a six-week monolith rewrite.
- **Skip ceremony on throwaway prototypes:** Short-lived spikes and five-minute fixes do not need full proposal machinery ([Step 1 Triage](../loop/01-triage.md)).

## Three structural forks

| Design Question | IDD / OpenSpec-style Workflows | Intention Loop (Intention Driven Delivery) |
|---|---|---|
| **1. What happens to the spec after merge?** | **Spec-anchored / living authoritative spec:** Change deltas merge back into a continuously maintained specification of current system state. | **[PR-frozen append-only intentions](../loop/02-intention-and-ledgers.md) (`BDR-010`, `BDR-012`):** `intention/NNN-*` freezes at the merge-base forever; evolving business/technical rules live only in superseding [`BDR.md` / `adr/`](../concepts/spec-rot-and-intent-debt.md) lines and [Layer-1 zero-token linters](../loop/04-layer1-ratchets.md). |
| **2. Are task lists mandatory?** | **Central task breakdown:** Explicit task lists coordinate sub-agent execution and session resumption. | **[Optional execution state](../loop/05-build-and-escalate.md):** Default to a single coherent build pass over the rendered intention + neighboring contracts; introduce task DAGs only when blocked or spanning handoffs. |
| **3. What counts as independent falsification?** | **Harness constraints + model councils:** Structured spec formats, edit boundaries, and multi-model Markdown critique notes. | **[Vendor-separated runtime falsification](../loop/07-layered-review.md) (`BDR-011`, `BDR-015`):** `GENERATOR_FAMILY` vendor exclusion before preflight, `UNVERIFIED` (never `PASS`) on missing evidence or timeouts, [single-correlation live runtime/CDP traces](../loop/06-observed-runtime.md), and [replay-proven three-door bug reinforcement](../loop/09-bug-reinforcer.md) (`BDR-014`). |

## Borrowing across both

Teams using OpenSpec or an IDD delta workflow can adopt pieces of Intention Loop incrementally without replacing their repository layout:

1. Graduate recurring spec prose into **zero-token Layer-1 static gates** (`verify:layer1`) with brownfield merge-base unquarantine (`BDR-012`).
2. Add **single-correlation JSONL runtime traces** ([`trace-span.schema.json`](../porting/trace-span.schema.json)) so verification checks observed database/worker/DOM behavior rather than mocked unit tests.
3. Enforce **`GENERATOR_FAMILY` vendor separation** and **`UNVERIFIED` capability honesty** ([`review-verdict.schema.json`](../porting/review-verdict.schema.json)) in automated review passes.
