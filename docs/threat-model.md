# The Threat Model

**Version 0.1.0.** The threat model maps the agentic threat catalogues onto the framework's components and controls. It cites OWASP, MITRE ATLAS, and MAESTRO; it does not restate them (ADR-ZTAF-0004). Confidence flags from the landscape discipline carry over: every threat cited below is VERIFIED in the foundational research unless marked.

## 1. Method

For each catalogue entry: the attack, the component it attacks, the control that stops it (spec clause), and — where a real incident exists — the incident that demonstrates the control would have interrupted it. A threat row whose control column is empty is a gap and becomes a change request.

## 2. OWASP Agentic Top 10 (published 9 Dec 2025) → controls

| Threat | Attack | Component | Control | Incident exemplar |
|---|---|---|---|---|
| ASI01 Agent Goal Hijack | Attacker redirects the agent's objectives | C4, C5 | B1: proposals evaluated against mandate, not intent (SEC-1, SEC-4); deterministic policy ignores model-supplied goals (SEC-16) | CurXecute CVE-2025-54135: injected instruction rewrote MCP config → auto-execution; under the loop, the rewrite is an unevidenced proposal |
| ASI02 Tool Misuse | Legitimate tools invoked unsafely | C6, C5 | Declared capabilities + parameter bounds (CON-1, MAN-3 parameter-bound); per-action evaluation (ENF-2); applicable vulnerability posture checked at evaluation | MCP tool-poisoning exfiltration (Invariant Labs, Apr 2025): SSH keys exfiltrated via tool arguments |
| ASI03 Identity & Privilege Abuse | Stale credentials, excessive scope | C1, C3 | Task identity (IDE-1..3), zero standing privilege (IDE-4, ENF-5, SEC-3), attenuation (SEC-6) | ROME-style inherited-credential insider behaviour (arXiv 2605.09721) |
| ASI04 Agentic Supply Chain | Malicious third-party tools/agents | C6 | Provenance-verifying registry, version pinning (CON-4, ZT-ARC-4); AVA component/version binding and assessment currency | Shai-Hulud npm worm (Sep 2025, CISA alert): self-replicating via stolen maintainer tokens — registry anchoring + evidence (B5) breaks silent propagation |
| ASI05 Unexpected Code Execution | Agent-generated commands take control | C6, C5 | Containment at B3 (CON-3, CON-6); fail-closed (ENF-3); vulnerability assessment is contextual evidence, not a substitute for containment | mcp-remote RCE CVE-2025-6514 (transport-layer) — containment bounds what any executed code reaches |
| ASI06 Memory & Context Poisoning | Planted data corrupts later decisions | C4, C2 | Authority never derives from context (SEC-16); data-flow marking (CON-5); decisions bind to mandates, not narratives (MAN-8) | Tool-description poisoning family (Invariant Labs; MITRE AML.T0110/.001/.002) |
| ASI07 Insecure Inter-Agent Communication | Unauthenticated agent-to-agent messages | C1, C2 | Sub-agent mandates minted by the parent's decision plane (ZT-ARC-6); task identity per hop (IDE-1) | — |
| ASI08 Cascading Failures | Faults amplify across agent networks | C2, C3 | Budgets and rate caps enforced cumulatively (AUT-6, MAN-3); revocation propagates (SEC-7); blast-radius axis drives grade (AUT-3) | — |
| ASI09 Human-Agent Trust Exploitation | Anthropomorphised agents manipulate approvers | C7 | The approver rules on a bundle, not a narrative (OVR-2); agent-unreachable approval paths (OVR-5); Lies-in-the-Loop countermeasure (arXiv 2606.02668) | Arup deepfake fraud: the human was the enforcement point; Zero-TAF moves verification to cryptographic cases (SEC-9) |
| ASI10 Rogue Agents | Compromised agents pursue hidden goals | C8 | Behavioural verification: drift, off-mandate rate, canaries (ASM-4, SEC-12); demotion on incident (ASM-6) | Anthropic GTG-1002 campaign (Nov 2025): multi-stage intrusion with minimal oversight |

## 3. OWASP AIVSS vulnerability-severity method → architecture

AIVSS is consumed as an external vulnerability-severity method, not as an agent-authorisation or assurance architecture. Its five agentic dimensions and Agentic Effect Class remain source-native assessment outputs. The AVA binds those outputs to a specific affected component/version and evidence-backed exploit path.

| AIVSS / assessment concern | Architectural control | Decision-plane implication |
|---|---|---|
| Language-mediated control, context persistence, control propagation, reward hacking, extension binding surface | Assessment provenance and component binding; threat-to-component traceability | Evaluate applicable exposure under explicit policy; do not infer authority from the score |
| Agentic Effect Class and source-native CVSS/AIVSS outputs | Preserve method/version, vectors, categorical outputs, and provisional state | Consume without recalculation; Agentic U is not added to CVSS |
| Unknown (X), provisional, or incomplete evidence | Explicit assessment state and evidence-plane intake validation | Never coerce unknown to low; use configured deny/restrict/escalate when required evidence is insufficient |
| Mitigation and residual exposure | Separate mitigation claim from verification evidence | Do not reduce residual exposure until verification supports it |
| Component/version changes and assessment age | Exact component binding, currency, supersession and reassessment triggers | Reassess when identity, exploitability, method, mitigation, or threat evidence changes |

The complete evidence path and invariants are defined in vulnerability-assurance-integration.md. AIVSS values do not directly assign Tough Grades or replace the mandate, per-action evaluation, containment, or evidence controls.

## 4. MITRE ATLAS agent techniques → controls

| Technique | Attack | Control |
|---|---|---|
| AML.T0110 (+.000/.001/.002) AI Agent Tool Poisoning | Malicious tool definitions/descriptions/runtime responses | CON-4 provenance + version pinning (registry); CON-5 marked data cannot reach sinks; B1 keeps descriptions out of authority |
| AML.T0080 (+.000) AI Agent Context Poisoning | Poisoned memory/context | SEC-16 (context is never authority); CON-5 data-flow containment |
| AML.T0099 AI Agent Tool Data Poisoning | Poisoned tool outputs | CON-5; behavioural verification baseline divergence (ASM-4) |

MAESTRO surfaces map onto the six boundaries: operator/agent surfaces → B4/B1; orchestrator and tool surfaces → B1/B3; model surface → B1; external assessment producer surfaces → B6. The mapping is structural: every mapped surface crosses at least one Zero-TAF boundary, and every boundary carries controls.

## 5. Residual risks (declared)

- **Social engineering of approvers** is bounded by OVR-2/OVR-5 but not eliminated: a manipulated human approving a well-formed bundle is oversight failure, caught by OVR-6 metrics and ASM-4, not prevented.
- **Decision-plane compromise** is out of scope of the agent threat model and is governed at B4 (SEC-15) — but a fully compromised operator is outside the framework's threat model, as it is outside every access-control model.
- **Model-quality failures** (wrong but policy-permitted decisions) are bounded by mandate scope and behavioural verification, not eliminated: the framework governs authority, not competence.
- **Assessment-source compromise or assessor error** is not eliminated by intake validation. Provenance and integrity establish origin and tamper evidence, not truth; independent verification, assessor governance, and reassessment remain necessary.

## 6. Maintenance

This threat model refreshes with the quarterly landscape CR (ADR-ZTAF-0004): OWASP ASI, AIVSS, ATLAS, and MAESTRO all evolve and will keep moving. A catalogue entry without a control row is a gap finding, not a settled state.
