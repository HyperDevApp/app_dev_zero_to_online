---
description: Show progress through the app_dev_zero_to_online workflow.
---

1. Read `.app-dev-state.json` at the project root. If missing, report "no dialog has started yet" and exit.
2. Read `${PLUGIN_DIR}/data/app_development_steps.json` for the full step list.
3. Print a table with one row per step: `id · phase · title · status (done / current / pending)`.
4. Summarise: `<n>/<total> steps complete · current step is <current.id>: <current.title>`.
5. Suggest the next action: `/app-dev` to continue, or `/app-dev <id>` to jump.

Do not modify any files.
