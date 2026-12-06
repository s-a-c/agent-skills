---
description: Bypass shell aliases in agent-issued commands — use leading backslash or full executable path
alwaysApply: true
---

# Shell Alias Bypass

Always-on wrapper for the **`s-a-c-bypass-shell-aliases`** skill. The skill is
the single source of the body. This file carries only the line that makes it
always-on.

**Where an always-on rule lives.** One line in a router file: the global
`AGENTS.md` for every host, or the nearest `AGENTS.md` for one workspace. The
line names this skill and points here for the body. Installing the skill alone
enforces nothing. A host without a router takes the same line in its own
always-on rules location.

Line for the router:

> Bypass interactive aliases on every agent command. Read the `s-a-c-bypass-shell-aliases` skill before you copy, move, or remove a file.

To stop enforcement, remove the line. The skill stays installed as opt-in.

```bash
# fetch the published copy (the filename matches the skill, so it needs no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-bypass-shell-aliases/rules/s-a-c-bypass-shell-aliases.md \
  -o <rules-location>/s-a-c-bypass-shell-aliases.md
```
