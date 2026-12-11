# Step 9 — Atomic Merge & the Three-Door Bug Reinforcer

[← Back to the single-page loop](../README.md)

**Source essays:** [*An intention spec*](https://djordjepuzic.com/blog/posts/2026-11-13-intention-spec/) · [*Living specs rot; intentions compound*](https://djordjepuzic.com/blog/posts/2026-11-24-living-specs-rot-intentions-compound/#every-bug-used-to-get-a-test-now-it-locks-three-doors)

---

## Atomic Git merge

Merge the frozen `intention/NNN-*.html` page, `BDR.md` / `adr/` updates, derived code, `docker-compose.yml` / runtime updates, and provenance-tagged tests together. Once merged, `intention/NNN-*.html` is never edited in place ([Git determinism](../concepts/git-determinism.md)).

## Locking three doors on every escaped bug (`lock-three-doors`)

```mermaid
flowchart LR
  Pair["PR-Frozen intention/NNN-*.html + Escaped Bug Correlation Trace (.jsonl)"] --> Seam["Diagnose Exact Seam (What Was Meant vs What Ran)"]
  Seam --> D1["Door 1: Local Regression Test (with Intention / BDR provenance)"]
  Seam --> D2["Door 2: Sharper Gate (Layer-1 AST/Budget Rule or Layer x Lens Retriever)"]
  Seam --> D3["Door 3: New Permanent Catalog Entry (misuse/, owasp/, ops/, ...)"]
```

In classic engineering, *every bug got a test* — because if you threw away your specs, broken code and a stack trace were all you had left.

Because Intention Loop preserves the **PR-frozen `intention/NNN-*.html` + `BDR.md`/`adr/`** right alongside the **escaped bug's correlation trace**, post-mortem inspection reveals the exact seam between *what was meant* and *what ran*. Every escaped defect must upgrade **three places**:

1. **Door 1 — Codebase regression test:** Lock down the specific function, route, or state transition that failed (stamped with `Intention:` / `BDR-` provenance).
2. **Door 2 — Sharper verification gate:** Ask *which cell in the [review matrix](07-layered-review.md) missed this?* Prefer promoting a deterministic Layer-1 lint/AST/budget rule first; otherwise tighten the Layer-2/3/4 context retriever or specialized lens prompt so every future diff is checked for that class of flaw.
3. **Door 3 — New verification catalog entry:** When the defect came from an unexpected input sequence, auth boundary flaw, timing race, or partial outage, promote that scenario into the matching permanent catalog ([`misuse/`, `owasp/`, `ops-and-docs/`, etc.](08-misuse-and-recomposition.md)) so every future feature in the repository inherits the immunity automatically.
