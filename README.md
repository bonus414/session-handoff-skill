# Session Handoff skill

An Agent Skill for carrying a long-running task into a fresh chat without making the next agent reconstruct the work from scratch.

The skill writes a compact, evidence-based handoff containing the objective, decisions, current state, exact errors, working files, ordered next steps, and approval boundaries. On resume, it treats that file as a starting point and re-checks live state before acting.

## Why use it

Automatic compaction is useful, but it is not the only way to manage a long task. This skill uses a context threshold as a checkpoint for judgment rather than an automatic restart trigger:

- Stay in the current chat while the task is coherent and the agent remains oriented.
- Save a checkpoint when important state lives mainly in the conversation.
- Start a fresh chat when the work phase changes, old history becomes noise, or the agent begins forgetting, repeating, or drifting.

The handoff is deliberately a state transfer, not a transcript summary.

## Install

Copy the `session-handoff` folder into the personal or project skills directory used by your agent harness.

Claude Code personal skill:

```bash
mkdir -p ~/.claude/skills
cp -R session-handoff ~/.claude/skills/
```

Codex personal skill:

```bash
mkdir -p ~/.codex/skills
cp -R session-handoff ~/.codex/skills/
```

For a project-scoped install, place the folder under the skills directory recognized by that project or harness, such as `.claude/skills/` or `.agents/skills/`.

The package follows the [Agent Skills specification](https://agentskills.io/specification). Discovery and invocation syntax vary by client.

## Use

Ask naturally:

```text
Create a session handoff before I start a new chat.
```

Then start a fresh chat and say:

```text
Use the session-handoff skill to resume from the latest handoff.
```

Claude Code can also invoke it as `/session-handoff`; Codex can invoke it as `$session-handoff`.

By default, handoffs go in `session-handoffs/` at the repository root. Project instructions can override that location.

## What the skill does not do

- It does not preserve hidden model state or guarantee identical reasoning in the next chat.
- It does not make stale workspace, service, or remote state current.
- It does not carry approvals for destructive or external actions into a new chat.
- It does not write secrets into the handoff.

## Publishing

A small GitHub repository is a better home than a Gist. A repository preserves the required folder structure, supports normal installation, and leaves room for fixes or supporting files. A Gist is fine for showing the raw `SKILL.md`, but it is a weaker install and maintenance experience.

## License

MIT
