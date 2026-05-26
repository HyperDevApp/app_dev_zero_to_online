---
name: app-dev-process
description: The nine-phase, twenty-six-step Claude Code app development workflow. Use when the user wants to scaffold a new app end-to-end (requirements → brochure → architecture → agents → workflow plan → repo bootstrap → test-first implementation → verification → one-command launch → final matrix). Driven by data/app_development_steps.json.
---

## What this skill knows

A complete, data-driven workflow for building a new application with Claude Code. Every step is described in `data/app_development_steps.json` with five fields: `inputs`, `question`, `process`, `outputs`, `completion`.

The slash command `/app-dev` enters the workflow at the current step (default 1.1). `/app-dev <id>` jumps to a specific step. `/app-dev-status` shows progress. `/app-dev-reset` clears progress tracking.

## Phases

1. **Specification** — capture requirements (1.1), 10-keypoint brochure (1.2), expand to 20 keypoints when scope grows (1.3).
2. **Architecture** — isolation contract (2.1), shared utils surface (2.2), frontend block diagram (2.3).
3. **Agent organisation** — agent roster + skills (3.1), reference repos (3.2), `.claude/` folder choice (3.3).
4. **Workflow plan** — agents_dev_plan.md (4.1), hard rules (4.2).
5. **Repo & infra bootstrap** — git repo (5.1), workspace skeleton (5.2), boundary-check hook (5.3).
6. **Test-first implementation** — utils (6.1), workspace #1 (6.2), workspace #2 (6.3), backend (6.4), UI (6.5).
7. **Iterative verification** — full suite + boundary + smoke (7.1), browser smoke (7.2), isomorphic regressions (7.3).
8. **One-command launch** — author start.sh (8.1), validate end-to-end (8.2).
9. **Final verification matrix** — matrix (9.1), docs/ immutability + commit (9.2).

## Rules

- One question per step, asked verbatim from the JSON.
- Do not advance until the step's completion gate is satisfied.
- After Phase 5 starts, do not modify `docs/`. New markdown goes under `implementation/`.
- Mark every step in the harness task tracker.
- Issue independent tool calls in parallel.

## Files in this plugin

- `data/app_development_steps.json` — the canonical step plan.
- `commands/app-dev.md` — orchestrator slash command.
- `commands/app-dev-status.md` — progress report.
- `commands/app-dev-reset.md` — clear state.
- `agents/app-dev-dialog.md` — single-turn step executor.
