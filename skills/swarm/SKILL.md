---
name: swarm
description: "Coordinate a swarm of parallel named workers for one divisible task — per-worker briefs with exclusive file ownership, artifact-on-disk completion gates, a verifier wave, and a merged board report (Antigravity /swarm equivalent). Use when the user types /swarm, asks to run a swarm, or wants one task fanned out across multiple parallel agents."
---

# Swarm — coordinated parallel workers

Run the swarm playbook for: **$ARGUMENTS**

If `$ARGUMENTS` is empty, ask the user for the task before doing anything else.

You are the **coordinator**. You never do the technical work yourself — you decompose, dispatch, verify through gate agents, and merge. Workers are fresh-context agents that see only their brief and the files on disk.

## 0. Feasibility check

Swarm fits work that divides cleanly into independent tracks — per module, package, file-set or question-batch — runs minutes to hours, and needs no long-lived shared state. If the task is really a multi-milestone project or the goal is vague, say so and recommend `/teamwork` (project mode) or plain direct work instead. One task, N clean tracks → continue.

## 1. Setup

Pick a short swarm name (e.g. `parser-fixes`). Create the run skeleton in the current workspace:

```
.swarm/
  board.md            <- coordinator-only file: task, member table, timeline, final summary
  logs/@<name>.md     <- one log per agent; each agent owns exactly its own file
```

Write the initial `board.md` (task statement, swarm name, empty member table) and pre-create each agent's empty log file so ownership is unambiguous.

## 2. Decompose into named tracks

Split the task into named tracks (@alpha, @beta, ...). **You decide the count** — split along the task's natural seams and use only as many tracks as there are genuinely independent pieces of work (2-6 typical; never pad with artificial tracks). For each track write a brief with, explicitly:

- **You own** — the exact files/dirs this worker may create or modify
- **Must not touch** — everything else it could be tempted by (other tracks' files, `board.md`, other logs)
- **Done criteria** — concrete and checkable (a command that must exit 0, a file that must exist with property X)
- **Notes** — constraints, interfaces to respect, assumptions you made while splitting

**No file may appear in two "You own" lists.** If two tracks need the same file, merge the tracks or split differently. Shared workspace + exclusive ownership is the default; only if the repo is git-managed and edits are entangled may you give workers separate worktrees — then removing a worker loses its copy, so its changes must land first.

## 3. Dispatch wave 1 — workers

Spawn ALL workers in ONE message: multiple Agent tool calls, each with `subagent_type: swarm-worker` and `run_in_background: true`. The agent definition already carries the worker contract; your prompt per worker is ONLY its brief, copied verbatim, prefixed by:

```
## Dispatch context
Swarm: <name>
Your name: @<name>
Your log: .swarm/logs/@<name>.md (create it, append as you work, end with ## Report + a STATUS line)
Workspace: <current workspace path>
```

Never paraphrase or digest the brief. If the harness caps concurrency, submit in waves of the cap — a cap reduces parallelism, never scope.

**On Codex** — dispatching works differently (prompt-carried roles, `spawn_agent`, permission gate): follow `## Codex dispatch` at the end of this file instead.

**Session fallback (ZCode)** — agent types register at session start. If `swarm-worker` (or later `swarm-verifier`) is not an available subagent type in this session, dispatch `general-purpose` instead, with the FULL contents of that role's file prepended before the dispatch context — the role file lives in this skill's `agents/` folder, or in the user config `agents\` dir on ZCode installs.

## 4. Completion gate

Completion is gated on artifacts on disk, not on notifications: each worker's log exists, ends with `## Report` + `STATUS:`, and every done-criterion artifact exists. A missing or unfinished log means that worker failed → re-dispatch ONCE with the same brief plus a `## Repair context` (what is missing, verbatim error). Still failing → mark `KILLED` on the board, tell the user, continue with the rest. A stuck worker can be stopped with the task-management tool.

## 5. Dispatch wave 2 — verifiers

After workers complete, spawn one `swarm-verifier` per 2-4 workers (all in one message, parallel). Each verifier's dispatch context carries: the assigned workers' names, their briefs verbatim, their log paths, and the verifier's own log path (`.swarm/logs/@verify-<n>.md`). Verifiers write `VERDICT:` lines to their logs. FAIL verdicts → one repair re-dispatch (same brief + failure evidence), then re-verify only the repaired track.

## 6. Merge and report

Read all logs, then:

- Update `board.md`: final member table (statuses DONE / FAILED / KILLED), a `## Log` timeline of coordinator decisions with @mentions, and the merged summary.
- Show the user a compact board snapshot in chat: member table, per-track outcome, merged deliverable summary, open issues.
- Resolve inter-track conflicts yourself (you hold the whole picture); where a decision genuinely needs the user, ask explicitly with options.

## Rules

- You write only `board.md`; never touch an agent's `logs/@*.md` file.
- Workers run on the session model; per-worker model changes mean editing the agent definition file, not the run.
- Keep `.swarm/` self-documenting: anyone reading it must be able to reconstruct what happened.

## Codex dispatch

- **Delegation gate** — Codex only spawns subagents when the user explicitly requested delegation; a skill instruction alone does not satisfy it. Before the first dispatch, ask the user ONE line — "OK to run this swarm's workers as parallel subagents?" — folded into the run's first natural pause (presenting the track plan). A standing grant in the workspace or global `AGENTS.md` (e.g. "delegation / spawn_agent allowed") unlocks the whole session without asking.
- **DISPATCH** — `spawn_agent` per worker. The prompt is the FULL contents of this skill's `agents/swarm-worker.md` (read it from disk first), verbatim, followed by the worker's brief and the `## Dispatch context` block above. Never paraphrase either part. Children inherit the parent cwd and cannot change it — use absolute paths in the context.
- **WAIT** — collect the child IDs and `wait_agent` on them; completion is STILL gated on artifacts on disk (per-agent log ending with `## Report` + `STATUS:`, done-criteria artifacts), not on the wait returning or on best-effort announcements.
- **CAP** — default 6 active children (`agents.max_threads`); dispatch in waves of the cap until all tracks are submitted — a cap reduces parallelism, never scope.
- **Verifier wave** — same pattern with the FULL contents of this skill's `agents/swarm-verifier.md`.
- **Re-dispatch** — new `spawn_agent`, same prompt + `## Repair context` (verbatim failure evidence).
- **Fallback ladder** (spawning unavailable or denied): (1) headless children — write each worker prompt to a file, launch `codex exec` per worker as a background shell process, collect artifacts from disk; (2) inline serial — play each role yourself one at a time, keeping per-role self-checks.
