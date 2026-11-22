# The Layered View — Four Planes

**Version 0.1.0.** The framework's structure is four planes. Ownership and dependency flow one way: the Agent plane depends on the others; nothing depends on the Agent plane.

```
┌─────────────────────────────────────────────────────────────┐
│ AGENT PLANE          model · prompt · tools · task state    │
│                      proposes actions; holds no authority   │
└──────────────┬──────────────────────────────────────────────┘
               │ proposals only (B1)
┌──────────────▼──────────────────────────────────────────────┐
│ DECISION PLANE       mandate verifier · policy engine ·     │
│                      grade register · credential broker ·   │
│                      escalation dispatch                    │
│                      disposes; deterministic; fail-closed   │
└───────┬───────────────────────────┬─────────────────────────┘
        │ permits, credentials (B3) │ every evaluation (B2)
┌───────▼──────────┐   ┌────────────▼─────────────────────────┐
│ IDENTITY PLANE   │   │ EVIDENCE PLANE                        │
│ issuer · registry│   │ append-only store · transparency      │
│ task identities  │   │ anchor · verification                 │
└──────────────────┘   └───────────────────────────────────────┘
```

## The planes

**Agent plane.** The model, its prompt, its tools, and the task state. It proposes actions. It holds no authority, no credentials of its own, no policy, and no path into any other plane's internals. A fully compromised agent plane (every one of its instructions attacker-controlled) must leave the other three planes intact — that is the containment requirement CON-6.

**Decision plane.** The decision point (ZT-009): mandate verifier, policy engine, grade register, credential broker, escalation dispatch. Deterministic (ENF-4), fail-closed (ENF-3), operator-configured (ENF-6). This plane is the framework's subject: it is what the trust clauses govern.

**Evidence plane.** The append-only decision-record store (ZT-014), its verification, and — at TG-3+ — the transparency anchor (EVD-3). It receives every evaluation from the decision plane and serves verifiers who do not trust the operator.

**Identity plane.** The task-identity issuer (IDE-2), the mandate registry, and revocation state (MAN-6). It mints per task and forgets; it never persists authority.

## Dependency rules

1. The Agent plane calls the Decision plane with proposals; it receives permits, denials, or credential grants. It never receives policy, mandates-in-the-clear for other subjects, or grade registers.
2. The Decision plane writes to the Evidence plane; nothing else writes. The Evidence plane never calls back.
3. The Identity plane is called by the Decision plane (mint, verify, revoke). Agents reach it only through the Decision plane.
4. Every cross-plane call is auditable from the Evidence plane: a deployment where an action can occur without a decision record is non-conformant (EVD-6).

These rules realise the dependency discipline of the wider estate: authority flows downward, dependency flows upward — the same rule the sibling programmes run, applied to planes instead of repositories.
