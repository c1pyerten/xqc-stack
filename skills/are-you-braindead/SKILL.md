---
name: are-you-braindead
description: High-severity glaring defect triage and rapid remediation protocol. Bypasses minor style nitpicks and architectural essays to isolate and immediately fix the Top 1 to 3 blatantly broken runtime, visual, or logic defects (such as z-fighting textures, dead controls, crash loops, or silent no-ops). Use when a live preview or build looks obviously broken, exhibits embarrassing bugs, or needs a blunt sanity check and instant repair.
license: MIT
metadata:
  author: xblymmx
  version: "1.0.0"
---

# are-you-braindead — High-Severity Glaring Defect Triage

Perform a zero-ceremony sanity check focused exclusively on glaring, immediately observable defects that break functionality or embarrass a live demonstration, and fix them on the spot.

## Execution Protocol

### Phase 1: Signal-Only Surface Audit
Inspect the current runtime output, error logs, diff, build status, or visual state.

Explicitly **exclude** from this audit:
- Naming conventions, formatting nitpicks, or comment density.
- Theoretical scalability concerns or speculative SOLID refactors.
- Low-priority warnings that do not affect observable behavior.

Hunt strictly for **high-visibility failures**:
- Crashes, uncaught exceptions, or infinite retry/render loops.
- Broken primary user interactions (unresponsive buttons, dead routes, broken physics/spawns).
- Glaring visual corruption (overlapping/z-fighting geometry, clipped layouts, missing assets).
- Logic inversions where core features silently do nothing or produce absurd values.

### Phase 2: Top-3 Blunder Ledger
Rank strictly the **Top 1 to 3 most glaring defects** by user visibility and blast radius. Document each in one blunt, factual line:

1. **[CRITICAL] `<Symptom>`** — Cause: `<exact root cause>` | Fix: `<surgical change>`

Keep critique targeted strictly at the code and defects—never write essays, filler praise, or apologetic disclaimers.

### Phase 3: Surgical Remediation & Proof
1. Apply the minimal direct fix for each listed defect immediately.
2. Re-run the relevant build, test, or inspection check to confirm every listed defect is eliminated.
3. Report exact verification proof in 3 lines or fewer.
