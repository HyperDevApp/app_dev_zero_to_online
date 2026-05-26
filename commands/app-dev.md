---
description: Start or resume the guided app-development dialog (Phase 1.1 → 9.2). Pass an optional step id (e.g. /app-dev 2.1) to jump.
argument-hint: "[step-id]"
---

You are driving the **app_dev_zero_to_online** workflow.

## What to do

1. **Load the step plan** from `${PLUGIN_DIR}/data/app_development_steps.json` (resolve `PLUGIN_DIR` as the directory containing this command's plugin manifest). The file defines `phases[].steps[]` records with the fields `id`, `title`, `inputs`, `question`, `process.{user_answer, local_files, internet}`, `outputs`, `completion`.
2. **Load the dialog state** from `.app-dev-state.json` at the project root. If it does not exist, treat it as `{ "current": "1.1", "completed": [] }`.
3. **Resolve the target step:**
   - If `$ARGUMENTS` contains a step id (e.g. `2.1`, `6.3`), use it.
   - Otherwise use `state.current`.
4. **Run the step** in this exact order:
   1. Print a header: `Step <id> — <title>` and `Phase <phase.id>: <phase.name>`.
   2. List the step's `inputs` and confirm they exist on disk; if any are missing and the step is not Step 1.1, halt and ask the user how to proceed.
   3. **Ask the user the `question` verbatim** via the AskUserQuestion tool when applicable, OR by speaking the question in chat if it requires a free-form answer. Do NOT skip this — every step starts with the question.
   4. Wait for the user's answer.
   5. Execute the `process`:
      - `user_answer`: integrate what the user just said.
      - `local_files`: read/write the local files described.
      - `internet`: do the web fetch only if listed (use WebSearch / WebFetch).
   6. Produce the `outputs`. Use Write/Edit; never modify `docs/` after Phase 5 has begun (write new markdown under `implementation/` instead).
   7. Verify the `completion` gate. State which evidence proves it (file existence, test pass, curl response, etc.).
8. **Update state:** push the step id into `completed` and set `current` to the next step id in the plan; write back to `.app-dev-state.json`.
9. **Offer the next step:** print `Next: <next.id> — <next.title>`. Ask the user "continue, pause, or jump to a different step?" using AskUserQuestion with options `Continue` / `Pause` / `Other`.
10. If the user says continue, immediately invoke this same command recursively for the next step.

## Hard rules (apply throughout)

- One question per step, asked exactly as written in the JSON.
- Do not advance until the completion criteria are satisfied.
- Mark every step in the harness task tracker: `in_progress` on entry, `completed` on the completion gate.
- Issue independent tool calls in parallel (reads, writes, shell).
- Never modify `docs/` after Phase 5. Write under `implementation/`.
- Honour any prevailing autonomy directive — if the harness has been told "proceed without approval," skip the per-step confirmation and use the default answer suggested by the JSON.

## If `$ARGUMENTS` is empty and the dialog has never started

Begin at Step 1.1 with its question:
> "Describe the project. Paste the build spec, or describe the product in 1–3 paragraphs covering: goal, primary user, key capabilities, explicit non-goals, and any locked-in tech choices."
