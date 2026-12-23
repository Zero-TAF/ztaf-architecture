# ztaf-architecture

The reference architecture for the Zero-Trust Agent Framework: the layered view, trust boundaries, decision-point runtime loop, deployment topologies, architecture clauses (ZT-ARC), and threat model mapped to the agentic threat catalogues. It also defines the architecture-level integration of externally sourced vulnerability assessments, including OWASP AIVSS, without reimplementing their scoring methods.

| Field | Value |
|---|---|
| Authority | Normative for Zero-TAF structure and topology; informative for implementations |
| Tier | T2 (normative) |
| Wave | W2 |
| Version | 0.1.0 |
| Status | Active |
| Licence | MIT |

## What this repository owns

- docs/layered-view.md — the four planes (Agent, Decision, Evidence, Identity) and their dependency rules.
- docs/trust-boundaries.md — the six boundaries, their properties, and what each one stops.
- docs/runtime-loop.md — the per-action decision-point loop and its fail-closed points.
- docs/deployment-topologies.md — harness-embedded, sidecar, central gateway, registry-anchored mesh; the grade ceiling of each.
- docs/zt-architecture-clauses-specification-scope.md — the ZT-ARC-n architecture clauses.
- docs/threat-model.md — components × threats mapped to OWASP ASI01–ASI10, MITRE ATLAS, and MAESTRO.
- docs/vulnerability-assurance-integration.md — the AVA evidence-intake path, B6 boundary, AIVSS integration constraints, and bounded use by the decision plane.

## What this repository does not own

- The clause text that binds implementations — ztaf-spec. Architecture clauses constrain structure; trust clauses constrain behaviour.
- The definition and glossary — ztaf-foundations.
- The scoring method and its source-native outputs — OWASP AIVSS and FIRST CVSS remain external authorities. Zero-TAF consumes assessment evidence; it does not reproduce either scoring method.
- The reference decision-point implementation — ztaf-reference-harness (Wave 4).
- Conformance fixtures — ztaf-conformance (Wave 5).

## The one-sentence architecture

**A governed agent is four planes and six boundaries: the agent proposes, the decision plane disposes, the evidence plane remembers, the identity plane mints — and nothing that reasons ever holds authority.**
