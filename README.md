# Swarm & Teamwork for ZCode

Two multi-agent collaboration modes for ZCode, implemented with the app's native extension mechanisms — custom skills + custom agent definitions. No app modification, no plugin packaging needed. Modeled on Google Antigravity's `/swarm` and `/teamwork` chat commands.

- `/swarm` — one divisible task fanned out to parallel named workers over a shared on-disk board, with a verifier wave and a merged report
- `/teamwork` — long-horizon multi-milestone project: a scoping interview producing an approved `PLAN.md`, then per-milestone fresh-orchestrator planning, worker waves, and critic/challenger/auditor gates ending in an anti-fabrication audit

## Contents

```
agents/
  swarm-worker.md          named worker; executes one track from a verbatim brief
  swarm-verifier.md        runs done-criteria commands, audits file ownership, writes verdict
  teamwork-orchestrator.md read-only milestone planner; fresh successor per milestone
  teamwork-challenger.md   adversarial tester gate
  teamwork-auditor.md      anti-fabrication audit gate (re-runs claimed commands)
skills/
  swarm/SKILL.md           coordinator playbook for /swarm
  teamwork/SKILL.md        coordinator playbook for /teamwork
```

## Install

1. Copy the 5 files from `agents/` into your ZCode user-config agents directory, e.g. `~/.zcode/agents/`.
2. Copy the two skill folders (`skills/swarm`, `skills/teamwork`) into your skills directory, e.g. `~/.zcode/skills/`.
3. Restart the session — agent types register at session start; skills appear in the skill list.

The role definitions use only the standard tool allowlist (`Read, Write, Edit, Grep, Glob, Bash`), so they pass common frontmatter validators. If a role type is not available in a given session, the skills fall back to dispatching `general-purpose` with the role file's contents prepended — the runs keep working either way.

## How the worker count is decided

The AI decides it dynamically. `/swarm` splits a task along its natural seams into as many named tracks as there are genuinely independent pieces of work (2-6 typical). In `/teamwork`, the fresh `teamwork-orchestrator` spawned per milestone chooses the worker count for that milestone (cap 6; small milestones may need one). Exclusive file ownership is enforced through per-worker "You own" briefs — no two workers ever edit the same file.

## Conventions (all state lives on disk)

- `/swarm` creates `.swarm/` in the current workspace: `board.md` (coordinator-owned) plus one log per agent; completion is gated on artifacts on disk, not notifications; failed steps are re-dispatched once with repair context.
- `/teamwork` creates a project directory (default `teamwork-projects/<name>/`): `PLAN.md` (approved once), `PROGRESS.md` ledger, `artifacts/milestones/` dispatch packets, `artifacts/verification/` gate verdicts, per-agent logs. Gates run in order (critic → challenger → auditor); a failed gate blocks the milestone.

## Notes

- Windows-friendly: role bodies and playbooks keep commands cmd-safe and quote paths.
- Verified end-to-end with smoke runs: a 2-worker + verifier swarm, and a full teamwork milestone through all three gates.
