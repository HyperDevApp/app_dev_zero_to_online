# Contributing

Thanks for considering a contribution. This is a small plugin and most changes will be tweaks to the workflow data, the dialog prompts, or the manifest.

## Issues

Open an issue describing:

- The phase / step the change affects (e.g. "Phase 6 / Step 6.2").
- What is wrong or missing today.
- A minimal example of the desired behaviour.

## Pull requests

1. Fork and create a branch off `main`.
2. Keep the change focused — one workflow concern per PR.
3. If you touch `data/app_development_steps.json`, preserve the five-field shape per step (`inputs`, `question`, `process.{user_answer, local_files, internet}`, `outputs`, `completion`).
4. If you add or rename a step id, also update any reference in `commands/app-dev.md`, `agents/app-dev-dialog.md`, and the README.
5. Run a quick syntax check on the JSON:

   ```bash
   node -e "JSON.parse(require('fs').readFileSync('data/app_development_steps.json','utf8'))"
   ```

6. Update `CHANGELOG.md` under the `Unreleased` heading.

## Code of conduct

Be civil. Critique the work, not the person.

## License

By contributing, you agree your contributions are licensed under the MIT License (see [LICENSE](./LICENSE)).
