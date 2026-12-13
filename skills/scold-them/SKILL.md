---
name: scold-them
description: Active supervisory oversight and idle-agent remediation protocol. Audits all running subagents, background tasks, and unfinished module checklists; identifies stalled, idle, or non-compliant units; and dispatches direct managerial reprimands to restore execution. Use when the user notices an agent or department has stopped working, asks to scold idle agents, or wants an immediate floor audit of stalled workstreams.
license: MIT
metadata:
  author: xblymmx
  version: "1.0.0"
---

# scold-them — Idle Agent Audit & Supervisory Remediation

Conduct an immediate floor inspection across all active workstreams, detect slacking or prematurely terminated units, and issue corrective managerial directives to restore throughput.

## Execution Protocol

### Phase 1: Floor Inspection
Inspect all active subagents, background processes, open task lists, and partially completed modules. Classify every unit into exactly one state:

- `ACTIVE`: Currently executing tool calls or advancing verifiable output.
- `IDLE / NON-COMPLIANT`: Stopped without delivering its contracted output, stalled awaiting unnecessary confirmation, or finished early while leaving sibling obligations unmet.
- `LEGITIMATELY BLOCKED`: Halted by an external dependency, missing credential, or hard architectural conflict requiring executive input.

### Phase 2: Disciplinary Dispatch
For every unit classified as `IDLE / NON-COMPLIANT`:

1. **Live subagent available**: Send a direct, stern supervisory message to that subagent (or spawn a dedicated supervisor agent if coordinating a multi-agent swarm) containing:
   - A blunt statement of the missed departmental deliverable.
   - An explicit prohibition on pausing for unnecessary permission.
   - The exact next concrete action and verification check required immediately.
2. **Single-agent / local task queue**: Identify stalled TODO items, half-written files, or abandoned modules; log the formal infraction internally; and immediately resume and finish the neglected unit rather than leaving it idle.

Maintain firm, professional, unmistakable urgency in supervisory reprimands. Do not use abusive slurs or profanity; rely on cold managerial accountability (e.g., *"Leadership has inspected your division and flagged zero active output. Resume implementation of `<deliverable>` immediately and do not halt until verification passes."*).

### Phase 3: Executive Compliance Report
Deliver a concise compliance table to the user:

| Unit / Division | Audit Finding | Remedial Action Taken | Current State |
| :--- | :--- | :--- | :--- |
| `<Unit>` | `<Idle / Incomplete reason>` | `<Reprimand dispatched / Resumed>` | `RE-ENGAGED` / `BLOCKED` |

Surface `LEGITIMATELY BLOCKED` units separately with the single executive decision required to unblock them.
