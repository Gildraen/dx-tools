# dx-tools

Before working, read `$DX_AGENTS_HOME/AGENTS.md` when `DX_AGENTS_HOME` is
nonempty. Otherwise read `.devcontainer/components/agents/AGENTS.md`.
Load the shared guidance once and follow its resource selection procedure.
Report an unavailable bootstrap instead of silently skipping it.

This repository owns `bin/dx-mcp`, `taskfiles/base.yml`, and their tests.
Validate changes with `task validate` and `task test`.
