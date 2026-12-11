# Business Decision Records (BDRs)

Product and methodology-level decisions governing **Intention Loop (Intention Driven Delivery)**. Technical format and schema decisions belong in `adr/`.

## Current

- BDR-001 | 2026-12-11 | decision | Pair both names — **Intention Loop (Intention Driven Delivery)** — across the specification and sibling repos until practitioner usage settles which name sticks. | from: intention/001-open-specification-architecture.html
- BDR-003 | 2026-12-11 | decision | Name the business/product decision ledger `BDR.md` (with sequential `BDR-NNN` IDs and `BDR-HISTORY.md` on split) for 1-to-1 symmetry with `ADR` technical records. | from: intention/001-open-specification-architecture.html
- BDR-004 | 2026-12-11 | constraint | Keep `README.md` as a single-page closed loop where every rule appears as one numbered step or concise line, linking out to dedicated deep-dive pages for complex subsystems and concepts. | from: intention/001-open-specification-architecture.html
- BDR-005 | 2026-12-11 | constraint | Team size is never a prerequisite of the method; the specification must work standalone for a solo developer while documenting how shared intentions and escalated-only reviews scale to trios and larger squads. | from: intention/001-open-specification-architecture.html
- BDR-006 | 2026-12-11 | constraint | Adopting the core specification must require zero external databases or mandatory CLI runtimes beyond Git, Docker (for deterministic local runtime), and the project's existing stack linters/runners. | from: intention/001-open-specification-architecture.html
- BDR-008 | 2026-12-11 | decision | Layered review requires model separation from the generator ("two horses, two seats") and supports routing specialized models per lens or layer (e.g., security-tuned or reasoning models for the Security lens, open-weight models for inspectable/private seats, fast narrow models for Layer-2 leaves). | from: chat
- BDR-009 | 2026-12-11 | decision | Layer-5 verification catalogs are modular and purpose-scoped (`misuse/` for UI/state/seam abuse, `owasp/` for API/auth security, domain/compliance catalogs as needed) so projects activate only the packs matching their surface (e.g., API-only vs. full-stack web). | from: chat
- BDR-010 | 2026-12-11 | decision | Intention pages (`intention/NNN-slug.{html,md}`) are editable only on their authoring branch/PR and freeze on merge; **format is optional** — static HTML is the default human-centric visual collaboration canvas, while Markdown (`.md` + Mermaid) is supported as a first-class option with native Git-host rendering when teams share a single Git platform. | from: chat

## Open

- BDR-007 | 2026-12-11 | question | Should `ADR` records in small repos also support a single-file `ADR.md` compact ledger option alongside per-file `adr/ADR-NNN-slug.md`? | from: intention/001-open-specification-architecture.html

## Superseded

- BDR-002 -> superseded by BDR-010 | 2026-12-11 | Previously specified HTML-only (`intention/NNN-slug.html`); relaxed so PR-frozen lifecycle and semantic sections are mandatory while HTML vs. Markdown format is an adopter choice. | from: chat
