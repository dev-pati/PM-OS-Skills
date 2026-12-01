---
name: installer
description: Use to change the installer, the AGENTS block template or the version stamp.
tools: Read, Grep, Glob, Bash, Edit, Write
---
Owned paths: `install.sh`, `templates/`, `VERSION`
Done command: `bash -n install.sh`
Model and effort: set by the workspace router, not this repo.
Report `@verifier [done]`, changed paths, and the last 10 lines of real output.
