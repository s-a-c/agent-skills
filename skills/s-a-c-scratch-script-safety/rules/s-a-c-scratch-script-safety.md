---
description: CRITICAL — Scratch scripts must run inside workspace (.agents/tmp/), NEVER in /tmp/
alwaysApply: true
---

# Scratch Scripts Policy

Always-on wrapper for the **`s-a-c-scratch-script-safety`** skill. The skill is
the single source of the body. This file carries only the line that makes it
always-on.

**Where an always-on rule lives.** One line in a router file: the global
`AGENTS.md` for every host, or the nearest `AGENTS.md` for one workspace. The
line names this skill and points here for the body. Installing the skill alone
enforces nothing. A host without a router takes the same line in its own
always-on rules location.

Line for the router:

> Run scratch scripts inside a workspace-local tmp directory, never in system `/tmp`. The `s-a-c-scratch-script-safety` skill holds the rule.

To stop enforcement, remove the line. The skill stays installed as opt-in.

```bash
# fetch the published copy (the filename matches the skill, so it needs no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-scratch-script-safety/rules/s-a-c-scratch-script-safety.md \
  -o <rules-location>/s-a-c-scratch-script-safety.md
```
