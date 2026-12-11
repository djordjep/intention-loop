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
3. Enforce strict zero-token gates on every touched or newly added diff so the codebase ratchets forward without freezing feature delivery.

## Adaptive CSS and token gates

Eliminate 90% of OS × Browser × Viewport variance before a browser even boots:

- Enforce approved design tokens (`--radius-*`, `oklch()` color tokens, fluid `clamp()` scales) statically at Layer 1; introducing a new token requires a Layer-0 intention / `BDR.md` / `adr/` entry first.
- Require battle-tested adaptive layout primitives (CSS Grid, Flexbox gaps, `min()`/`clamp()`, logical `inline`/`block` properties, `svh`/`dvh`) and ban magic pixel offsets (`calc(100vh - 73px)`).
- Leave actual rendered cascade collisions and layout geometry to [Layer-4 browser runtime verification](06-observed-runtime.md#browser-as-a-layer-4-runtime-playwright--cdp-when-ui-exists).
