# AGENTS.md

Agent guide for pati-pm-os: a bundle of product-management skills, framework docs and an installer.

## Project & Gotchas
- This repo is Markdown, JSON, HTML, one bash installer and one Python patcher. There is no app and no root package manifest.
- `skills/` is the shipped bundle (29 `pm-` skills). `catalog/` is a snapshot of other skill sets: do not treat it as shipped.
- `install.sh` writes into another workspace and `skills/meta/sync-links.sh` rewrites symlinks there. Never run either from an agent lane.
- `.gitignore` does not ignore `__pycache__` and one `.pyc` is tracked. Always run Python with `-B`.
- There is no CI file. Checks below are all local and offline.

## Commands
- `bash -n install.sh`: syntax check (`install.sh:1`, ran: exit 0).
- `bash -n skills/meta/sync-links.sh`: syntax check (ran: exit 0).
- `python3 -B -m unittest discover -s scripts/tests -q`, run from `catalog/pati/pk-ui-decide`: `catalog/pati/pk-ui-decide/scripts/tests/test_core.py:9` (ran: exit 0, 133 tests).
- `python3 -I -B -c "import ast; ast.parse(open('templates/patch-block.py').read())"`: patcher syntax (ran: exit 0).
- `git diff --check`: whitespace check on tracked changes.

## Team Roster
- `coordinator` splits work and never edits. `security` and `verifier` are read-only.
- `skills` owns `skills/`. `catalog` owns `catalog/`. `installer` owns `install.sh`, `templates/`, `VERSION`.
- `framework` owns `framework/`, `docs/`, `canvas/`, `outputs/`. `docs` owns `README.md`, `AGENTS.md`, `CLAUDE.md`.

## Skills
Repo skills: .agents/skills/ship-check/
Shared skills used here: pm-systematic-debugging, file-pr, pati-git, pm-verification-before-completion, code-review, security-review

## Boundaries
- Edit only owned paths. Preserve other work. Do not commit, push or deploy without explicit confirmation.
- Never edit `.env` files. Keep credentials out of reports.
- Record missing checks rather than claiming they passed.

## Definition of Done
- Run `.agents/skills/ship-check/SKILL.md` and report raw output and exit codes.
- Request independent verification with changed paths and the last 10 lines of real output.

## Rules above this repo
Workspace rules (global CLAUDE.md and the workspace PERMISSIONS file) win over this file on conflict. They live outside this repo.
