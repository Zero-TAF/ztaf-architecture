# ztaf-architecture

The reference architecture for the Zero-Trust Agent Framework: the layered view, the trust boundaries, the decision-point runtime loop, the deployment topologies, the architecture clauses (`ZT-ARC`), and the threat model mapped to the agentic threat catalogues.

| Field | Value |
|---|---|
| Authority | Normative for Zero-TAF structure and topology; informative for implementations |
| Tier | T2 (normative) |
| Wave | W2 |
| Version | 0.1.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- `docs/layered-view.md` — the four planes (Agent, Decision, Evidence, Identity) and the dependency rules between them.
- `docs/trust-boundaries.md` — the five boundaries, their properties, and what each one stops.
- `docs/runtime-loop.md` — the decision-point loop: propose → mint → verify → evaluate → authorise → broker → execute → record → emit; the fail-closed points.
- `docs/deployment-topologies.md` — harness-embedded, sidecar, central gateway, registry-anchored mesh; the grade ceiling of each.
- `docs/zt-architecture-clauses-specification-scope.md` — the `ZT-ARC-n` clauses.
- `docs/threat-model.md` — components × threats, mapped to OWASP ASI01–ASI10, MITRE ATLAS agent techniques, and MAESTRO surfaces, with verified incident exemplars.

## What this repository does not own

- The clause text that binds implementations — [ztaf-spec](https://github.com/Zero-TAF/ztaf-spec). Architecture clauses (`ZT-ARC`) constrain structure; the trust clauses (`ZT-SEC`) constrain behaviour.
- The reference decision-point implementation — `ztaf-reference-harness` (Wave 4).
- Conformance fixtures — `ztaf-conformance` (Wave 5).

## The one-sentence architecture

**A governed agent is four planes and five boundaries: the agent proposes, the decision plane disposes, the evidence plane remembers, the identity plane mints — and nothing that reasons ever holds authority.**
