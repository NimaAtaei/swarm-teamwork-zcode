# Swarm & Teamwork for ZCode / Codex

Two multi-agent collaboration modes for agentic CLIs, implemented with each harness's native extension mechanisms — no app modification, no plugin packaging. Modeled on Google Antigravity's `/swarm` and `/teamwork` chat commands. One set of playbooks, two supported harnesses.

- `/swarm` — one divisible task fanned out to parallel named workers over a shared on-disk board, with a verifier wave and a merged report
- `/teamwork` — long-horizon multi-milestone project: a scoping interview producing an approved `PLAN.md`, then per-milestone fresh-orchestrator planning, worker waves, and critic/challenger/auditor gates ending in an anti-fabrication audit

## Contents

```
agents/                          (ZCode install: copy these to ~/.zcode/agents/)
  swarm-worker.md                named worker; executes one track from a verbatim brief
  swarm-verifier.md              runs done-criteria commands, audits file ownership, writes verdict
  teamwork-orchestrator.md       read-only milestone planner; fresh successor per milestone
  teamwork-challenger.md         adversarial tester gate
  teamwork-auditor.md            anti-fabrication audit gate (re-runs claimed commands)
skills/
  swarm/SKILL.md                 coordinator playbook for /swarm
  swarm/agents/*.md              role files (used on Codex; fallback source on ZCode)
  teamwork/SKILL.md              coordinator playbook for /teamwork
  teamwork/agents/*.md           teamwork-only roles + critic.md (Codex critic role)
```

## Harness support

- **ZCode** — copy `agents/*.md` to `~/.zcode/agents/` and the two skill folders to `~/.zcode/skills/`; restart the session so the agent types register. Dispatch uses the Agent tool with `subagent_type`; if a type is missing in a session, the skill falls back to `general-purpose` with the role file's contents prepended.
- **Codex CLI** — copy the two skill folders (with their `agents/` subfolders) to `~/.codex/skills/`; no separate agent registration is needed. Roles are prompt-carried: the coordinator reads the role file from disk and prepends its full contents to each dispatch. Codex policy-gates spawning — the coordinator asks ONE line for permission before the first dispatch (or add a standing grant like "delegation / spawn_agent allowed" to your `AGENTS.md`). Active children default to 6 (`agents.max_threads`); the playbooks batch in waves of the cap. Each skill file carries its own `## Codex dispatch` section.

## How the worker count is decided

The AI decides it dynamically. `/swarm` splits a task along its natural seams into as many named tracks as there are genuinely independent pieces of work (2-6 typical). In `/teamwork`, the fresh `teamwork-orchestrator` spawned per milestone chooses the worker count for that milestone (cap 6; small milestones may need one). Exclusive file ownership is enforced through per-worker "You own" briefs — no two workers ever edit the same file.

## Conventions (all state lives on disk)

- `/swarm` creates `.swarm/` in the current workspace: `board.md` (coordinator-owned) plus one log per agent; completion is gated on artifacts on disk, not notifications; failed steps are re-dispatched once with repair context.
- `/teamwork` creates a project directory (default `teamwork-projects/<name>/`): `PLAN.md` (approved once), `PROGRESS.md` ledger, `artifacts/milestones/` dispatch packets, `artifacts/verification/` gate verdicts, per-agent logs. Gates run in order (critic → challenger → auditor); a failed gate blocks the milestone.

## Notes

- Windows-friendly: role bodies and playbooks keep commands cmd-safe and quote paths.
- Verified end-to-end on ZCode with smoke runs: a 2-worker + verifier swarm, and a full teamwork milestone through all three gates.
