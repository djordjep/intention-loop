# Spec Rot, Append-Only Logs & Intent Debt

[← Back to the single-page loop](../README.md)

**Source essay:** [*Living specs rot; intentions compound*](https://djordjepuzic.com/blog/posts/2026-11-24-living-specs-rot-intentions-compound/)

---

## Day-0 specs vs. Day-30 reality

```mermaid
flowchart LR
  D0["Day 0: Baseline Contract"] --> T1["Path A: Living SPEC.md -> Rots on hotfixes or erases history via overwrite"]
  D0 --> T2["Path B: Throwaway Specs -> Deleted after merge -> Creates Intent Debt"]
  D0 --> T3["Path C: Append-Only intention/NNN-*.html + Superseding BDR.md/adr/ -> Compounds"]
  T3 -.->|"Projected on demand"| Derived["Fresh Contract Spec (when audit / client needs it)"]
```

- **Day-0 specs earn their keep:** When nothing runs yet, writing a coherent baseline contract prevents thrashing.
- **Day-30 living `SPEC.md` faces two losing paths:**
  1. *Drift or deletion:* Teams skip updating a 40-page Markdown tome during urgent fixes, so it rots and lies to future agents — or they delete throwaway specs after merge, leaving behind tests that assert *what* runs today without recording *why* an odd guardrail existed.
  2. *Overwrite-in-place ("spec-first"):* Disciplined editing of a single `SPEC.md` erases transition history into noisy `git log -p` prose diffs that waste agent context windows.

## Intent Debt

Coined by Margaret-Anne Storey (*ACM Queue*): the unrecorded rationale, rejected alternatives, and domain constraints a team carries in its head until an agent touches the module, mistakes a load-bearing constraint for dead code, and "cleans it up." In the [review matrix](../loop/07-layered-review.md#the-layers--lenses-matrix), an empty **History** lens is Intent Debt arriving on the invoice.

## Event-sourcing for product and architectural intent

Database engineering solved overwrite-vs-rot decades ago: **stop mutating one state row in place; append immutable events and maintain a compact current-rules projection**.

- `intention/NNN-*.html` = immutable proposal event (never rots because `014` never claims to describe the whole system six months later).
- `BDR.md` + `adr/` = compact durable rule ledgers with explicit supersession lines.
- Full system specification = a derived view projected on demand from the log + ledgers + tests whenever an external contract view is needed.
