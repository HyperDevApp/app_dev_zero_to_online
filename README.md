# app_dev_zero_to_online

A Claude Code plugin that takes you **from zero to a live, online app** through a guided dialog. Nine phases, twenty-six steps. Each step is one dialog turn: it asks a single question, gathers the inputs, performs the configured work, and confirms a completion gate before advancing.

The entire workflow is data-driven by [`data/app_development_steps.json`](./data/app_development_steps.json) — edit the JSON to retune questions, swap reference repos, change completion gates, or extend the workflow.

## Install

### Option A — via the Claude Code marketplace (recommended)

```
/plugin marketplace add HyperDevApp/app_dev_zero_to_online
/plugin install app_dev_zero_to_online@app-dev-zero-to-online-marketplace
```

This gives you version pinning and one-command updates.

### Option B — `--plugin-url` (one-shot)

```bash
claude --plugin-url https://github.com/HyperDevApp/app_dev_zero_to_online
```

### Option C — clone or symlink into ~/.claude/plugins/

```bash
git clone https://github.com/HyperDevApp/app_dev_zero_to_online ~/.claude/plugins/app_dev_zero_to_online
```

Or symlink from anywhere on disk:

```bash
ln -s "$(pwd)/app_dev_zero_to_online" ~/.claude/plugins/app_dev_zero_to_online
```

After restart the plugin manifest is discovered automatically along with its skill, agent, and slash commands.

### Verify install

In a Claude Code session:

```
/app-dev-status
```

If the plugin is loaded you will see "no dialog has started yet" — that is the expected first-run output.

## Use

| Command | Effect |
|---|---|
| `/app-dev` | Resume the workflow at the current step (or Step 1.1 if not yet started). |
| `/app-dev 3.2` | Jump to a specific step id. |
| `/app-dev-status` | Show a progress table — done / current / pending. |
| `/app-dev-reset` | Clear progress tracking (does NOT delete any produced files). |

Progress is persisted to `.app-dev-state.json` at the project root of the workspace where you run the command. Add that file to your project `.gitignore` if you do not want progress checked in.

## How it works

Each step in [`data/app_development_steps.json`](./data/app_development_steps.json) has five fields:

```jsonc
{
  "id": "1.1",
  "title": "Capture the project requirements",
  "inputs": [],
  "question": "Describe the project. …",
  "process": {
    "user_answer": "Record the user's description verbatim …",
    "local_files": "None yet — this is the entry point.",
    "internet": "Fetch external standards once to lock vocabulary."
  },
  "outputs": ["docs/<spec_name>.md"],
  "completion": "The spec file exists, lists acceptance criteria, and the user confirms 'yes, that is the product.'"
}
```

When `/app-dev` runs for a step it:

1. Reads the step record + the current state file.
2. Verifies declared `inputs` exist.
3. Asks the `question` verbatim.
4. Executes the `process` (user answer → local files → optional internet).
5. Writes the declared `outputs`.
6. Confirms the `completion` gate; only then advances.

## Phases at a glance

| Phase | Steps | Output |
|---|---|---|
| 1. Specification | 3 | Spec doc + 10/20-keypoint brochure |
| 2. Architecture | 3 | Architectural contract + utils surface + frontend block diagram |
| 3. Agent organisation | 3 | Agent roster + references + `.claude/` folder choice |
| 4. Workflow plan | 2 | TDD lifecycle + hard rules |
| 5. Repo & infra bootstrap | 3 | Git repo + workspace skeleton + boundary-check hook |
| 6. Test-first implementation | 5 | utils → workspaces → backend → UI |
| 7. Iterative verification | 3 | Full suite + browser smoke + isomorphic fixes |
| 8. One-command launch | 2 | start.sh + validation |
| 9. Final verification matrix | 2 | VERIFICATION.md + commit |

26 steps total.

## Plugin contents

```
app_dev_zero_to_online/
├── .claude-plugin/plugin.json   ← manifest
├── data/
│   └── app_development_steps.json   ← canonical workflow data
├── commands/
│   ├── app-dev.md               ← /app-dev [step-id]
│   ├── app-dev-status.md        ← /app-dev-status
│   └── app-dev-reset.md         ← /app-dev-reset
├── agents/
│   └── app-dev-dialog.md  ← single-step dialog executor
├── skills/
│   └── app-dev-process/
│       └── SKILL.md             ← workflow knowledge
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE                       ← MIT
```

## Extending

- **Add or replace a step.** Edit `data/app_development_steps.json` — keep the five-field shape (`inputs`, `question`, `process.{user_answer, local_files, internet}`, `outputs`, `completion`).
- **Change the dialog tone.** Edit `commands/app-dev.md` to rephrase the per-step header or footer.
- **Swap the executor.** The `agents/app-dev-dialog.md` agent is intentionally generic; replace its model or expand its tool list if you need different behaviour.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE).
