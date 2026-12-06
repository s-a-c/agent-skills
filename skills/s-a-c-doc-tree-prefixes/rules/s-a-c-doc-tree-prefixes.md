---
description: Documentation structure — apply when creating or updating project documentation
alwaysApply: true
---

# Documentation Structure

Always-on wrapper for the **`s-a-c-doc-tree-prefixes`** skill. The skill is the
single source of the body. This file carries only the line that makes it
always-on.

**Where an always-on rule lives.** One line in a router file: the global
`AGENTS.md` for every host, or the nearest `AGENTS.md` for one workspace. The
line names this skill and points here for the body. Installing the skill alone
enforces nothing. A host without a router takes the same line in its own
always-on rules location.

Line for the router:

> Give each file under `docs/` a unique path-derived numeric prefix and keep the reserved navigation pages. The `s-a-c-doc-tree-prefixes` skill holds the rules.

To stop enforcement, remove the line. The skill stays installed as opt-in.

```bash
# fetch the published copy (the filename matches the skill, so it needs no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-doc-tree-prefixes/rules/s-a-c-doc-tree-prefixes.md \
  -o <rules-location>/s-a-c-doc-tree-prefixes.md
```
