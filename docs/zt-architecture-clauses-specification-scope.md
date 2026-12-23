# The Architecture Clauses (ZT-ARC)

**Version 0.1.0. Normative.** The architecture clauses constrain the *structure* of a conforming deployment; the trust clauses (ZT-SEC, ztaf-spec) constrain its behaviour. Cited planes and boundaries are defined in the layered view and trust-boundaries documents.

| ID | Clause | Realised in |
|---|---|---|
| ZT-ARC-1 | The decision plane MUST NOT share a trust domain with the model runtime: whatever authenticates or configures the model runtime MUST NOT authenticate or configure the decision plane. | Trust boundaries B1, B4 |
| ZT-ARC-2 | The credential broker is a decision-plane component. Agent-plane processes MUST NOT hold broker credentials, broker state, or any path to the identity plane except through the decision plane. | Layered view rule 3; ENF-5 |
| ZT-ARC-3 | The evidence path is local-append first, anchor second: records are written to the append-only store before any transparency anchoring, and anchoring failure degrades the grade, never the record set. | Runtime loop 6–7; EVD-3 |
| ZT-ARC-4 | Capabilities loadable by the agent plane resolve only through the registry interface: provenance verification is a structural requirement, not a scanning afterthought. | CON-4; topology T4 |
| ZT-ARC-5 | A deployment declares its topology and grade ceiling; the grade register's per-class evidenced grade MUST NOT exceed the declared topology's ceiling. | Topologies rules; ASM-2, ASM-3 |
| ZT-ARC-6 | In multi-agent deployments, sub-agent mandates are minted by the parent's decision plane from the parent mandate's constraints — never by an agent-plane process. Sub-agent actions run the full runtime loop against their own attenuated mandate. | Runtime loop; MAN-4, MAN-7 |
| ZT-ARC-7 | Shadow mode is a declared, marked configuration of the loop — observe-and-record without blocking — and is visible in the evidence plane as such. A shadow class cannot satisfy a grade above TG-1. | ENF-8; runtime loop |
| ZT-ARC-8 | The transparency anchor (TG-3+) is reachable from the evidence plane only, is independent of the operator, and its unavailability is observable in the grade register. | Trust boundary B5; EVD-3, SEC-14 |
| ZT-ARC-9 | External vulnerability assessments MUST enter through an evidence-plane-controlled intake interface. External producers MUST NOT write directly to the append-only store or obtain credentials or a path into the decision plane. The intake MUST validate artifact integrity, provenance, source-method identity, affected-component identity and version, and assessment state before accepting an assessment as usable evidence. | Trust boundary B6; vulnerability-assurance-integration |
| ZT-ARC-10 | Assessment evidence MUST NOT carry authority or modify mandates, policy, grade registers, or decision-plane configuration. The decision plane MAY consume a validated assessment by reference as a bounded policy input, but MUST NOT reproduce or alter the source scoring method; assessment severity MUST NOT directly assign or raise a Tough Grade. | Trust boundaries B1, B4, B6; runtime loop; vulnerability-assurance-integration |
