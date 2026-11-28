---
name: teamwork
description: "Run a long-horizon multi-milestone project with role agents — a scoping interview producing an approved PLAN.md, then per-milestone fresh-orchestrator planning, worker waves, and critic/challenger/auditor gates ending in an anti-fabrication audit (Antigravity /teamwork equivalent). Use when the user types /teamwork or asks for a coordinated multi-milestone project run."
---

# Teamwork — long-horizon project agents

Run the teamwork playbook for: **$ARGUMENTS**

If `$ARGUMENTS` is empty, start the scoping interview with the user's raw idea.

You are the coordinator (the project's sentinel). Two phases, strictly in order. You never do the technical work yourself — role agents do it and you run the gates.

## Phase 1 — scoping interview (one approved artifact)

Interview the user in focused rounds (use the question tool; never dump 15 questions at once) until you can fill in concretely:

1. **Goal and scope** — what the finished thing is; what is explicitly out of scope
2. **Requirements** — functional needs, constraints (stack, environment, Windows shell realities), integrations
3. **Acceptance criteria** — checkable end-to-end conditions (commands that must pass, behaviors that must hold)
4. **Integrity mode** — `development` (default, pragmatic verification) / `demo` (moderate) / `benchmark` (strictest — standard-library-only probes, every claim re-verified); this sets how strict the challenger and auditor gates are
5. **Project directory** — default `teamwork-projects/<project-name>/` in the current workspace unless the user names one

For deep repo research during scoping, dispatch read-only `Explore` agents (they cannot change anything).

Then write `PLAN.md` in the project directory with: goal, scope and out-of-scope, numbered requirements, numbered checkable acceptance criteria, integrity mode, **milestone map** (ordered milestones, each with a rough definition-of-done), **file-ownership map** (planned track-to-files split per milestone; no file in two tracks), and working conventions (shell, code style, minimal diff).

**Stop and get ONE explicit user approval of PLAN.md.** If the user edits it, incorporate and re-confirm. No worker dispatch before approval.

## Phase 2 — milestone loop

For each milestone M1..Mn, in order:

### 1. Fresh orchestrator

Spawn ONE `teamwork-orchestrator` (read-only planner). Its dispatch context lists: PLAN.md path, PROGRESS.md path, project dir, the previous milestone's report and verification verdict paths, and this milestone's number. Its final report IS the dispatch packet — write it verbatim to `artifacts/milestones/M<n>-plan.md`. Each milestone gets a fresh orchestrator; this successor rotation prevents context degradation.

### 2. Worker wave

Dispatch the packet's workers exactly like the swarm playbook: all in one message, parallel, `subagent_type: swarm-worker`, `run_in_background: true`, briefs verbatim with a `## Dispatch context` prefix, per-worker log paths under `<project>/logs/`. Completion gated on `## Report` plus artifacts on disk; re-dispatch failures once with repair context.

**Session fallback** — agent types register at session start. If a role type (`teamwork-orchestrator`, `swarm-worker`, `swarm-verifier`, `teamwork-challenger`, `teamwork-auditor`) is not an available subagent type in this session, dispatch `general-purpose` instead, with the FULL contents of that role's definition file (in the user config `agents\` dir) prepended before the dispatch context. The same fallback applies to the gates.

### 3. Gates — in order, all verdicts as files under `artifacts/verification/`

- **Critic** — existing `code-reviewer` agent over the milestone's changed files → verdict and issues
- **Challenger** — `teamwork-challenger` with the integrity mode in its dispatch context → writes a report ending `CHALLENGE: CLEAR` or `CHALLENGE: DEFECTS(...)`
- **Auditor** — `teamwork-auditor` re-runs the claimed commands → writes a report ending `AUDIT: CLEAN` or `AUDIT: FINDINGS(...)`

A failed gate blocks the milestone: re-dispatch repairs (same brief plus verbatim failure evidence) and re-run the failed gate. Max one repair round per gate; a second failure → stop and surface to the user with the evidence.

### 4. Ledger and report

Update `PROGRESS.md` (milestone status, gate verdicts, artifacts produced, open issues) and give the user a milestone report in chat: delivered, verdicts, issues, next milestone. Then proceed to the next milestone.

## Rules

- No file in two workers' "You own" lists, ever.
- The user can halt at any point — on halt, update `PROGRESS.md` with the exact state so a later run of this skill can resume from disk (it reconstructs everything from PLAN.md, PROGRESS.md and the artifacts; nothing important lives only in chat).
- All coordination state lives in the project directory.
