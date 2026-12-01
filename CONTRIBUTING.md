# Contributing

## Branches
- `main`: stable, reviewed work only.
- `develop`: shared integration branch.
- `feature/<short-name>`: task branches created from `develop`.
- `fix/<short-name>`: focused corrections.

## Workflow
1. Check Issues and claim or request a task.
2. Create a branch from `develop`.
3. Make a focused change. Never commit passwords, API keys, tokens or private student data.
4. Test the change and record the result.
5. Open a Pull Request targeting `develop`, explaining changes, tests and limitations.
6. Request at least one teammate review before merging.

## Commit messages
Use clear prefixes, e.g. `docs: add wiring checklist`, `firmware: document telemetry fields`, `app: show disconnected state`.

Hardware changes need a parts list, wiring/pinout reference and inspection evidence. Firmware changes need board/controller versions and a test procedure. App changes need setup steps and a test record.

Remove propellers for bench work. Back up flight-controller configuration before changes and follow the project safety plan and supervisor instructions.