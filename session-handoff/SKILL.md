---
name: session-handoff
description: Use when a long-running agent task needs to continue in a fresh chat, before clearing or restarting a session, near a context limit, after compaction causes confusion, or when the user asks to checkpoint, bootstrap, hand off, or resume work.
---

# Session Handoff

Transfer operational state, not the whole conversation. A fresh agent should continue without repeating investigation or treating stale context as truth.

## Decide whether to hand off

- Continue while the objective is coherent, earlier decisions matter, and the agent remains oriented.
- Checkpoint but continue when important decisions live mainly in the conversation or substantial work remains.
- Start fresh when the phase changes, history becomes obsolete, or the agent forgets, repeats work, or drifts.

Treat context percentage as a prompt to assess the thread, not a universal restart threshold. Honor the user's preferred threshold when they give one.

## Save a handoff

1. Follow project instructions for location. Otherwise use `session-handoffs/` at the repository root, or current directory outside a repository.
2. Inspect the conversation and workspace read-only. For Git work, capture path, branch, HEAD, and concise status.
3. Get the local timestamp from the system and create `YYYY-MM-DD-HHMM-handoff.md`. Never overwrite, move, or archive older handoffs unless asked.
4. Report the path and the exact resume prompt for the fresh chat.

### Handoff contract

```markdown
# Session Handoff — YYYY-MM-DD HH:MM

## Objective
[Desired outcome and completion test]

## Current state
- Working:
- Incomplete or broken:
- Last verified:

## Decisions and constraints
- [Decision, rationale, user preference, and safety boundary]

## Evidence and exact errors
- [Commands, test results, source artifacts, or complete error text]

## Attempts and outcomes
1. [What was tried → what happened → what was learned]

## Working set
- Repository or project:
- Branch and HEAD:
- Modified or relevant files:
- Uncommitted work:

## Next steps
1. [First concrete action]
2. [Following actions in order]

## Resume instructions
- [First live-state check]
- [Approvals still required; authorization does not carry forward]
- [Explicitly out of scope]
```

Include exact errors and paths. Record evidence for passing tests or remote state. Name large source artifacts instead of copying them. Never include credentials, tokens, private keys, cookies, or secret-file contents; redact them from errors and commands.

## Resume from a handoff

1. Use the named path. Otherwise choose the newest handoff matching the workstream. If several are plausible, show candidates and ask.
2. Read the full handoff and relevant project instructions.
3. Re-check live state before editing or running consequential commands. A handoff is not proof that a branch, service, approval, or error is unchanged.
4. Briefly state the objective, last verified state, and first next step.
5. Continue the task unless a fresh approval or user decision is required.

Before finishing, verify that the handoff preserves the objective, rationale, evidence, exact errors, working set, ordered next steps, and approval boundaries without secrets.
