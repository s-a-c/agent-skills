---
description: Git write operations — check auto_commit before any git write command
alwaysApply: true
---

# Git Policy

Always-on wrapper for the **`s-a-c-git-write-gate`** skill. The skill is the
single source of the body. This file carries only the line that makes it
always-on.

**Where an always-on rule lives.** One line in a router file: the global
`AGENTS.md` for every host, or the nearest `AGENTS.md` for one workspace. The
line names this skill and points here for the body. Installing the skill alone
enforces nothing. A host without a router takes the same line in its own
always-on rules location.

Line for the router:

> Before any git write operation, read the repository's `auto_commit` setting. Skip the operation when it is false. The `s-a-c-git-write-gate` skill holds the gate.

To stop enforcement, remove the line. The skill stays installed as opt-in.

```bash
# fetch the published copy (the filename matches the skill, so it needs no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-git-write-gate/rules/s-a-c-git-write-gate.md \
  -o <rules-location>/s-a-c-git-write-gate.md
```
