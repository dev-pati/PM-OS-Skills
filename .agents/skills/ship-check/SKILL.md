---
name: ship-check
description: Run the repo syntax and unit checks before review and report raw output.
---
1. Run `bash -n install.sh` and `bash -n skills/meta/sync-links.sh`. Keep raw output and exit status for each.
2. Run `python3 -I -B -c "import ast; ast.parse(open('templates/patch-block.py').read())"`. Keep raw output and exit status. Do not use `py_compile`: it writes `__pycache__`.
3. From `catalog/pati/pk-ui-decide` run `python3 -B -m unittest discover -s scripts/tests -q`. Keep raw output and exit status.
4. Run `for f in $(find skills -name SKILL.md); do head -1 "$f" | grep -q '^---$' || echo "no frontmatter: $f"; done`. Any output is a failure.
5. Run `git diff --check`. Keep raw output and exit status. Inspect untracked files separately.
6. Send changed paths and the last 10 lines of real output to the verifier. Return `[rejected]` if any check fails or did not run; otherwise return `[accepted]`.
