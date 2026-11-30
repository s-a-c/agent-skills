---
title: Shared Documentation Formats
description: Keep Markdown and HTML documentation in parity — same metadata, structure, navigation, links, assets, and accessibility. Use when creating or updating any documentation .md or .html document.
tableOfContents:
  minHeadingLevel: 2
  maxHeadingLevel: 3
type: reference
tags: [agents, documentation]
created: 2026-08-09
updated: 2026-11-30
name: s-a-c-doc-format-parity
---

# Shared Documentation Formats

> **Core rule:** Treat `.md` and `.html` as two renderings of the same documentation contract. Keep identity, structure, navigation, links, assets, and accessibility equivalent.

<details>
  <summary style="font-size: 1.25em; font-weight: bold; margin: 0.83em 0; cursor: pointer;">
    Expand for Table of Contents
  </summary>

- [1. Scope and format parity](#1-scope-and-format-parity)
- [2. Metadata contract](#2-metadata-contract)
  - [2.1. `type` vocabulary](#21-type-vocabulary)
  - [2.2. Frontmatter is mandatory for build health](#22-frontmatter-is-mandatory-for-build-health)
- [3. Document shape and navigation](#3-document-shape-and-navigation)
- [4. Paths, assets, links, and IDs](#4-paths-assets-links-and-ids)
- [5. Accessibility and visual content](#5-accessibility-and-visual-content)
- [6. Narrow legacy and R\&D overrides](#6-narrow-legacy-and-rd-overrides)
- [7. Actionable examples](#7-actionable-examples)
- [8. See Also](#8-see-also)

</details>

---

## 1. Scope and format parity

- Apply this rule to every documentation `.md` and `.html` document, including contents pages, indexes, guides, references, and rendered companions.
- Keep the same information architecture in both formats: metadata, title, numbered sections, heading-derived TOC/navigation, path references, links, assets, and accessibility text must describe the same document.
- A repository may add stricter renderer requirements, but it must preserve the contract below. Do not invent a second metadata vocabulary for HTML.

## 2. Metadata contract

Every covered document carries this YAML front matter block, in this exact order (an Open Knowledge Format-compatible contract):

```yaml
---
type: <closed vocabulary value>        # required
title: <display name>                  # required; equals the visible title / source H1
description: <one-line summary>        # required; feeds index.md pages and query previews
tags: [<tag>, ...]                     # required; may be an empty list
timestamp: YYYY-MM-DD                  # required; last-modified, ISO 8601 date
provenance: agent|human|mixed          # required; who authored the document
status: draft|stable|stale|deprecated  # required; lifecycle state
related: [docs/<id>, wiki/<id>, ...]   # optional; portable edge set
resource: <URI>                        # optional; canonical asset URI
---
```

- `timestamp` records the last-modified date; it replaces the former `created`/`updated` pair. Original-creation dates live in git history; the contract does not carry them.
- `provenance` states authorship: generator-assisted documents default to `agent`, hand-written ones to `human`, co-edited ones to `mixed`.
- `status` tracks the lifecycle: `draft` while forming, `stable` when trustworthy, `stale` when known-drifted, `deprecated` when retired without deletion.
- `related` edges reference the workspace's stable document identifier under one of two namespaces: `docs/<id>` for edges inside `~/docs`, `wiki/<id>` for portable edges to OKF concepts outside it. `<id>` is the path-derived numeric prefix (see `s-a-c-doc-tree-prefixes` §1.1).
- `resource` names the canonical URI of the primary asset an `entity` or `reference` document describes; omit it elsewhere.
- `tableOfContents` is no longer part of the shared contract. The docs-site schema keeps it optional with its `{minHeadingLevel: 2, maxHeadingLevel: 3}` default; a file carries it only when deviating from that default. Other renderer-specific keys require an explicit allowlist.
- Never backslash-escape `[` or `]` in YAML frontmatter. Write native YAML flow lists such as `tags: [deployment, operations]` and `related: [docs/0501, docs/0507]`, never `\[...\]` (which YAML parses as a literal string rather than a list).

- **Markdown (`.md`):** Put YAML frontmatter before the body and before the H1.
- **HTML (`.html`):** Put an equivalent comment block immediately before `<!DOCTYPE html>`, with no bytes or markup between the comment and doctype; same fields, same order.

```md
---
type: playbook
title: Deployment Guide
description: Safe steps for deploying the service
tags: [deployment, operations]
timestamp: 2026-07-23
provenance: agent
status: stable
---

# Deployment Guide
```

```html
<!--
type: playbook
title: Deployment Guide
description: Safe steps for deploying the service
tags: [deployment, operations]
timestamp: 2026-07-23
provenance: agent
status: stable
-->
<!DOCTYPE html>
```

Do not hide document identity in a filename, page title, or CSS only. The metadata `title` must match the visible document title and the single source Markdown H1; all required metadata must remain machine-readable in either format.

### 2.1. `type` vocabulary

`type` is a closed set: the OKF core types plus the structural navigation types and `handoff` (established across `~/docs`):

| `type`      | Use for                                               |
| ----------- | ----------------------------------------------------- |
| `concept`   | Explanatory knowledge document (OKF core type)        |
| `playbook`  | How-to / user guide / operational runbook             |
| `reference` | Reference material (APIs, configs, catalogs)          |
| `entity`    | A thing with identity in the domain (pairs with `resource`) |
| `decision`  | Decision record (architecture decisions, was `adr`)   |
| `spec`      | Design spec                                           |
| `plan`      | Implementation plan                                   |
| `research`  | Research / investigation output                       |
| `report`    | Presented findings; historical records such as adopted proposals |
| `index`     | A section hub / landing index page (structural)       |
| `contents`  | A structural folder-contents page (lists every child) |
| `handoff`   | A session/agent handoff document                      |

Legacy values map mechanically: `guide` → `playbook`, `adr` → `decision`, `runbook` → `playbook`, `proposal` → `report`; `overview` is retired. `tags` is an open list; prefer an existing tag (`superpowers`, `desktop`, `memory`, `architecture`, `home`, `agents`, `understand-anything`, `documentation`, `caddy`, …) over minting a new one.

### 2.2. Frontmatter is mandatory for build health

This is not just a convention — it is a **build requirement**. The home docs site (`infra/docs-site`, Astro + Starlight) symlinks `src/content/docs → ~/docs` and ingests every `.md` file as a Starlight content-collection entry. Every Markdown and HTML document under `~/docs` must carry the required front matter fields (`type` through `status`) before it lands on `main`; the docs-site schema validates the custom fields and the HTML verifier checks the equivalent comment block. The source Markdown H1 remains for contract validation, while the Starlight Markdown processor removes it from rendered body output because the custom `PageTitle` component owns the visible H1.

## 3. Document shape and navigation

- Provide one document title: exactly one plain H1 in Markdown and exactly one visible H1 in HTML, plus the HTML `<title>` element. All visible titles must match the metadata `title`.
- Number every H2, H3, and H4 hierarchically (`## 1.`, `### 1.1.`, `#### 1.1.1.`). Do not skip a level or reset numbering inside a document.
- Put a complete heading-derived TOC immediately after the Markdown H1. In HTML, provide an equivalent semantic `<nav aria-label="Table of contents">` near the document introduction. Include every H2-H4 heading exactly once, in document order, with nested links.
- Every documentation folder follows its repository path/navigation contract: its structural contents page lists every direct child (including non-Markdown assets) with relative links, and its semantic index links relevant topics to headings. Link a child folder through that folder's contents page.
- Keep navigation equivalent across `.md` and `.html`; a styled visual menu is not a substitute for heading-derived links.

## 4. Paths, assets, links, and IDs

- Respect the repository's path-prefix grammar. In a `docs/` tree governed by a path-prefix rule, use unique path-derived prefixes, reserved contents/index pages, and valid sibling tails; do not create a parallel prefix scheme.
- Use relative links for repository-local documents and assets. Link to the actual target, preserve the target's stable path, and do not link to temporary, generated, or ignored files.
- Markdown TOC links use the target renderer's stable heading fragments. Keep heading text and punctuation stable; do not rely on an accidental slug that changes when formatting changes.
- Heading text must not contain emoji variation selectors (VS15/VS16, `U+FE0E`/`U+FE0F`); use the single-codepoint emoji form. The selector survives some anchor sluggers and not others, so a multi-codepoint emoji gives the same heading different ids per renderer — see `s-a-c-doc-tree-prefixes` §5 for the divergence details. `scripts/documentation-structure check` rejects them and `normalize` strips them.
- HTML H2-H4 headings that are navigation targets have explicit, unique, lowercase kebab-case `id` values. Update all inbound links when an intentional identity change is unavoidable.
- List direct non-Markdown assets in folder contents navigation. Give every referenced asset a meaningful name and keep its relative path stable.

## 5. Accessibility and visual content

- Meet WCAG 2.1 AA basics: sufficient contrast, visible focus, no color-only meaning, readable text, and logical keyboard order.
- Every meaningful image, chart, diagram, screenshot, and rendered visual has useful alt text (`![alt](...)` in Markdown or `alt="..."` in HTML) or a nearby text summary when alt text cannot carry the detail. Mark an image decorative only when it adds no information.
- HTML links and controls must be semantic and keyboard accessible. Use `<a href>` for navigation and `<button>` for actions; do not make a clickable `div` or span. Provide a visible focus state and an accessible name.
- Every Mermaid block and standalone `.mmd` source begins with YAML frontmatter. Use the recommended **`redux-dark-color`** theme and set `themeVariables.fontSize` to `16px`. This theme/palette is a portable default; a repository may override it with an explicit, documented substitute.
- Use the shared **Catppuccin Mocha** palette consistently (the recommended default, overridable by repository config): Base `#1e1e2e` for the canvas and edge-label backgrounds, Text `#cdd6f4` for text on dark surfaces, Blue `#89b4fa`, Mauve `#cba6f7`, and Teal `#94e2d5` for primary/secondary/tertiary fills, Sapphire `#74c7ec` for strokes and edges, Lavender `#b4befe` for secondary borders, Sky `#89dceb` for tertiary borders, and Surface0 `#313244` for clusters. Use Base text (`#1e1e2e`) on the bright accent fills and Text (`#cdd6f4`) on dark fills.
- Keep text/background pairs at or above WCAG AA contrast (4.5:1 for normal text); keep edges and other graphical marks visibly distinct from their background. Do not use color alone to encode meaning.
- Extend the shared `themeVariables` with diagram-specific configuration rather than replacing it. Use `sequence`, `journey`, and `er` configuration for renderer-owned colors and layout. ER diagrams use `direction TB`, and may use `defaultRenderer: elk` with explicit spacing for readable portrait layouts.
- Use `UpdateElementStyle` and `UpdateRelStyle` for C4 node and relationship styling. If a renderer ignores a label color, use a narrowly scoped `%%{init: {"themeCSS": ...}}%%` directive for that label only; do not apply a global text override that reduces contrast inside bright nodes.
- Quote labels containing spaces, punctuation, or parser-sensitive characters with double quotes. Keep simple identifiers and ER relationship roles unquoted when the Mermaid grammar accepts them. Split dense diagrams into focused views instead of shrinking labels. Supply alt text or a text summary for the rendered diagram.

```mermaid
---
title: Diagram Title
config:
  theme: redux-dark-color
  themeVariables:
    background: "#1e1e2e"
    primaryColor: "#89b4fa"
    primaryTextColor: "#1e1e2e"
    primaryBorderColor: "#74c7ec"
    lineColor: "#74c7ec"
    secondaryColor: "#cba6f7"
    secondaryTextColor: "#1e1e2e"
    secondaryBorderColor: "#b4befe"
    tertiaryColor: "#94e2d5"
    tertiaryTextColor: "#1e1e2e"
    tertiaryBorderColor: "#89dceb"
    mainBkg: "#89b4fa"
    secondBkg: "#cba6f7"
    tertiaryBkg: "#94e2d5"
    textColor: "#cdd6f4"
    nodeBorder: "#74c7ec"
    clusterBkg: "#313244"
    clusterBorder: "#b4befe"
    edgeLabelBackground: "#1e1e2e"
    titleColor: "#cdd6f4"
    fontSize: 16px
---
flowchart TD
    start["Start"] --> finish["Finish"]
```

## 6. Narrow legacy and R&D overrides

An explicit, discoverable legacy or R&D override may relax presentation only: for example, emoji, decorative layout, collapsible styling, or renderer-specific TOC presentation. It may not remove or weaken metadata, document identity, heading/link safety, stable IDs, path safety, asset coverage, keyboard access, alt text/text summaries, contrast, or Mermaid readability minimums. Keep the override local to the smallest tree and state which presentation choice it changes.

### 6.1. Structural exemptions (cross-reference)

Structural exemptions for asset and working directories are defined in §6.1 of `s-a-c-doc-tree-prefixes`. When a repository declares those exemptions, this skill follows the same table: asset directories are fully exempt from the Markdown metadata contract; working directories retain the frontmatter requirement but are exempt from document shape and heading rules. Mermaid `.mmd` sources in any directory still follow §5.

## 7. Actionable examples

- Before adding a document, create the required metadata fields (`type` through `status`), one H1, numbered H2-H4 sections, and a TOC containing every section.
- Before adding an image or Mermaid diagram, add its alt text or summary, verify contrast, and add the asset to the containing folder's contents page.
- Before renaming a heading or HTML `id`, search its inbound links and update them in the same change; preserve the old identity when compatibility is required.

## 8. See Also

- `s-a-c-doc-tree-prefixes` — the path-prefix grammar this skill assumes.
- `s-a-c-software-doc-lifecycle` — decision flow that fills these documents.
