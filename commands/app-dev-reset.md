---
description: Reset the app-dev dialog state. Does NOT delete any produced files.
---

1. Confirm with the user via AskUserQuestion: "Reset the app-dev dialog state? This clears progress tracking only — your committed files are untouched." Options: `Reset` / `Cancel`.
2. On `Reset`: delete `.app-dev-state.json` from the project root (use Bash `rm -f .app-dev-state.json`).
3. Print: "State cleared. Run `/app-dev` to start from Step 1.1."

Never delete source files, docs, or implementation artefacts.
