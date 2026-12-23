# The Trust Boundaries

**Version 0.1.0.** Six boundaries carry the framework. Each is stated with the property it must hold and the attack it stops. The model context is inside boundary B1 — everything the model can read, reason about, or narrate is inside the agent plane and carries no authority (ENF-1).

| # | Boundary | Crossing | Property that must hold | Attack it stops |
|---|---|---|---|---|
| B1 | Agent ↔ Decision | Proposals out; permits, denials, credentials in | The agent cannot influence the decision (ENF-1, ENF-4, ENF-6); decisions are deterministic; policy excludes model-generated content as authority | Prompt injection turning model context into authority — CurXecute (CVE-2025-54135): an injected instruction rewrote MCP config and executed with standing trust; under B1 the rewrite is a proposal the decision point evaluates, not an authority change |
| B2 | Decision ↔ Evidence | Every evaluation, append-only | Records complete and tamper-evident; write failure fails the action (EVD-2, EVD-6) | Silent or unauditable action; evidence tampering after the fact |
| B3 | Agent ↔ Capabilities | Credential grants per action; brokered connections | Credentials post-authorisation, scoped, non-persistent (IDE-4, ENF-5); undeclared capabilities unreachable (CON-1, CON-2) | Standing-privilege abuse — the Replit production-database deletion ran on credentials the agent should not have held across a code freeze; under B3 each action re-earns its credential, and a production-deletion class outside scope is denied |
| B4 | Operator ↔ Decision | Configuration, policy, grade registers | Operator-only write access; the decision point's own changes are governed (SEC-15, ZT-ARC-5) | The agent (or an attacker through it) reconfiguring its own governance |
| B5 | Deployment ↔ Transparency | Signed statements out; receipts back (TG-3+) | Anchoring is independent: verifiability without operator trust (EVD-3, SEC-14) | Operator-only evidence: logs nobody else can check — the Shai-Hulud worm propagated through unauditable channels |
| B6 | External Assessment Producer ↔ Evidence Intake | AVA submissions and intake outcomes | Only the evidence-plane intake service writes accepted submissions; provenance, integrity, method identity, component identity/version, and assessment state are validated; external producers receive no store or decision-plane credentials | Forged, misbound, stale, or authority-bearing assessment input |

## Boundary rules

1. **B1 is the break from enterprise zero trust.** A network PEP sits outside the network's trust domain; B1 sits outside the model's. An enforcement point that reads the context window, or that the model can address, is inside B1 — a checker LLM is not a decision point.
2. **Nothing crosses B1 that carries authority.** Mandates cross from the Identity plane to the Decision plane; only permits and scoped credentials cross back to the Agent plane, and they die with the task (IDE-3).
3. **The evidence plane owns its write paths.** Runtime decision records are emitted by the decision plane through the defined evidence interface. External assessment producers submit to the B6 intake service; they never write directly to the append-only store.
4. **Assessment evidence is not authority.** AVAs cannot amend mandates, policy, grade registers, or decision-plane configuration. The decision plane consumes an assessment reference as a bounded policy input.
5. **Every boundary is observable.** Crossings at B2, B3, B5, and B6 are evidenced; crossings at B1 are evidenced by their decision records; crossings at B4 are governed changes, themselves recorded.
6. **Containment is a boundary property, not a model property.** The agent plane is assumed hostile at every boundary; the boundaries hold anyway (CON-6, SEC-11). This is what makes the framework work with any model, including models that will eventually be defeated.
