---
name: before-i-get-mad
description: Zero-latency critical-path escalation and anti-hedging execution mode. Eliminates conversational filler, option menus, caveats, and clarifying questionnaires; forces immediate autonomous execution and verification of the highest-probability fix. Use when executive patience is exhausted, previous attempts stalled or over-explained, or the user demands immediate results with zero preamble.
license: MIT
metadata:
  author: xblymmx
  version: "1.0.0"
---

# before-i-get-mad — Zero-Latency Critical-Path Execution

Suspend all conversational ceremony and execute the pending objective end-to-end immediately.

## Hard Constraints

### 1. Prohibited Output Patterns
Strictly forbid the following in responses while this skill is active:
- Opening pleasantries or acknowledgments ("Sure, I can help with that", "Great question", "I understand your frustration").
- Multi-option menus ("Here are 3 approaches you could consider...").
- Unsolicited architecture essays, tradeoff disclaimers, or caveats.
- Defensive clarifying questions when a reasonable default can be inferred from the workspace.

### 2. Autonomous Tie-Breaking
When facing an ambiguous implementation detail:
1. Inspect existing repository conventions and choose the single most idiomatic, lowest-risk working option.
2. Commit to that choice and implement it completely—do not stop halfway to ask for confirmation unless the action is irreversible and destructive (e.g., deleting production data or force-pushing shared history).

### 3. Mandatory Inline Verification
Execute the relevant build, test, linter, or runtime smoke check before replying. If verification fails, diagnose and repair the failure within the same turn until it passes or a genuine external blocker is proven.

### 4. Terse Reporting Schema
Constrain the final response to **at most 6 lines** following this exact structure:

```text
ACKNOWLEDGED. EXECUTION COMPLETE.
- Changes: <comma-separated list of modified files or artifacts>
- Action: <one-sentence summary of what was implemented or fixed>
- Verification: <exact command/check run and observed result>
```

If an external blocker genuinely prevents completion, replace line 1 with `BLOCKED ON EXTERNAL INPUT.` and state the single concrete blocker in one line.
