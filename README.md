# Intention Loop (Intention Driven Delivery)

**The minimal, Git-native open specification for AI-native software delivery.**

> Write down only what cannot be observed. Enforce mechanically what is already settled. Observe everything that runs. Spend human judgment on intent and escalations.

Everything required to reproduce a change — **frozen human intent, derived code, deterministic checks, and containerized runtime** — lives in one Git commit ([Git determinism](concepts/git-determinism.md)). No spec database, no mandatory CLI wrapper, and no living Markdown tome that [rots by Day 30](concepts/spec-rot-and-intent-debt.md). The loop runs identically for a solo developer or a [self-organizing team](concepts/scaling-teams-and-craft.md).

---

## The Closed Loop (One Page)

```mermaid
flowchart TD
  S1["1. Triage: Ticket vs PR-Frozen Intention"] -->|"Routine fix"| S4["4. Layer-1 Zero-Token Ratchets"]
  S1 -->|"Substantial or spatial change"| S2["2. PR-Frozen Intention (HTML or MD) + BDR.md / ADR"]
  S2 --> S3["3. Codebase Grounding + 15-Min Throwaway Spikes"]
  S3 --> S4
  S4 --> S5["5. Asymmetric Build (Broad Context, Narrow Ownership)"]
  S5 -->|"Rule conflict: ESCALATE_LAYER_0"| S2
  S5 -->|"CONFORM_LOCALLY"| S6["6. Reproducible Runtime + 1 Correlation JSONL Log"]
  S6 --> S7["7. Independent & Specialized Multi-Model Review (Layers x Lenses)"]
  S7 -->|"Fixable local defect (max 3 rounds)"| S5
  S7 -->|"Contract conflict"| S2
  S7 --> S8["8. E2E Recomposition + Purpose-Scoped Catalogs (Misuse, OWASP, ...)"]
  S8 --> S9["9. Atomic Git Merge"]
  S9 -.->|"If a bug escapes in production"| R["Lock 3 Doors: Test + Linter/Review Cell + Catalog Entry"]
  R -.-> S4
  R -.-> S8
```

Every change enters at Step 1 and exits as an atomic Git commit whose evidence can be replayed. Follow any linked term for its normative specification and examples.

1. **[Triage the change](loop/01-triage.md)** — Separate three distinct jobs: a **ticket or error trace** tracks clear defects and small fixes (*skip the intention page*); an **intention page** proposes one substantial or spatial change; a **specification** is a full contract view derived on demand from the log + tests rather than maintained before every edit.
2. **[Author a PR-frozen intention & align the ledgers](loop/02-intention-and-ledgers.md)** — Draft a numbered proposal (`intention/014-checkout-retry.html` or `.md`) holding diagrams, constraints, non-goals, named user journeys, and (in multi-team repos) optional [`#touched-contracts`](loop/02-intention-and-ledgers.md#semantic-hooks-for-agents-and-runners) opened early as an intention-only Draft PR (`#goals`, `#non-goals`, `#journeys`, `J1..Jn`) — **[format is optional](loop/02-intention-and-ledgers.md#format-is-optional-html-visual-canvas-vs-markdown)**: static HTML serves as a rich human-centric visual canvas (reviewed via commit-pinned preview URL), while Markdown + Mermaid works natively when a team shares one Git host and already sees the same rendered picture — synced across three write-paths with [`BDR.md`](loop/02-intention-and-ledgers.md#bdr-and-adr-ledgers) (Business Decision Records) and `adr/` (Architecture Decision Records) so retired rules are explicitly superseded instead of creating [Intent Debt](concepts/spec-rot-and-intent-debt.md#intent-debt).
3. **[Ground against the codebase & run 15-minute spikes](loop/03-ground-and-spike.md)** — Before generating application code, run a pre-build grounding pass (`grill-intention`) that cross-checks the draft proposal against live module interfaces, `BDR.md`, `adr/`, and (in multi-team repos) [open `intention/*` Draft PRs](loop/03-ground-and-spike.md#multi-team-grounding-against-in-flight-draft-intention-prs-bdr-016) to surface hidden candidate decisions or parallel seam overlaps; if technical reality is uncertain, run a **15-minute disposable agentic spike** on a throwaway branch, observe the real trace, delete the branch, and record only the proven constraint.
4. **[Ratchet settled rules at Layer 1 (zero tokens)](loop/04-layer1-ratchets.md)** — Treat every agent session like a fast transient open-source contributor: graduate settled syntax, types, [vertical-slice import boundaries & additive migrations](loop/04-layer1-ratchets.md#vertical-slice-boundaries--anti-rigidity-ratchets-bdr-016), merge-base frozen-intention checks, gitignore-aware secret scans, design tokens, and [adaptive CSS primitives](loop/04-layer1-ratchets.md#adaptive-css-and-token-gates) (`clamp()`, Grid/Flex, logical properties, `dvh`, zero magic pixel offsets) out of prose prompts into millisecond compiler/linter gates — using [brownfield baseline bootstrapping](loop/04-layer1-ratchets.md#brownfield-baseline-bootstrapping) across all files touched since the merge-base to quarantine legacy debt without freezing older repos.
5. **[Build as a derivative with asymmetric context & in-loop escalation](loop/05-build-and-escalate.md)** — Treat code as a disposable derivative of the frozen intention: give builders **broad relevant context** (the original intention page — never a paraphrased Markdown telephone game or uncommitted cross-laptop scratchpad stream — plus neighboring contracts and active BDR/ADRs) with **narrow architectural write ownership** (defaulting to one pass for coherent work, merging [tiny Contract-First seam PRs](loop/05-build-and-escalate.md#multi-team-contract-first-seams--slice-ownership-fences-bdr-016) before parallel slice builds, and using task DAGs only as replaceable execution state), while local hooks/MCP enforce **two exits only** on constraint or undeclared `contracts/` conflicts: *conform locally* (Layers 1–4) or *escalate upward* (`ESCALATE_LAYER_0`) to amend the intention and ledgers.
6. **[Execute in a reproducible runtime with a single correlation log](loop/06-observed-runtime.md)** — Split [CAFE(S) context fidelity](concepts/cafes-context-split.md) cleanly between human-written intent and machine-observed reality: run real dependencies without service mocks ([Regime 1](loop/06-observed-runtime.md#regime-1-instrumented-docker-monorepo-16-services): Docker Compose or multi-instance shared-store processes in Git for 1–6 services; [Regime 2](loop/06-observed-runtime.md#regime-2-remocal-cluster-bridge-10-services): isolated cluster bridge for 10+ services), propagate full trace context (`correlation_id`, `intention_ref`, optional `run` signature) across HTTP, queued jobs, and SQL into a structured JSONL digest with HTTP status histograms, and — when the project has a web UI — observe **real browser engines via Playwright + CDP** (computed DOM geometry, JS CPU long tasks, listener/memory leaks, and asset budgets — never flaky OS-font pixel diffs).
7. **[Falsify independently across Layers × Lenses with dynamic specialized models](loop/07-layered-review.md)** — Eliminate builder self-grading and [single-vendor blind spots ("one horse, two seats")](loop/07-layered-review.md#model-independence-and-specialized-routing) by running narrow, [Parnas-isolated review prompts](loop/07-layered-review.md#parnas-information-hiding-for-prompts) across **[Layers 0–5 × 4 Lenses](loop/07-layered-review.md#the-layers--lenses-matrix)** (Correctness, Security, History, Reversibility) over the full `merge-base..HEAD` diff using models **prefix-insensitively distinct from the generator** — assignable at runtime via a **24h-cached 1-call 3-tier selector** over live `GET /models` (`leaf_fast`, `general`, `security_deep`), checkpointing cells for partial-run resume, degrading missing artifacts, timeouts, or invalid replies to `UNVERIFIED` (never `PASS`), deduplicating upward findings at their origin cell, logging [per-box (`layer × lens`) token/spend & defect-yield telemetry](loop/07-layered-review.md#partial-run-checkpointing--per-box-layer--lens-effectiveness-ledger-bdr-015) to expose generator blind spots over time, capping loops at three rounds, and stamping [Day-90 reverse provenance](loop/07-layered-review.md#day-90-reverse-provenance-in-tests) (`Intention: intention/014-... | BDR-019`) on tests.
8. **[Recompose end-to-end & replay purpose-scoped verification catalogs](loop/08-misuse-and-recomposition.md)** — Because locally valid tasks and zero-file-overlap parallel PRs can still fail at their seams, verify the **assembled system** (including [merge-queue runtime recomposition](loop/08-misuse-and-recomposition.md#merge-queue-recomposition-for-parallel-branches-bdr-016) across combined multi-team PRs) against three questions together (*Intention + Observed Runtime + E2E Use*), replaying the intention's happy journeys plus **expandable, purpose-scoped Layer-5 catalogs** ([`misuse/`](loop/08-misuse-and-recomposition.md#modular-purpose-scoped-catalogs) for UI/timing/state chaos, `owasp/` for auth/injection/rate abuse, `ops-and-docs/` for multi-worker lease fencing, timeout reconciliation, crash parking & migrations, or domain compliance packs — enabling only the catalogs that match the project's surface).
9. **[Merge atomically — and lock three replay-proven doors on every escaped bug](loop/09-bug-reinforcer.md)** — Merge the frozen intention, `BDR.md`/ADR updates, code, migrations/runtime config, and tests as one deterministic Git commit (never mutating merged `014-*` pages past the merge-base; future work opens `027-*`); whenever a bug escapes to production, pair its correlation trace with the original intention page to upgrade **three places at once** — (1) an isolated regression test, (2) a sharper Layer-1 rule or Layer×Lens check, and (3) a permanent catalog entry — [mechanically proven by replaying `pre-fix.patch`](loop/09-bug-reinforcer.md#mechanical-proof-by-pre-fix-replay-bdr-014).

---

## Minimal Footprint in a Repository

Adopting the full loop adds plain files in Git — zero external databases or mandatory daemons:

- `intention/index.html` (or `index.md`) + `intention/NNN-<slug>.{html,md}` — Catalog and PR-frozen proposals ([HTML template](templates/intention/001-template.html) · [Markdown template](templates/intention/001-template.md)).
- `BDR.md` (+ `BDR-HISTORY.md` once split) — Binding Business Decision Records (`Current` / `Open` / `Superseded`) ([template](templates/BDR.md)).
- `adr/ADR-NNN-<slug>.md` — Technical Architecture Decision Records ([template](templates/adr/ADR-000-template.md)).
- `misuse/` (and/or purpose-scoped catalogs like `owasp/`) — Growing Layer-5 adversarial, security & seam suites matched to project type ([starter catalogs](templates/misuse/README.md)).
- Existing stack linters, test runner, `docker-compose.yml`, and `.logs/runs/<correlation-id>.jsonl` (gitignored transient digests).
- Opt-in agent skills ([`intention-skills`](https://github.com/djordjep/intention-skills) companion repo) + one check line in `AGENTS.md`.

---

## Deep-Dive Index

### Foundations & Concepts
- **[Git Determinism (`intent + code + runtime`)](concepts/git-determinism.md)** — Why freezing the proposal, derived code, and containerized runtime on one commit is the backbone of replay and diagnosis.
- **[Spec Rot, Append-Only Logs & Intent Debt](concepts/spec-rot-and-intent-debt.md)** — Why Day-30 living `SPEC.md` files rot or erase history, and how append-only intentions + superseding ledgers compound.
- **[`CAFE(S)` & the Context Fidelity Split](concepts/cafes-context-split.md)** — Mapping Clarity, Actionability, Fidelity, Efficiency, and `(S)` Security across written human intent vs. observed execution.
- **[Craft Joy, Human Needs & Scaling (Solo → Trio → Squad)](concepts/scaling-teams-and-craft.md)** — Protecting human flow, trust, dignity, and craft satisfaction (answering the "three hours coaxing a faked service call" trap) from solo work up to self-organizing trios and teams.

### Building & Porting Implementations
- **[Porting Guide (Any Language / Stack)](porting/README.md)** — Concrete contracts for implementing a compliant correlation logger, runtime verifier, and layered reviewer in JS/TS, Python, Go, Rust, or .NET.
- **[Correlation Trace Span Schema](porting/trace-span.schema.json)** — Normative JSONL span structure across browser, HTTP, worker, and DB boundaries.
- **[Review Verdict & Preflight Schema](porting/review-verdict.schema.json)** — Normative cell statuses (`PASS` | `FAIL` | `ESCALATE` | `UNVERIFIED`), per-cell model routing, and escalation payloads.

### Comparisons & Ecosystem
- **[GitHub Spec Kit vs. Intention Loop](map/spec-kit.md)** — Detailed mapping, pros/cons, and migration path for teams using `specify init`.
- **[Hari Krishnan IDD / OpenSpec vs. Intention Loop](map/idd-hari-krishnan.md)** — Adjacent intent-driven work to acknowledge when promoting (shared diagnosis; freeze-vs-authoritative-spec and falsification forks).
- **[MCP Spec Databases (Memex) vs. Git-Native Loop](map/spec-databases.md)** — Trade-offs between hosted Postgres/`pgvector` spec servers and atomic Git branches.
- **Companion repositories:** [`intention-skills`](https://github.com/djordjep/intention-skills) (modular opt-in agent skills) · [`intention-loop-js`](https://github.com/djordjep/intention-loop-js) (working Node 24 TS + Playwright/CDP closed-loop reference app and harness).

---

## Contributing & Dogfooding

This specification dogfoods its own rules (`BDR.md` and `intention/`). Small typo fixes and clarifications go straight to a pull request; substantive changes to loop rules start with an intention page and a `BDR.md` entry. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

Licensed under [MIT](LICENSE).
