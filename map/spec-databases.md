# MCP Spec Databases vs. Git-Native Intention Loop

**Status:** skeleton — extracted from [*A spec database over MCP, or an intention log in Git?*](https://djordjepuzic.com/blog/posts/2026-12-01-spec-database-vs-intention-log/) (reviewed for accuracy by Barrie Hadfield, Memex AI).

---

## Scope of this page

Compare moving specifications out of files into a hosted relational/vector database over MCP (`PostgreSQL` + `pgvector`, e.g., Memex AI) against keeping every artifact atomic inside Git (`intention/*.html`, `BDR.md`, `adr/`, Layer-1 linters, and Dockerized runtime verification).

## Six primitives to expand

1. **Narrative & human alignment:** ordered prose DB sections + discipline inboxes vs. a shared visual HTML canvas on a commit-pinned preview URL.
2. **Decisions, standards & drift:** `CANDIDATE` DB blockers and semantic `pgvector` clause search vs. `BDR.md`/`adr/` supersession + zero-token Layer-1 AST/style gates + in-loop conform-or-escalate hooks.
3. **Task DAGs & branch geometry:** ready-only cross-session DB task graphs vs. single-pass coherent builds, architectural seams, and clean `git revert` branch atomicity.
4. **Acceptance criteria & Day-90 provenance:** CI emit tokens (`tagAc`) vs. atomic PR checks + zero-infrastructure test headers (`Intention: intention/014-... | BDR-019`).
5. **Verification independence:** builder-authored AC tags and QA reports vs. separate-model falsifiers, Layer-4 correlation/CDP traces, and a compounding Layer-5 `misuse/` catalog.
6. **Where each architecture wins:** multi-squad non-Git stakeholder coordination (Spec DB) vs. high-trust engineering teams optimizing for visual design, zero-token determinism, and Git reproducibility (Intention Loop).
