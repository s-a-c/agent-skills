# s-a-c agent-skills Blueprint

A portable [agent-skills](https://agentskills.io) **governance pack** for the
[Vercel `skills`](https://github.com/vercel-labs/skills) CLI — "npm for agent
skills." Each skill is a `SKILL.md` (`name` + `description` frontmatter)
installable into OpenCode, Claude Code, Codex, Cursor, and 70+ other agents.
**Gate** skills additionally ship a co-located rule wrapper under `rules/`.

## System Overview

This repository is a static content pack: the shipped substance is one
top-level tree, `skills/`, holding 13 one-folder skills. Seven of them are
**gate** skills that pair an opt-in `SKILL.md` (the single source of the gate
body) with a co-located always-on wrapper (`skills/<gate>/rules/<gate>.md`,
`alwaysApply: true`) that only routes to that skill. Exactly one skill,
`s-a-c-docs-to-docs-site`, also carries executable code: a fail-closed docs
publisher (`publish_docs.py`) and its unittest suite (`test_publish_docs.py`).
`AGENTS.md` owns the authoring conventions; `graphify-out/` is generated
tooling output, not part of the pack.

## Install

```bash
# all skills, interactively
npx skills add s-a-c/agent-skills

# specific skills (repeatable) — a gate skill brings its rules/ wrapper too
npx skills add s-a-c/agent-skills --skill s-a-c-git-write-gate --skill s-a-c-frontend-king-mode

# list available skills without installing
npx skills add s-a-c/agent-skills --list
```

See the [`skills` CLI docs](https://github.com/vercel-labs/skills) for global
(`-g`), agent-specific (`-a`), and non-interactive (`-y`) options.

## Skills

| Skill | Use when | Gate |
|---|---|:--:|
| `s-a-c-code-style-router` | choosing a language-specific code-style rule | |
| `s-a-c-frontend-king-mode` | frontend/UI work, or `ULTRATHINK` on a design task | |
| `s-a-c-javascript-cli-style` | zero-dependency ESM JavaScript CLI projects | |
| `s-a-c-debug-confirmation-gate` | before fixing any bug or error | ✓ |
| `s-a-c-bypass-shell-aliases` | issuing shell commands that must not hang on aliases | ✓ |
| `s-a-c-doc-tree-prefixes` | structuring a `docs/` tree with path-derived prefixes | ✓ |
| `s-a-c-doc-format-parity` | keeping Markdown/HTML documentation in parity | ✓ |
| `s-a-c-software-doc-lifecycle` | turning research or an idea into a software system | ✓ |
| `s-a-c-docs-to-docs-site` | publishing a project `docs/` tree into a namespaced docs-site | |
| `s-a-c-git-write-gate` | before any git write operation | ✓ |
| `s-a-c-scratch-script-safety` | running scratch scripts safely inside the workspace | ✓ |
| `s-a-c-governed-memory-substrate` | using a governed memory substrate for recall (parameterized) | |
| `s-a-c-proton-pass-cli` | retrieving or managing Proton Pass credentials and vaults via `pass-cli` | |

## Always-on wrappers (gate skills)

Gate skills (✓ above) ship a co-located `rules/<gate>.md` — a thin
`alwaysApply: true` rule that fires every turn and routes to the skill for the
gate body. The skill is the single source of the body; the wrapper only enforces
always-on routing.

`npx skills add --skill <gate>` fetches **both** files (the skill folder is
copied whole), but installing a skill does **not** enforce the gate — `npx
skills` installs opt-in skills, not always-on rules. Enforcement is opt-in:

- **Enable:** copy the wrapper into your agent's always-on rules location and
  adapt the frontmatter — `~/.config/agents/rules/` (opencode),
  `.cursor/rules/*.mdc` (Cursor), `.clinerules/` (Cline). The wrapper's filename
  matches the skill (`s-a-c-` prefixed, namespaced), so copy it as-is — no rename
  needed, and it won't collide in a shared rules dir. Each carries the exact
  `cp`/`curl` one-liner.
- **Disable:** delete that copy. The skill stays installed as opt-in; only the
  always-on enforcement is removed.

```bash
# enable the git-write gate for opencode (global) — path-stable fetch from GitHub
# (works regardless of where the skill was installed; filename matches the skill — no rename)
curl -fsSL https://raw.githubusercontent.com/s-a-c/agent-skills/main/skills/s-a-c-git-write-gate/rules/s-a-c-git-write-gate.md \
  -o ~/.config/agents/rules/s-a-c-git-write-gate.md
# …or copy from the installed skill folder (path varies by agent/scope), e.g.
cp ~/.agents/skills/s-a-c-git-write-gate/rules/s-a-c-git-write-gate.md ~/.config/agents/rules/s-a-c-git-write-gate.md
```

## Layout

```
skills/<name>/SKILL.md            # every skill (name + description)
skills/<gate>/rules/<gate>.md     # gate skills only: always-on rule wrapper
```

This repo is a **portable export**: skills are generalized to be
workspace-agnostic. Workspace-specific values (for example in
`s-a-c-governed-memory-substrate` and `s-a-c-proton-pass-cli`) are `<PLACEHOLDER: …>`
markers to fill in on install.

## Syncing from the workspace

The canonical copies of these skills live in the author's workspace
(`~/.config/agents/skills`, chezmoi-managed); this repo publishes them.

- Every `SKILL.md` and helper file is **byte-identical** to the workspace copy.
- The `rules/` wrappers are two deliberate editions of one function: this
  repo's wrapper is the portable installer edition (the `cp`/`curl`
  one-liners above), the workspace's rule is the runtime routing stub. Both
  must route to the same skill; they are compared by route-target, never by
  bytes.
- The workspace verifier `scripts/agent-skills-parity` (home repository)
  enforces this: `check` reports drift between the workspace and the clone at
  `~/Projects/agent-skills`; `sync [--apply]` copies workspace skills into the
  clone without touching the repo-side wrappers, after which the change is
  committed and pushed here.

## Subdirectories & System Boundaries

- `skills/` - The shipped content and the only authored child tree: 13 skill
  folders, one skill per folder (`skills/<name>/SKILL.md`), 7 of them gate
  skills with a co-located `rules/<gate>.md` wrapper. One skill,
  `s-a-c-docs-to-docs-site`, additionally ships the repo's only executable
  code: [publish_docs.py](./skills/s-a-c-docs-to-docs-site/publish_docs.py)
  (fail-closed docs publisher: `main`, `PublishError`, `Config`, `analyze`,
  `apply_publication`, `walk_sources`, `expected_entries`, `validate_prior`,
  `smoke_check`, `parser`; constants `SCHEMA="docs-to-docs-site"`, `VERSION=1`)
  and [test_publish_docs.py](./skills/s-a-c-docs-to-docs-site/test_publish_docs.py)
  (unittest subprocess suite, 23 tests). Each skill's contract is its own
  `SKILL.md` (e.g. [s-a-c-code-style-router/SKILL.md](./skills/s-a-c-code-style-router/SKILL.md));
  sibling skills cross-reference each other by name (e.g. the router sends
  JavaScript CLI work to `s-a-c-javascript-cli-style`).
- `graphify-out/` - Generated knowledge-graph output (dated `YYYY-MM-DD`
  snapshot folders with `graph.json`/`GRAPH_REPORT.md`/`manifest.json`, AST and
  semantic caches, and top-level `graph.json`/`GRAPH_REPORT.md`/`GRAPH_TREE.html`),
  produced by `graphify update .` (regenerate, never hand-edit). **Excluded
  from the shipped skill pack**; not part of any published skill.

## Global Invariants

- One skill per folder: `skills/<name>/SKILL.md`. Every skill `name` is
  `s-a-c-` prefixed, unique, and trigger-descriptive; `SKILL.md` frontmatter
  carries `name` + `description` only (optional `metadata.internal: true`).
  [AGENTS.md: Conventions]
- Skills are PORTABLE: no hardcoded machine paths, hostnames, or workspace
  identifiers; workspace-specific values become `<PLACEHOLDER: …>` markers
  (verified: 17 in `s-a-c-governed-memory-substrate`, 2 in
  `s-a-c-proton-pass-cli`). [AGENTS.md: Conventions]
- Gate architecture: `SKILL.md` is the single source of the gate body; the
  co-located `rules/<gate>.md` only enforces `alwaysApply: true` routing to
  that skill (all 7 wrappers verified). HARD-GATE rule blocks inside a skill
  body appear as a top-of-body `> **Gate (must):**` callout (present in
  `s-a-c-git-write-gate` and `s-a-c-debug-confirmation-gate`).
  [AGENTS.md: Always-on gate wrappers]
- Installation is not enforcement: `npx skills` installs opt-in skills only;
  a gate becomes always-on only when its wrapper is copied into the consumer
  agent's rules location. [README: Always-on wrappers]
- Workspace parity: canonical skill copies live in the author's chezmoi-managed
  workspace (`~/.config/agents/skills`); repo-side `SKILL.md` and helper files
  must stay byte-identical to them, while `rules/` wrappers are compared by
  route-target, not bytes (enforced by the workspace `scripts/agent-skills-parity`
  verifier). [README: Syncing from the workspace]
- Publisher fail-closed posture (in `publish_docs.py`): source symlinks and
  symlink destination components are rejected; `.md` sources integrate as
  symlinks under `src/content/docs/<namespace>/`, `.html`/assets as generated
  copies under `public/<namespace>/`; the prior ownership manifest must match
  schema/version/namespace/realpaths exactly, or apply refuses; stale owned
  paths require `--apply --prune`. [publish_docs.py:PublishError, make_config,
  validate_prior, main]

## Global Side Effects

- Repo level: none — the pack is static content; installing publishes skill
  folders (including `rules/`) into consumer agent config locations only when
  `npx skills add` is run.
- `publish_docs.py --apply` writes into an external docs-site root (default
  `~/infra/docs-site`): creates Markdown symlinks and public copies in the
  target namespace, writes an ownership manifest and a mkdir-based publication
  lock under `.docs-to-docs-site/`, stages/backs up transactionally, and rolls
  back on failure. [publish_docs.py:apply_publication, acquire_apply_lock]
- Skill bodies direct consuming agents to perform shell, git, documentation,
  and credential operations (`pass-cli` via Proton Pass) in their host
  workspace; the gates exist to keep those operations confirmed and auditable.

## System Verification

- Run: `cd skills/s-a-c-docs-to-docs-site && python3 -m unittest test_publish_docs -q`
  (the repo's only automated suite; verified green — 23 tests, 2 skipped).
- Skill-discovery/frontmatter check per AGENTS.md: `npx skills add ./ --list`
  from a checkout; every `SKILL.md` must carry valid, unique `name` +
  `description` frontmatter.

## License

MIT — see [LICENSE](./LICENSE).
