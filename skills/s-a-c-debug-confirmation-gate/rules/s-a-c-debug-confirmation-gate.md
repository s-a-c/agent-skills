---
description: Require user confirmation before fixing any bug or error
alwaysApply: true
---

# Debug Confirmation Policy

Always-on wrapper for the **`s-a-c-debug-confirmation-gate`** skill. The skill
is the single source of the body. This file carries only the line that makes it
always-on.

**Where an always-on rule lives.** One line in a router file: the global
`AGENTS.md` for every host, or the nearest `AGENTS.md` for one workspace. The
line names this skill and points here for the body. Installing the skill alone
enforces nothing. A host without a router takes the same line in its own
always-on rules location.

Line for the router:

> Before you write fix code, present the root cause, the evidence, and the proposed fix. Then wait for the user's confirmation. The `s-a-c-debug-confirmation-gate` skill holds the gate.

To stop enforcement, remove the line. The skill stays installed as opt-in.

```bash
# fetch the published copy (the filename matches the skill, so it needs no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-debug-confirmation-gate/rules/s-a-c-debug-confirmation-gate.md \
  -o <rules-location>/s-a-c-debug-confirmation-gate.md
```
