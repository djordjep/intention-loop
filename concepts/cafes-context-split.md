# `CAFE(S)` & the Context Fidelity Split

[← Back to the single-page loop](../README.md)

**Source essays:** [*Written intent, observed runtime*](https://djordjepuzic.com/blog/posts/2026-11-23-written-intent-observed-runtime/) · Houck, Kanat-Alexander, Kalliamvakou, Storey & Forsgren (*ACM Queue*) · MetalBear runtime critique.

---

## Five properties of healthy agent context

- **Clarity:** Resolves to one unambiguous meaning without silent guessing.
- **Actionability:** Explicit objective, constraints, and finish line so the agent knows when to stop.
- **Fidelity:** Matches the system as it actually runs *today*, not three months ago.
- **Efficiency:** High signal-to-noise ratio; avoids *Lost in the Middle* and burning humans out as **"meat proxies"** reading bloated single-window PR dumps.
- **`(S)` Security:** Parenthetical cross-cutting lens governing least-privilege context, secret redaction, and independent/specialized security review models.

## How Fidelity splits the six layers in two

```mermaid
flowchart LR
  Human["Written Human Context (intention/*.html + BDR.md + adr/)"] --> L05["Layer 0 Intent + Layer 5 Journeys + History Lens"]
  Obs["Observed Runtime (.logs/runs/<id>.jsonl + CDP / Cluster Bridge)"] --> L34["Layer 3 Wiring + Layer 4 Runtime"]
  Det["Deterministic Tools & Unit Contracts"] --> L12["Layer 1 Form (0 tokens) + Layer 2 Local Meaning"]
```

Document governance alone cannot maintain Fidelity across all layers:

- **What only humans can write down (Layer 0 Intent, Layer 5 expected Use, History lens):** Why we are building this, which product promise was rejected, and what "done" means. Stored in `intention/NNN-*.html`, `BDR.md`, and `adr/`.
- **What deterministic tools enforce (Layer 1 Form, Layer 2 unit contracts):** Compilers, linters, token gates, and isolated unit contracts.
- **What only the running system knows (Layer 3 Wiring, Layer 4 Runtime):** Live payloads, SQL query counts, retries, timeouts, and rendered browser cascades. Describing runtime in `AGENTS.md` or mocking it locally destroys Fidelity; [correlation-scoped execution logs and CDP browser telemetry](../loop/06-observed-runtime.md) supply 100% Fidelity at high Efficiency.
