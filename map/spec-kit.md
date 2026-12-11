# Spec Kit and Intention Loop

**Audience:** someone who already ran `specify init`, or is deciding whether to.

[Spec Kit](https://github.github.com/spec-kit/) is GitHub's open-source spec-driven development toolkit. It puts a phase workflow inside the coding agent you already use rather than shipping its own IDE, which makes it the most common SDD setup sitting in repositories today.

This page is a mapping, not a takedown. Intention Loop and Spec Kit agree on the expensive part: agents need intent written before code, and a private prompt is not a spec. They disagree about what happens to that intent after the build, how much machinery a change needs, and who is allowed to call the result done.

## The mapping

| Spec Kit | Intention Loop | Same job, different shape |
|---|---|---|
| `constitution.md` (project principles) | BDRs in [`BDR.md`](../loop/02-intention-and-ledgers.md) + ADRs + [Layer-1 linter config](../loop/04-layer1-ratchets.md) | Durable rules. Intention Loop splits *why* (ledgers) from *what* (a zero-token gate) instead of keeping both in prose the model re-reads. |
| `/speckit.clarify` (up to five questions, answers encoded into `spec.md`) | [`grill-intention` grounding pass](../loop/03-ground-and-spike.md) against the draft page | Resolve ambiguity before generation. Grounding also cross-checks live repo interfaces and `BDR.md`/ADRs, writing settled answers back into the page. |
| Per-feature `specs/NNN/spec.md` | PR-frozen [intention page](../loop/02-intention-and-ledgers.md) (`intention/NNN-*.html` or `.md`) | One proposal per substantial change. HTML gives a full visual canvas (or `.md` + Mermaid on a shared Git host); frozen on merge as history rather than revised to stay current. |
| `plan.md` + `tasks.md` | [Execution state only](../loop/05-build-and-escalate.md), when work is blocked or multi-day | Decomposition is optional. One agent holding the page and neighboring contracts is the default for coherent work. |
| `checklists/` (requirements-quality review) | Grounding pass + semantic `#goals` / `#journeys` on the page | Quality gates on the requirement, not on the code. Spec Kit's docs say custom checklists are reviewer-owned and must not be silently self-approved. Intention Loop agrees. |
| `/speckit.converge` | [Independent falsification](../loop/07-layered-review.md): isolated model + [observed runtime](../loop/06-observed-runtime.md) + [`misuse/` catalog](../loop/08-misuse-and-recomposition.md) | Both ask whether the code matches the artifacts. They differ on who is asking and what counts as evidence. |
| `specify` CLI + per-agent command pack | Opt-in skill files + plain Git + existing linters | Adopt cost. See below. |

## Pros and cons at a glance

| | Spec Kit | Intention Loop |
|---|---|---|
| **Adopt** | `+` One command, forced artifact trail, shared vocabulary | `+` Copy skill file(s); no CLI runtime, no per-agent pack to sync |
| | `-` Python + `uv`/`pipx` + CLI + per-agent command pack to maintain | `-` Nothing forces the page to exist; team discipline is the install dependency |
| **Day 0 (new feature)** | `+` Guided specify → plan → tasks, helpful for building planning muscle | `+` One visual page, one build; no decomposition tax on coherent changes |
| | `-` Markdown volume can exceed the change on routine work | `-` Assumes the author can frame a visual proposal (or use `intention-page` skill) |
| **Day 30+ (living system)** | `+` Documented evolving-specs process; `converge` is append-only | `+` PR-frozen pages never rot; `BDR.md` + `adr/` + linters are the only living rules |
| | `-` Currency of `spec.md` depends on continuous maintenance policy | `-` Full system contract view must be derived on demand when needed |
| **Review & proof** | `+` Reviewer-owned requirement checklists; `converge` catches missing tasks | `+` Separate model seat, real Docker/browser runtime traces, compounding `misuse/` catalog |
| | `-` `converge` shares the builder's interpretation and never executes the app | `-` Runtime logging and E2E harness must be wired per stack |
| **Best fit** | Vendor-maintained default, generated task lists, brownfield with zero artifact habit | Multi-agent portability, long-lived repos, teams whose bottleneck is verification & intent |

## Three real divergences

### 1. What a proposal artifact is for after merge

Spec Kit keeps per-feature `spec.md` as the artifact of record and documents [how to evolve it](https://github.github.com/spec-kit/how-to/evolving-specs.html): revised intent is made explicit in `spec.md`, then plan and tasks follow.

Intention Loop refuses that maintenance job ([spec rot vs. append-only logs](../concepts/spec-rot-and-intent-debt.md)). `intention/014-checkout-retry.html` records what was proposed and agreed for change `014`, frozen atomically on the commit that implemented it. Durable rules live in `BDR.md` and `adr/` with explicit supersession lines; settled mechanical rules graduate into Layer-1 linters.

### 2. Tasks as the default shape

Spec Kit runs `specify → plan → tasks → implement`. Intention Loop treats a plan as transient execution state, not a second oracle. When one capable agent can hold the full HTML intention and neighboring interfaces, splitting into `t-1..t-6` adds translation tax without improving design — and even when work is split along architectural seams, only assembled-system [recomposition](../loop/08-misuse-and-recomposition.md) verifies the journey.

### 3. Who calls it done

`/speckit.converge` assesses the codebase against `spec.md`, `plan.md`, and `tasks.md` and appends missing tasks until it reports `Converged`. That is a useful completeness check, not independent falsification: it reads the same prose in the same vendor session without executing the assembled runtime. Intention Loop pairs frozen expectations with an independent reviewer seat, correlation-scoped runtime/browser traces, and an adversarial `misuse/` catalog.

## Not mutually exclusive (migration path)

A team running Spec Kit can test Intention Loop without ripping anything out: keep `constitution` and `clarify`, freeze each feature proposal on merge (`intention/NNN-*.md` with Mermaid for zero workflow friction, or `intention/NNN-*.html` when spatial visual layout helps), move durable evolving rules into `BDR.md` + `adr/`, skip `tasks.md` on coherent single-pass changes, and treat `Converged` as *"ready for independent runtime falsification"* rather than *"verified."*
