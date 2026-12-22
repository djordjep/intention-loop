# Step 4 — Layer-1 Zero-Token Ratchets & Brownfield Bootstrapping

[← Back to the single-page loop](../README.md)

**Source essays:** [*One reviewer per layer*](https://djordjepuzic.com/blog/posts/2026-10-27-one-reviewer-per-layer/) · [*Closing the loop on intention specs*](https://djordjepuzic.com/blog/posts/2026-11-28-closing-the-loop-on-intention-specs/)

---

## Open-source hygiene for transient agent sessions

Every coding-agent run behaves like a fast, literal-minded transient contributor with zero memory between sessions. Point an LLM at a file containing three competing conventions and it reproduces the amalgam at 10x speed.

- **Rule:** Settled rules must graduate out of prose (`CLAUDE.md` / `AGENTS.md`) and out of vector search into **deterministic Layer-1 static gates** (compilers, typecheckers, `.editorconfig`, `eslint`, `stylelint`, architectural import-boundary checks, secret scanners) that run in milliseconds for **zero model tokens**.

## Brownfield baseline bootstrapping

```mermaid
flowchart LR
  Legacy["Messy Brownfield Codebase"] --> Scan["1. Scan & Bootstrap Baseline Contract"]
  Scan --> Quar["2. Quarantine Legacy Exceptions"]
  Scan --> Gate["3. Strict Layer-1 Zero-Token Gate"]
  Diff["New Agent Diff"] --> Gate
  Gate -->|"Violation"| Block["Instant Local Reject (0 LLM tokens)"]
  Gate -->|"Clean"| Next["Ratchet Codebase Forward"]
```

Turning strict linters onto a four-year-old commercial repository dumps thousands of errors and gets turned right back off.

1. Scan the existing codebase and shipped surfaces to extract the **current baseline contract**.
2. Quarantine legacy exceptions explicitly (baseline ignore map or per-path ratchet).
3. Enforce strict zero-token gates on **every file touched since the merge-base with the integration branch** (`merge-base(HEAD, origin/main)..HEAD` plus untracked working-tree files — `BDR-012`), never `HEAD~1` (which silently re-quarantines earlier commits on a multi-commit feature branch). Once touched on the branch, a file must leave quarantine cleanly before merge.

## Merge-base intention & secret-scan gates

- **Frozen-intention gate (`BDR-010`, `BDR-012`):** Diff `intention/` against the merge-base. Modifying, renaming, or deleting any `intention/NNN-*` file that existed at the merge-base fails Layer 1 immediately; newly added `intention/NNN-*` files and `intention/index.{html,md}` are permitted on the branch.
- **Gitignore-aware secret scanning (`BDR-012`):** Secret scanners inspect **all git-tracked files** (catching force-added files such as `git add -f .env.local`) plus **unignored untracked files** (`git ls-files --others --exclude-standard`). Local gitignored `.env` files are excluded so developers following `README.md` credential setup never trip Layer 1 locally.

## Vertical-slice boundaries & anti-rigidity ratchets (`BDR-016`)

Recurring file collisions between parallel coding agents on central switchboards (`routes.ts`, `OrderService.ts`, shared `types.ts` dumping grounds) are an architectural rigidity smell, not a missing file-lock daemon:

- **Enforce vertical-slice import boundaries statically:** Feature slices (`slices/discounts/**`) may never import internals from sibling slices (`slices/tax/**`) — only narrow shared ports (`contracts/**`).
- **Additive, timestamp-prefixed migrations:** Prefer timestamp-prefixed, expand-only forward migrations over sequential integer filenames (`0024_...`) and declarative slice registration over hand-edited central route switchboards.
- **Collision-to-OCP refactor trigger:** Whenever two independent features collide on the same implementation file twice in a sprint, treat that overlap as a Layer-1 refactor trigger to extract a narrow port (Open-Closed Principle) rather than parking an edit-time file lock in front of a God file.

## Adaptive CSS and token gates

Eliminate 90% of OS × Browser × Viewport variance before a browser even boots:

- Enforce approved design tokens (`--radius-*`, `oklch()` color tokens, fluid `clamp()` scales) statically at Layer 1; introducing a new token requires a Layer-0 intention / `BDR.md` / `adr/` entry first.
- Require battle-tested adaptive layout primitives (CSS Grid, Flexbox gaps, `min()`/`clamp()`, logical `inline`/`block` properties, `svh`/`dvh`) and ban magic pixel offsets (`calc(100vh - 73px)`).
- Leave actual rendered cascade collisions and layout geometry to [Layer-4 browser runtime verification](06-observed-runtime.md#browser-as-a-layer-4-runtime-playwright--cdp-when-ui-exists).
