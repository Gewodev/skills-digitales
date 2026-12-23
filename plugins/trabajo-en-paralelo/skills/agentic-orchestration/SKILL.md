---
name: agentic-orchestration
description: 'Coordinate multiple agents without loops/race conditions: worktrees, task queues, handoffs, verification. Triggers on: orchestrate agents, multi-agent, delegate work, parallel agents, worktree isolation, agent handoff, fan-out fan-in, pipeline of agents, coordinate subagents, avoid agents stepping on each other, verify agent work.'
---

# Agentic Orchestration

Principle: one writer per file, explicit handoff, verify before merge.

## Spawn pattern

- Isolate by git worktree (never share working tree).
- One task per agent, written as a contract: input path, output path, acceptance check.
- Narrow scope; forbid recursion into more agents unless explicitly requested.

## Handoff contract

Each agent writes a result block:
```
STATUS: done|blocked|partial
CHANGED: <files>
VERIFY: <command that passes>
NOTES: <decisions>
```
Parent re-runs VERIFY before accepting. Never trust "done" alone.

## Anti-patterns (avoid)

- Two agents editing same file/dir.
- Agent spawning agents (depth > 1) without explicit budget.
- Long-running agents without heartbeat/timeout.
- Merging without running tests in the parent tree.
- Sleep-polling for completion — use wait/notify or file signals.

## Verify-before-merge

Run: lint, typecheck, tests, build — in the parent checkout, after
merging, before declaring done. If any fail, revert the merge, not the fix.

## Resource guardrails

- Cap concurrent agents at CPU cores - 1.
- Each agent: read-only unless it owns a worktree.
- Log each spawn/exit; clean up worktrees on completion.
