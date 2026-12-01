# Stack rules

- This repo is content, not an app: Markdown skills, framework docs, canvas JSON, rendered HTML, one bash installer, one Python template patcher. No package manifest at the root.
- `skills/` is the shipped product (29 `pm-` skills, each a folder with `SKILL.md`). `catalog/` is a read-only style snapshot of other skill sets (`catalog/README.md`).
- Every skill folder needs `SKILL.md` that starts with `---` frontmatter. Skill names in the shipped bundle keep the `pm-` prefix (`README.md`).
- `install.sh` copies into a target workspace and links skills there. Do not run it from an agent lane: it writes outside this repo and refuses the source repo as target (`install.sh:21`).
- `skills/meta/sync-links.sh` replaces symlinks `.claude/skills` and `.agents/skills` in consumers and exits if one is a real folder (`skills/meta/sync-links.sh:22`). Never run it against this repo.
- Installer and tests use bash, python3 and git only. Add no new dependency.
- Python in `catalog/` is stdlib only (`catalog/pati/pk-ui-decide/scripts/tests/test_core.py:3-5`).
- `__pycache__` is not ignored by `.gitignore` and one `.pyc` is already tracked. Run Python with `-B` so no new cache files appear.
- Skills carry no secrets, tokens or personal data. Linear and vault names are placeholders.
- Short English sentences, no em dashes.
