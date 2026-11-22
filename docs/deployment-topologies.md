# Deployment Topologies

**Version 0.1.0.** Four reference topologies for realising the planes and boundaries. Each declares a **grade ceiling**: the highest Tough Grade the topology can support, because grade evidence (§ ASM-2, SEC-14) depends on what the topology can prove. A topology can always run below its ceiling.

## T1 — Harness-embedded

The decision plane runs inside the agent's own harness process, as the AOP reference harness does: the guardrail is the PDP/PEP outside the model context but in-process.

- **Strengths:** lowest latency; the tightest loop; natural fit where the harness itself is a governed artifact (AOP SEC-11: a harness not specified as an AOP is a runtime).
- **Weaknesses:** shared fate with the harness process; the operator boundary B4 is internal.
- **Grade ceiling:** TG-3 — attestation of a self-run component cannot reach the independence TG-4 demands.
- **Ceiling condition:** the harness itself is specified and version-pinned.

## T2 — Sidecar

The decision plane runs as a separate process beside the agent runtime (pod, container pair); B1 is a process boundary.

- **Strengths:** isolation of the decision plane from harness compromise; independent restart and upgrade.
- **Weaknesses:** host-level compromise still crosses both; B4 still operator-local.
- **Grade ceiling:** TG-3.

## T3 — Central gateway

The decision plane is a shared service (the agent-gateway pattern the market ships — Entra network controls, Prisma AIRS, Zscaler Exchange): many agents, one PDP/PEP fleet, one evidence store.

- **Strengths:** uniform policy; single grade register; central revocation (SEC-7 propagates fleet-wide); operator boundary B4 is a real organisational boundary.
- **Weaknesses:** the gateway is decision-blind to local task state unless the protocol carries it (the mandate format §6 exists precisely so gateways can carry chain state on the wire); latency; the gateway itself becomes the highest-value target.
- **Grade ceiling:** TG-4 — a gateway operated distinctly from the agent teams, with third-party attestation, can support independent attestation.

## T4 — Registry-anchored mesh

T3 plus: capabilities resolve only through the provenance-verifying registry (CON-4), mandates and revocations are registry-anchored (§5 of the mandate format), and evidence anchoring is continuous.

- **Strengths:** the strongest containment and the strongest evidence; cross-organisation verification (EVD-3).
- **Weaknesses:** operational weight; registry availability is on the fail-closed path.
- **Grade ceiling:** TG-4.

## Rules across topologies

1. **Declare the topology.** A deployment states which topology it runs; undeclared topologies cannot claim grades (grade honesty, ASM-3).
2. **The ceiling is proven, not asserted.** Moving a class above the topology's ceiling requires changing the topology, not the claim (SEC-13).
3. **Mixing is per decision class.** A deployment MAY run T1 for low-risk classes and T3 for high-risk ones; the grade register records the class-to-topology mapping (ASM-2).
4. **Fail-closed is topology-independent.** Registry or anchor unavailability denies (ENF-3); caching windows are bounded and declared (mandate format §5).
