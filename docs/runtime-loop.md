# The Runtime Loop

**Version 0.1.0.** The decision-point loop, per action. Fail-closed points are marked ✕. The loop realises ENF-2 (per-action enforcement) and EVD-6 (evidence as part of enforcement).

```
agent proposes action
        │
        ▼
1. RESOLVE   decision class for the proposal          ✕ no class → deny
        │
        ▼
2. MINT/VERIFY  task identity bound to mandate chain   ✕ verification, validity,
        │           (identity plane; offline chain check)    attenuation, or revocation
        │                                              failure → deny
        ▼
3. EVALUATE   policy: action within class scope;       ✕ out of scope, budget exhausted,
        │       constraints; cumulative budgets;            grade insufficiency, or
        │       grade sufficiency; applicable AVA             required assessment missing,
        │       reference, component match, currency,         stale, misbound, or unverified
        │       provenance, and residual exposure             → configured deny/restrict/escalate
        │
        ├── threshold met ──► ESCALATE: evidence bundle to approver (OVR-1)
        │                          │
        │                          ▼
        │                     approve ──► record(approve) ──► continue
        │                     deny    ──► record(deny)    ──► stop
        ▼
4. AUTHORISE  permit minted; credentials brokered       ✕ broker failure → deny
        │           (post-authorisation, scoped,            (ENF-5, IDE-4)
        │            non-persistent)
        ▼
5. EXECUTE    action runs inside containment            ✕ containment breach →
        │           (CON-1..6 enforced at B3)                deny + incident alarm
        ▼
6. RECORD     decision record written, hash-chained     ✕ write failure → the action
        │       including assessment reference/state          did not happen (EVD-6)
        ▼
7. EMIT       transparency anchor (TG-3+); behavioural
        │       verification tap (ASM-4)
        ▼
      outcome to agent
```

## Properties of the loop

- **One loop per action.** There is no batch authorisation, no session permit, no "trusted context" shortcut. Every action re-earns its authority (ENF-2, SEC-4).
- **Assessment is a bounded input.** The decision plane resolves an AVA against the exact component identity and version and applies explicit policy. It does not calculate AIVSS, add Agentic U to CVSS, treat unknown as low, or let severity directly assign a Tough Grade.
- **Missing evidence is not low exposure.** Where policy requires a current, applicable assessment, absence, staleness, failed provenance, version mismatch, or unverified mitigation produces the configured fail-closed disposition.
- **Shadow mode is the same loop, unenforced.** Steps 1–3 evaluate and record; step 4–5 proceed without blocking, and the deployment's grade register marks the class shadow (ENF-8). Shadow exists to gather the behavioural baseline Stage 4 of adoption requires — never to be reported as enforcement.
- **Escalation is a loop outcome, not a side channel.** The bundle is assembled from loop state (OVR-3), and the approval re-enters the loop as its own record (OVR-4).
- **The loop is the enforcement surface.** Nothing outside the loop may grant authority to the agent plane: no direct tool grants, no shared credentials, no human "just this once" bypasses — a bypass request is itself an escalation (OVR-5).
- **Sub-agents re-enter the loop.** A multi-agent deployment mints the sub-agent's mandate from the parent's decision point — never from the parent agent (MAN-7; ZT-ARC-6). The sub-agent's actions run their own loop against their own (attenuated) mandate.
