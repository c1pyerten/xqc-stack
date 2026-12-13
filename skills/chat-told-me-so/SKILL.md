---
name: chat-told-me-so
description: Real-time crowdsourced architecture advisory ingestion protocol. Evaluates sudden external recommendations from livestream chat, social media, colleagues, or third-party comments (such as switching tools, adopting a new 3D/AI generator, or rewriting a subsystem) mid-sprint and delivers a decisive 30-second CTO verdict (ADOPT, SANDBOX, or DISMISS) without derailing active delivery. Use when the user injects an unsolicited external suggestion mid-build and wants an objective rapid verdict and controlled execution plan.
license: MIT
metadata:
  author: xblymmx
  version: "1.0.0"
---

# chat-told-me-so — Crowdsourced Architecture Injection Protocol

Evaluate sudden, unsolicited third-party tooling or architectural recommendations mid-sprint with clinical CTO discipline—capturing genuine shortcuts while insulating active delivery from hype and bait.

## Execution Protocol

### Phase 1: Advisory Extraction
Distill the external suggestion into a concrete technical claim:
- **Proposed Tool / Pivot**: Exact library, service, model, or pattern suggested.
- **Claimed Advantage**: What bottleneck it supposedly removes (e.g., replacing manual Blender modeling with an automated 3D generation API, swapping frameworks, adding a plugin).
- **Affected Divisions**: Which current files or active departments would be disrupted.

### Phase 2: 30-Second CTO Verdict
Evaluate objective feasibility, integration friction, licensing/security risk, and net time saved within the current sprint. Assign exactly **one** formal verdict:

- **`ADOPT IMMEDIATELY`**: Verified superior shortcut that materially reduces build time or complexity with low migration risk.
- **`SANDBOX / SIDE-BRANCH`**: Plausible upside, but unproven integration cost or unverified API/dependency surface; isolate in a small throwaway spike without halting primary departments.
- **`DISMISS AS NOISE`**: Hallucinated capability, incompatible with target runtime, copyright/license hazard, or net slower than the existing implementation.

### Phase 3: Controlled Execution Output
Deliver a terse **Crowdsourced Advisory Brief**:

```text
ADVISORY VERDICT: <ADOPT IMMEDIATELY | SANDBOX / SIDE-BRANCH | DISMISS AS NOISE>
- Proposal: <one-line summary of external recommendation>
- Rationale: <1–2 blunt factual sentences on why it helps or hurts right now>
- Operational Action: <exact next step—either clean pivot delta, isolated spike, or continuing current plan>
```

Execute the operational action immediately:
- On `ADOPT IMMEDIATELY`, apply the clean migration delta (invoking `i-overcooked` if obsolete pipelines should be dropped) and update affected divisions.
- On `SANDBOX / SIDE-BRANCH`, run a bounded proof-of-concept check without mutating core working modules.
- On `DISMISS AS NOISE`, keep active departments moving without disruption.
