# Contributing to Intention Loop

This repository specifies **Intention Loop (Intention Driven Delivery)** and dogfoods its own rules so `README.md` never becomes the kind of drifting living document the method argues against.

## Two paths for changes

1. **Clarifications, typos, examples, and porting notes (small PR):**
   - If your change makes an existing rule clearer, fixes an example, or adds stack-specific guidance under `porting/` without changing the normative behavior of the loop, open a regular pull request directly.

2. **Normative rule changes (Intention + BDR first):**
   - If your change alters, removes, or adds a stage rule, ledger invariant, or schema requirement:
     1. Add a new numbered intention page in `intention/NNN-short-slug.html` (or `.md`) from [`templates/intention/001-template.html`](templates/intention/001-template.html) / [`001-template.md`](templates/intention/001-template.md) and list it in `intention/index.html`.
     2. Propose the matching decision or supersession line in [`BDR.md`](BDR.md).
     3. Update [`README.md`](README.md) (the single-page projection of the current loop) and the relevant deep-dive page in `loop/`, `concepts/`, or `porting/` in the **same pull request**.

## Writing style

- Keep `README.md` compact enough to scan in one sitting: one numbered step per stage, hyperlinks to deep-dive files for detail.
- Prefer concrete artifacts, failure modes, and verifiable checks over abstract methodology prose.
- Be honest about limits and trade-offs (including where neighboring tools like Spec Kit or hosted spec databases are a better fit).
