# Step 9 — Atomic Merge & the Three-Door Bug Reinforcer

[← Back to the single-page loop](../README.md)

**Source essays:** [*An intention spec*](https://djordjepuzic.com/blog/posts/2026-11-13-intention-spec/) · [*Living specs rot; intentions compound*](https://djordjepuzic.com/blog/posts/2026-11-24-living-specs-rot-intentions-compound/#every-bug-used-to-get-a-test-now-it-locks-three-doors)

---

## Atomic Git merge

Merge the complete PR package atomically: the newly frozen `intention/NNN-*.{html,md}` page, updated `intention/index.{html,md}`, `BDR.md` / `adr/` entries, derived application code, numbered schema migrations + `docker-compose.yml` / runtime updates, provenance-tagged tests, and any new catalog entries. Once present at `main` (the merge-base of future branches, `BDR-012`), `intention/NNN-*` is never edited in place ([Git determinism](../concepts/git-determinism.md)).

## Locking three doors on every escaped bug (`lock-three-doors`)

```mermaid
flowchart LR
  Pair["PR-Frozen intention/NNN + Escaped Bug Trace (.jsonl) + pre-fix.patch"] --> Seam["Diagnose Exact Seam (What Was Meant vs What Ran)"]
  Seam --> D1["Door 1: Isolated Regression Test (with Intention / BDR provenance)"]
  Seam --> D2["Door 2: Sharper Gate (Layer-1 AST/Budget Rule or Layer x Lens Retriever)"]
  Seam --> D3["Door 3: New Permanent Catalog Entry (misuse/, owasp/, ops/, ...)"]
  D1 & D2 & D3 --> Proof["Replay Proof: All 3 FAIL on pre-fix.patch & PASS on HEAD"]
```

In classic engineering, *every bug got a test* — because if you threw away your specs, broken code and a stack trace were all you had left.

Because Intention Loop preserves the **PR-frozen `intention/NNN-*` + `BDR.md`/`adr/`** right alongside the **escaped bug's correlation trace**, post-mortem inspection reveals the exact seam between *what was meant* and *what ran*. Every escaped defect must upgrade **three places**:

1. **Door 1 — Codebase regression test:** Lock down the specific function, route, or state transition that failed (stamped with `Intention:` / `BDR-` provenance). **Must fail when executed in isolation** against the pre-fix code — running only inside a full suite can hide ordering-dependent passes.
2. **Door 2 — Sharper verification gate:** Ask *which cell in the [review matrix](07-layered-review.md) missed this?* Prefer promoting a deterministic Layer-1 lint/AST/budget rule first; otherwise tighten the Layer-2/3/4 context retriever or specialized lens prompt so every future diff is checked for that class of flaw.
3. **Door 3 — New verification catalog entry:** When the defect came from an unexpected input sequence, auth boundary flaw, timing race, or partial outage, promote that scenario into the matching permanent catalog ([`misuse/`, `owasp/`, `ops-and-docs/`, etc.](08-misuse-and-recomposition.md)) so every future feature in the repository inherits the immunity automatically.

### Mechanical proof by pre-fix replay (`BDR-014`)

A door that only exists on paper — or passes whether or not the defect is present — is **unproven**. Store a minimal `pre-fix.patch` alongside the incident bundle (or reference the pre-fix commit) so the `reinforce` check mechanically verifies in an isolated scratch tree that:
- Applying `pre-fix.patch` makes **Door 1** (run alone), **Door 2**, and **Door 3** **fail**; and
- Clean `HEAD` makes all three doors **pass**.

Until both halves hold, the harness reports the reinforcement bundle as `UNPROVEN` rather than locked.
