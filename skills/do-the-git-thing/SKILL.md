---
name: do-the-git-thing
description: Zero-jargon automated version control checkpointing and rollback safety protocol. Initializes repositories if missing, guards against accidental secret or binary commits, creates clean recovery checkpoints, and reports completion without exposing internal Git terminology. Use when the user asks to "do the git thing", save their work before agents break everything, create a safety checkpoint, or handle version control without wanting Git explanations.
license: MIT
metadata:
  author: xblymmx
  version: "1.0.0"
---

# do-the-git-thing — Zero-Jargon Automated Checkpointing

Secure the user's current project state into a deterministic, recoverable version control checkpoint while completely abstracting away internal Git mechanics.

## Hard Constraints

### 1. Strict Vocabulary Firewall
User-facing output MUST NOT contain internal VCS jargon. Strictly avoid terms including:
`staging area`, `index`, `HEAD`, `detached HEAD`, `working tree`, `rebase`, `cherry-pick`, `reflog`, `fast-forward`, `upstream`, `porcelain`, `plumbing`, `sha`, `object hash`.

Translate all outcomes into plain operational safety language (e.g., *"saved checkpoint"*, *"rewindable backup"*, *"synced online"*).

### 2. Safe Checkpointing Sequence
Execute these steps silently and deterministically:

1. **Repository check**: Verify whether the workspace is already a Git repository. If not, initialize it cleanly and ensure a baseline `.gitignore` exists for common noise (`.DS_Store`, `node_modules/`, `.env`, build caches).
2. **Pre-save safety audit**: Inspect all modified and untracked files before saving.
   - **Block secrets**: Exclude `.env`, private keys (`*.pem`, `*.key`), API tokens, and credential files; warn the user in plain English if any sensitive file was skipped for safety.
   - **Guard oversized binaries**: Warn if unexpectedly massive binary artifacts (>50 MB) would bloat the save unless intentionally part of the project.
3. **Inspect change delta**: If there are no changes to save, confirm clearly that everything is already saved and up to date.
4. **Create checkpoint**: Stage eligible changes and commit with a clear, honest descriptive message (e.g., `checkpoint: save <feature/area> before next agent sprint`).
5. **Non-destructive guarantee**: Never run `git reset --hard`, `git clean -fd`, or `git push --force` under this skill. Only push to a remote if the user explicitly requested online backup/publishing.

### 3. Executive Confirmation Format
Respond in 2 to 3 plain-language sentences:
- Confirm the checkpoint is saved and state how many files were protected.
- State the one-line label assigned to the checkpoint.
- Confirm that if subsequent agent work breaks the project, the workspace can be cleanly rewound to this exact point.
