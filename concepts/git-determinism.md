# Git Determinism (`Intent + Code + Runtime`)

[← Back to the single-page loop](../README.md)

---

## Core thesis

A version tag or commit hash in Git should reproduce a **deterministic outcome**, not merely store application source lines while the proposal lives in Notion/Postgres and the runtime lives on an unversioned server.

```mermaid
flowchart TD
  Commit["Single Atomic Git Commit / Tag"] --> I["Frozen Human Intent: intention/NNN-*.html + BDR.md + adr/"]
  Commit --> C["Derived Application Code"]
  Commit --> E["Containerized Environment: Dockerfile + docker-compose.yml"]
  Commit --> V["Verification Gates: Layer-1 Configs + Provenance Tests + Active Catalogs"]
  I & C & E & V --> Out["Deterministic Replay, Regeneration & Post-Mortem Diagnosis"]
```

In **Intention Loop**, four artifacts travel together atomically on the branch and freeze together on merge:

1. **Frozen human intent (`intention/NNN-*.html` + `BDR.md` + `adr/`):** What we proposed, which journeys were promised, and why trade-offs were accepted at that exact moment.
2. **Derived application code:** Treated as a replaceable derivative generated from the frozen intention.
3. **Versioned containerized environment & forward schema migrations (`Dockerfile` + `docker-compose.yml` + numbered migrations):** Pins service topologies, forward-only database migrations (upgrading existing state deterministically while read-only `doctor` probes verify schema currency without mutating data), shared-store coordination state across replicas (`BDR-013`), and system dependencies inside Git ([Regime 1 runtime](../loop/06-observed-runtime.md#regime-1-instrumented-docker-monorepo-16-services)).
4. **Provenance-tagged verification (`tests` + catalogs + Layer-1 configs):** Exact deterministic gates and adversarial journeys certifying that commit.

## What atomic Git determinism buys

- **Zero branch-geometry drift:** `git checkout`, `git bisect`, or `git revert` moves intent, rules, environment, and code back or forward in lockstep — avoiding the external-database desynchronization where reverting a code branch leaves mutated shared spec clauses behind.
- **Model replay & regeneration:** Check out any historical commit, keep `intention/014-*.html` + `docker-compose.yml` + active catalogs fixed, and ask a newer model to regenerate a cleaner implementation derivative against the exact frozen oracle.
- **Exact post-mortem pairing:** Months later, an escaped production trace maps back to the exact commit SHA holding the frozen visual proposal that introduced the behavior.
