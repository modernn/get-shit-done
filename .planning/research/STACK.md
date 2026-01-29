# Technology Stack: Obsidian Integration

**Project:** GSD Obsidian Integration
**Researched:** 2026-01-28
**Overall confidence:** HIGH (verified against GitHub releases, official docs, and community sources)

---

## Executive Summary

The Obsidian integration for GSD does NOT require building a custom Obsidian plugin for v1. Instead, GSD generates pre-configured vault structures (`.obsidian/` folders with JSON config, community plugin references, Dataview queries, and Kanban boards) using **only Node.js filesystem operations** -- zero new runtime dependencies. The stack is: write JSON config files + markdown templates with embedded Dataview DQL queries + pre-formatted Kanban markdown + JSON Canvas files. Community plugins (Dataview, Templater, Kanban, Shell Commands) handle the rendering inside Obsidian. A custom Obsidian plugin is deferred to v2.

---

## Recommended Stack

### Core: GSD Integration Layer (Node.js filesystem only)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Node.js built-ins | >= 16.7.0 | `fs`, `path`, `os` for file generation | Zero-dependency constraint from GSD core. All Obsidian config files are JSON or Markdown -- writable with `fs.writeFileSync`. |
| JSON | N/A | `.obsidian/` config files, `.canvas` files | Obsidian stores ALL configuration as JSON files. No binary formats. |
| Markdown + YAML frontmatter | N/A | Dashboard templates, Kanban boards, notes | Obsidian is a Markdown-first tool. Every generated file is plain `.md` with YAML frontmatter. |

**Confidence: HIGH** -- This matches GSD's existing zero-dependency architecture exactly.

### Community Plugins (User-Installed, GSD Provides Config)

| Plugin | Latest Version | Plugin ID | Purpose | Downloads | Status |
|--------|---------------|-----------|---------|-----------|--------|
| **Dataview** | 0.5.70 | `dataview` | Dynamic dashboards, TABLE/TASK/LIST queries over frontmatter | 10M+ | Maintained by @holroy; slow release cadence but stable |
| **Templater** | 2.18.0 | `templater-obsidian` | Template insertion with JavaScript user scripts | 3.5M+ | Actively maintained, January 2026 release |
| **Kanban** | 2.0.51 | `obsidian-kanban` | Visual task boards from markdown files | 2M+ | Seeking new maintainers; last release ~2024 |
| **Shell Commands** | 0.23.0 | `obsidian-shellcommands` | Execute GSD CLI commands from Obsidian | 500K+ | Last release 2024-11-10; stable but slow development |

**Confidence: HIGH** -- Versions verified against GitHub releases pages. All four plugins are in the top tier of Obsidian community plugins by download count.

### Obsidian Core Plugins (Built-in, GSD Enables via Config)

| Plugin | Internal ID | Purpose | Why Enable |
|--------|-------------|---------|------------|
| Canvas | `canvas` | Visual roadmap views (.canvas files) | GSD generates JSON Canvas files for phase dependency visualization |
| Properties | `properties` | YAML frontmatter editing UI | Users can edit phase status, tags without touching raw YAML |
| Tags | `tag-pane` | Tag browser panel | Navigate by GSD tags (gsd/phase, gsd/status) |
| Outline | `outline` | Document outline panel | Navigate large GSD documents |
| Backlinks | `backlink` | See what links to current note | Trace requirement/phase/plan relationships |
| Graph | `graph` | Visual node graph | See project structure as connected graph |
| Search | `global-search` | Full-text search | Search across all GSD artifacts |
| Bookmarks | `bookmarks` | Pin important notes | Quick access to Dashboard, Roadmap, State |

**Confidence: HIGH** -- Core plugin IDs verified against vault template repositories on GitHub.

### v2 Only: Custom Obsidian Plugin (Deferred)

| Technology | Version | Purpose | Why Defer |
|------------|---------|---------|-----------|
| TypeScript | ^5.x | Plugin source language | Standard for Obsidian plugin development |
| Obsidian API | `obsidian` npm package | Plugin base class, vault access, UI components | Provides `Plugin`, `Modal`, `Setting`, `Notice` classes |
| esbuild | ^0.24.x | Bundle TypeScript to single `main.js` | Fast bundler; official sample plugin uses esbuild |
| `manifest.json` | v1.0.0 | Plugin metadata (id, name, version, minAppVersion) | Required by Obsidian plugin loader |

**Why defer:** v1 achieves 90% of value using community plugins + generated config files. A custom plugin adds deep integration (auto-refresh dashboards, custom views, status bar) but requires ongoing maintenance against Obsidian API changes. Ship v1 without it, validate with users, build v2 plugin based on feedback.

**Confidence: HIGH** -- Obsidian plugin development stack is well-documented and stable.

---

## Obsidian Vault Configuration (The ".obsidian" Folder)

This is the critical technical detail for GSD: we generate this folder structure programmatically.

### Complete `.obsidian/` Structure GSD Must Generate

```
.planning/.obsidian/
  app.json                          # Editor and vault behavior settings
  appearance.json                   # Theme, font, CSS snippet toggles
  core-plugins.json                 # JSON array of enabled core plugin IDs
  core-plugins-migration.json       # JSON object {pluginId: true/false}
  community-plugins.json            # JSON array of enabled community plugin IDs
  workspace.json                    # Default layout (optional, auto-created by Obsidian)
  plugins/                          # Community plugin folders
    dataview/
      main.js                       # Plugin code (downloaded or user-installed)
      manifest.json                 # Plugin metadata
      data.json                     # Plugin settings (GSD pre-configures)
      styles.css                    # Plugin styles (if any)
    templater-obsidian/
      main.js
      manifest.json
      data.json
    obsidian-kanban/
      main.js
      manifest.json
      data.json
    obsidian-shellcommands/
      main.js
      manifest.json
      data.json
  snippets/                         # Custom CSS snippets
    gsd-dashboard.css               # Dashboard styling
  themes/                           # (empty -- use default theme)
```

**Confidence: HIGH** -- Structure verified against multiple vault template repos and Obsidian help docs.

### Configuration File Formats

#### `app.json` (Vault Settings)

```json
{
  "showFrontmatter": true,
  "foldHeading": true,
  "foldIndent": true,
  "showLineNumber": false,
  "strictLineBreaks": false,
  "readableLineLength": true,
  "defaultViewMode": "preview",
  "livePreview": true,
  "attachmentFolderPath": ".attachments"
}
```

**Key setting:** `"showFrontmatter": true` -- Users need to see/edit YAML frontmatter for GSD metadata.

#### `appearance.json`

```json
{
  "accentColor": "",
  "cssTheme": "",
  "enabledCssSnippets": ["gsd-dashboard"]
}
```

#### `core-plugins.json` (Array of Enabled Plugin IDs)

```json
[
  "file-explorer",
  "global-search",
  "switcher",
  "graph",
  "backlink",
  "canvas",
  "outgoing-link",
  "tag-pane",
  "properties",
  "page-preview",
  "note-composer",
  "command-palette",
  "editor-status",
  "bookmarks",
  "outline",
  "word-count",
  "file-recovery"
]
```

#### `core-plugins-migration.json` (Object with Boolean Values)

```json
{
  "file-explorer": true,
  "global-search": true,
  "switcher": true,
  "graph": true,
  "backlink": true,
  "canvas": true,
  "outgoing-link": true,
  "tag-pane": true,
  "properties": true,
  "page-preview": true,
  "note-composer": true,
  "command-palette": true,
  "editor-status": true,
  "bookmarks": true,
  "outline": true,
  "word-count": true,
  "file-recovery": true,
  "daily-notes": false,
  "templates": false,
  "slash-command": false,
  "audio-recorder": false,
  "workspaces": false,
  "markdown-importer": false,
  "zk-prefixer": false,
  "random-note": false,
  "publish": false,
  "sync": false,
  "slides": false
}
```

**Note:** We disable `templates` (core) because Templater (community) replaces it. We disable `daily-notes` (core) because GSD does not use daily notes.

#### `community-plugins.json` (Array of Enabled Plugin IDs)

```json
[
  "dataview",
  "templater-obsidian",
  "obsidian-kanban",
  "obsidian-shellcommands"
]
```

**CRITICAL:** This file lists plugins the vault expects to be enabled. The actual plugin code (`main.js`, `manifest.json`) must be in `.obsidian/plugins/<plugin-id>/`. GSD has two strategies:

1. **Recommended approach (v1):** Generate this JSON file + a `SETUP-GUIDE.md` instructing users to install plugins manually via Obsidian Settings > Community Plugins. Obsidian will recognize the plugin IDs and show them as "not installed" in the UI.

2. **Automatic approach (v1.5):** Download plugin releases from GitHub API (`https://github.com/{repo}/releases/latest/download/{file}`) and place `main.js`, `manifest.json`, `styles.css` into `.obsidian/plugins/{id}/`. This pre-installs plugins without user action.

**Recommendation: Start with approach 1.** Approach 2 requires network access during install, adds download failure handling, and may conflict with user's existing plugin versions. Approach 1 is simpler and respects Obsidian's plugin security model (user must explicitly enable community plugins in Obsidian settings).

**Confidence: HIGH** -- Plugin installation mechanism verified against Obsidian Help docs and community forum posts.

---

## Dataview Query Language (DQL) -- The Dashboard Engine

### Why DQL Over DataviewJS

| Criterion | DQL | DataviewJS |
|-----------|-----|------------|
| Security | Sandboxed, read-only | Full JS access (can modify vault) |
| Ease of authoring | SQL-like, readable | Requires JavaScript knowledge |
| Maintenance burden | Low (declarative) | High (imperative code) |
| GSD user skill requirement | None (copy-paste) | JavaScript proficiency |
| Sufficient for dashboards | Yes | Overkill |

**Recommendation: Use DQL for all v1 dashboards.** DataviewJS is only needed for complex custom rendering (v2). DQL covers 100% of GSD's dashboard needs: tables of phases, task lists, filtered views by status, sorted by date.

**Confidence: HIGH** -- Verified against Dataview docs at blacksmithgu.github.io.

### DQL Query Syntax for GSD Dashboards

#### Query Structure

```
<QueryType> [optional fields]
FROM <source>
WHERE <condition>
SORT <field> [ASC/DESC]
GROUP BY <field>
LIMIT <number>
```

**Query Types:** TABLE, LIST, TASK, CALENDAR

#### GSD-Specific Dashboard Queries

**Phase Overview Table (ROADMAP equivalent):**
```dataview
TABLE status AS "Status", phase-number AS "Phase", description AS "Description"
FROM "phases"
WHERE type = "phase"
SORT phase-number ASC
```

**Active Tasks:**
```dataview
TASK
FROM "phases"
WHERE !completed AND status = "in-progress"
SORT file.name ASC
```

**Recent Activity (last 7 days):**
```dataview
TABLE file.mtime AS "Modified", type AS "Type"
FROM ""
WHERE file.mtime >= date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 20
```

**Plans by Phase:**
```dataview
TABLE wave AS "Wave", status AS "Status"
FROM "phases"
WHERE type = "plan" AND phase = "01"
SORT wave ASC
```

**All TODOs:**
```dataview
LIST
FROM "todos"
SORT file.ctime DESC
```

**Requirements Traceability:**
```dataview
TABLE req-id AS "ID", status AS "Status", phase AS "Phase"
FROM ""
WHERE req-id
SORT req-id ASC
```

**Confidence: MEDIUM** -- Query syntax verified against Dataview docs. Actual field names depend on GSD frontmatter conventions (defined below).

### Dataview Plugin Settings (`data.json`)

GSD should pre-configure Dataview with these settings:

```json
{
  "renderNullAs": "-",
  "taskCompletionTracking": true,
  "taskCompletionUseEmojiShorthand": false,
  "taskCompletionText": "completion",
  "taskCompletionDateFormat": "yyyy-MM-dd",
  "recursiveSubTaskCompletion": false,
  "warnOnEmptyResult": true,
  "refreshEnabled": true,
  "refreshInterval": 2500,
  "defaultDateFormat": "yyyy-MM-dd",
  "defaultDateTimeFormat": "yyyy-MM-dd HH:mm",
  "maxRecursiveRenderDepth": 4,
  "tableIdColumnName": "File",
  "tableGroupColumnName": "Group",
  "enableDataviewJs": false,
  "enableInlineDataviewJs": false,
  "enableInlineDataview": true,
  "prettyRenderInlineFields": true,
  "prettyRenderInlineFieldsInLivePreview": true
}
```

**Key decisions:**
- `enableDataviewJs: false` -- Disabled by default for security. GSD v1 uses DQL only.
- `refreshInterval: 2500` -- 2.5 second refresh keeps dashboards responsive.
- `taskCompletionTracking: true` -- Checking a task in Dataview updates the source file.

**Confidence: MEDIUM** -- Settings based on Dataview docs and community conventions. Exact default values may vary by version.

### Emerging Alternative: Obsidian Bases (Core Plugin)

Obsidian Bases is a new first-party plugin providing Notion-style database views over frontmatter properties. It is faster than Dataview, has a visual query builder, and is actively developed by the Obsidian team.

**Status:** Available in recent Obsidian versions. Two views only (table, list). No TASK view. No DQL-equivalent code queries. Cannot aggregate tasks from multiple files.

**Recommendation for GSD:** Do NOT target Bases for v1. Dataview is mature, documented, and covers all GSD use cases (especially TASK queries for to-do aggregation). Bases lacks TASK view and inline metadata support that GSD needs. Revisit for v2 when Bases matures.

**Confidence: MEDIUM** -- Bases is evolving rapidly. Assessment may change by v2 timeline.

---

## YAML Frontmatter Conventions for GSD Files

### Standard GSD Frontmatter Schema

Every GSD-generated markdown file should include YAML frontmatter for Dataview queryability.

#### Phase Context/Plan Files

```yaml
---
type: plan
phase: "01"
phase-name: "setup"
wave: 1
status: pending
created: 2026-01-28
tags:
  - gsd
  - gsd/plan
  - gsd/phase-01
---
```

#### Roadmap File

```yaml
---
type: roadmap
project: "My Project"
created: 2026-01-28
tags:
  - gsd
  - gsd/roadmap
---
```

#### State File

```yaml
---
type: state
current-phase: "01"
current-status: planning
last-updated: 2026-01-28
tags:
  - gsd
  - gsd/state
---
```

#### TODO Items

```yaml
---
type: todo
priority: medium
source-phase: "01"
created: 2026-01-28
tags:
  - gsd
  - gsd/todo
---
```

### Frontmatter Best Practices (Obsidian-Specific)

1. **Keep frontmatter flat.** Obsidian does not natively support nested YAML properties well. Use `phase-name` not `phase: { name: ... }`.

2. **Use plural property names** for lists: `tags` not `tag`, `aliases` not `alias`, `cssclasses` not `cssclass`. Singular forms are deprecated since Obsidian 1.9.

3. **Do not use `#` in tag values** inside frontmatter. Write `gsd/plan` not `#gsd/plan`. The hashtag prefix makes YAML tags invalid.

4. **Quote values containing special characters.** Wrap in quotes if the value contains colons, brackets, or other YAML-special characters.

5. **Use ISO date format** (`yyyy-MM-dd`) for all date properties. This matches Dataview's default date parsing.

6. **Reserve Obsidian-native properties:** `tags`, `aliases`, `cssclasses`, `publish`, `description` have special meaning in Obsidian. Use them correctly.

7. **Use `type` as the primary discriminator.** Every GSD file gets a `type` field (roadmap, plan, phase, state, todo, research, summary, verification, uat). This enables `WHERE type = "plan"` queries.

**Confidence: HIGH** -- Frontmatter conventions verified against Obsidian help docs and Dataview documentation.

---

## Kanban Board Format

### Markdown Structure

Kanban boards are plain `.md` files with special frontmatter and heading-based lanes:

```markdown
---
kanban-plugin: basic
---
## Pending

- [ ] [[phases/01-setup/01-01-PLAN|Phase 1: Setup]]
- [ ] [[phases/02-auth/02-01-PLAN|Phase 2: Auth]]

## In Progress

- [ ] [[phases/03-core/03-01-PLAN|Phase 3: Core Features]]

## Complete

- [x] [[phases/00-init/00-01-PLAN|Phase 0: Init]]

## Blocked



%% kanban:settings
```json
{"kanban-plugin":"basic","list-collapse":[false,false,false,false],"date-picker-enabled":false}
```
%%
```

**Key details:**
- `kanban-plugin: basic` in frontmatter triggers Kanban rendering
- `## Heading` creates lanes/columns
- `- [ ]` and `- [x]` create cards (with optional wiki-links)
- `%% kanban:settings ... %%` block at end stores board configuration as a Markdown comment
- Cards can contain wikilinks (`[[note]]`), dates (`@{2026-01-28}`), and plain text

**Confidence: HIGH** -- Format verified against Kanban plugin docs and community examples.

---

## JSON Canvas Format (.canvas)

### Specification

JSON Canvas (formerly Obsidian Canvas format) is an open file format, MIT-licensed, at version 1.0. Files use `.canvas` extension and contain two arrays: `nodes` and `edges`.

### GSD Roadmap Canvas Example

```json
{
  "nodes": [
    {
      "id": "phase-01",
      "type": "file",
      "file": "phases/01-setup/CONTEXT.md",
      "x": 0,
      "y": 0,
      "width": 300,
      "height": 200,
      "color": "4"
    },
    {
      "id": "phase-02",
      "type": "file",
      "file": "phases/02-auth/CONTEXT.md",
      "x": 400,
      "y": 0,
      "width": 300,
      "height": 200,
      "color": "4"
    },
    {
      "id": "phase-03",
      "type": "file",
      "file": "phases/03-core/CONTEXT.md",
      "x": 200,
      "y": 300,
      "width": 300,
      "height": 200,
      "color": "1"
    },
    {
      "id": "group-milestone",
      "type": "group",
      "label": "Milestone 1",
      "x": -50,
      "y": -50,
      "width": 800,
      "height": 600
    }
  ],
  "edges": [
    {
      "id": "e1",
      "fromNode": "phase-01",
      "fromSide": "bottom",
      "toNode": "phase-03",
      "toSide": "top",
      "toEnd": "arrow",
      "label": "depends on"
    },
    {
      "id": "e2",
      "fromNode": "phase-02",
      "fromSide": "bottom",
      "toNode": "phase-03",
      "toSide": "top",
      "toEnd": "arrow",
      "label": "depends on"
    }
  ]
}
```

### Color Presets (for phase status mapping)

| Preset | Number | Color | GSD Mapping |
|--------|--------|-------|-------------|
| Red | `"1"` | Red | Blocked |
| Orange | `"2"` | Orange | Needs attention |
| Yellow | `"3"` | Yellow | Planning |
| Green | `"4"` | Green | In progress |
| Cyan | `"5"` | Cyan | Complete |
| Purple | `"6"` | Purple | Research needed |

Also supports hex: `"#FF0000"`.

### Node Types for GSD

| Node Type | Use Case | Properties |
|-----------|----------|------------|
| `file` | Phase context files, plans, summaries | `file` (vault-relative path), `subpath` (optional heading link) |
| `text` | Phase status labels, notes | `text` (markdown content) |
| `group` | Milestone grouping | `label` (milestone name) |
| `link` | External references | `url` |

**Confidence: HIGH** -- JSON Canvas spec verified at jsoncanvas.org/spec/1.0/.

---

## Templater Configuration

### Plugin Settings (`data.json`)

```json
{
  "templates_folder": "_templates",
  "templates_pairs": [],
  "trigger_on_file_creation": false,
  "auto_jump_to_cursor": true,
  "enable_system_commands": false,
  "enable_folder_templates": false,
  "syntax_highlighting": true,
  "enabled_templates_hotkeys": [],
  "command_timeout": 5,
  "enable_ribbon_icon": true,
  "user_scripts_folder": "_scripts",
  "user_system_command_functions": []
}
```

**Key decisions:**
- `templates_folder: "_templates"` -- GSD places Obsidian templates in `_templates/` within the vault
- `user_scripts_folder: "_scripts"` -- For Templater JavaScript user scripts (v2 feature)
- `enable_system_commands: false` -- Security default. Shell Commands plugin handles this instead.
- `trigger_on_file_creation: false` -- GSD generates files; auto-templating would interfere

### GSD Template Example (Templater syntax)

```markdown
---
type: phase-discussion
phase: "<% tp.system.prompt("Phase number?") %>"
created: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - gsd
  - gsd/discussion
---

# Phase <% tp.system.prompt("Phase number?") %> Discussion

## Context

<% tp.file.cursor(1) %>

## Key Questions

1. <% tp.file.cursor(2) %>

## Decisions

| Decision | Rationale | Date |
|----------|-----------|------|
| | | <% tp.date.now("YYYY-MM-DD") %> |
```

**Confidence: MEDIUM** -- Templater syntax verified against docs. Template content is GSD-specific and untested.

---

## Shell Commands Configuration

### Plugin Settings (`data.json`)

Shell Commands stores its configuration as a complex JSON structure in `data.json`. GSD should pre-configure commands like:

```json
{
  "settings": {
    "working_directory": "",
    "default_shell": ""
  },
  "shell_commands": {
    "cmd-plan-phase": {
      "shell_command": "echo 'Run /gsd:plan-phase in Claude Code'",
      "alias": "GSD: Plan Phase",
      "platform_specific_commands": {
        "windows": "echo Run /gsd:plan-phase in Claude Code",
        "linux": "echo 'Run /gsd:plan-phase in Claude Code'",
        "darwin": "echo 'Run /gsd:plan-phase in Claude Code'"
      }
    }
  }
}
```

**Practical limitation:** Shell Commands can execute terminal commands, but GSD commands (`/gsd:*`) are Claude Code slash commands -- they run inside Claude Code's context, not as shell commands. Shell Commands is most useful for:
- Opening Claude Code in the project directory
- Running `git status` to check project state
- Opening URLs or documentation

**For v1, recommend Shell Commands as optional.** The primary interaction model is: work in Claude Code CLI, view results in Obsidian. Not the reverse.

**Confidence: MEDIUM** -- Shell Commands data.json format is complex and version-dependent. Simplified representation shown above.

---

## CLI-to-Obsidian Integration

### Obsidian URI Scheme

Obsidian registers the `obsidian://` URI protocol. GSD can use this to open vaults/notes from CLI:

```
# Open a vault by name
obsidian://open?vault=my-project

# Open a specific note
obsidian://open?vault=my-project&file=_Dashboard

# Open by absolute path (cross-platform)
obsidian://open?path=%2Fhome%2Fuser%2Fproject%2F.planning%2F_Dashboard.md

# Shorthand
obsidian://vault/my-project/_Dashboard
```

**Cross-platform invocation:**

| Platform | Command |
|----------|---------|
| macOS | `open "obsidian://open?vault=my-project"` |
| Linux | `xdg-open "obsidian://open?vault=my-project"` |
| Windows | `start "" "obsidian://open?vault=my-project"` |

**Confidence: HIGH** -- URI scheme documented in official Obsidian Help.

### Filesystem Approach (Primary for GSD)

GSD's primary integration is **filesystem-based**, not URI-based:

1. GSD writes/updates `.md` and `.json` files in `.planning/`
2. Obsidian watches the filesystem and auto-refreshes
3. Dataview re-queries on its refresh interval (default 2.5s)
4. User sees updated dashboards without any explicit "sync" step

This is the simplest, most reliable integration. No process communication, no sockets, no IPC. Just files.

**Confidence: HIGH** -- This is how Obsidian fundamentally works (filesystem-first design).

---

## Cross-Platform Considerations

### Critical: Symlinks

**DO NOT use symlinks for v1.** Obsidian officially warns against symlinks:

> "Obsidian strongly advises against using symbolic links, warning that using symbolic links and junctions in your vault risks losing or corrupting your data, or crashing Obsidian."

Specific issues:
- Windows junction points behave differently from Unix symlinks
- Symlinks to parent folders are ignored (infinite loop protection)
- Cross-device symlinks prevent file moves in Obsidian's file explorer
- Sync services (Git, iCloud, Dropbox) handle symlinks inconsistently

**Alternative for shared templates:** Instead of symlinking global templates into project vaults, **copy templates at setup time**. Use `/gsd:obsidian-setup` to copy template files from `~/.claude/gsd/obsidian/templates/` into `.planning/_templates/`. This is slightly less DRY but 100% cross-platform safe.

**Confidence: HIGH** -- Verified against Obsidian Help docs on symbolic links.

### Path Handling

| Issue | Windows | macOS/Linux |
|-------|---------|-------------|
| Path separator | `\` | `/` |
| Home directory | `%USERPROFILE%` or `C:\Users\<name>` | `~` or `$HOME` |
| Case sensitivity | Case-insensitive filesystem | Case-sensitive (usually) |
| `.obsidian` visibility | Hidden (dot prefix not special, but `.` folders hidden in Explorer by default) | Hidden (dot prefix) |
| Max path length | 260 chars (legacy) / 32,767 (long paths) | ~1024 chars |

GSD already handles path normalization in `bin/install.js` -- the same patterns apply for Obsidian vault paths.

### Obsidian Data Locations

| Platform | Global Config | Vault Registry |
|----------|---------------|----------------|
| Windows | `%APPDATA%\obsidian\` | `%APPDATA%\obsidian\obsidian.json` |
| macOS | `~/Library/Application Support/obsidian/` | Same path + `obsidian.json` |
| Linux | `~/.config/obsidian/` | Same path + `obsidian.json` |

The vault registry (`obsidian.json`) maps vault names to filesystem paths. GSD does NOT need to modify this file -- Obsidian auto-registers vaults when opened.

---

## What NOT to Use (and Why)

### Do NOT Use: Obsidian Bases (for v1)

- Only supports table and list views (no TASK view)
- Cannot aggregate checkboxes across files
- Cannot query inline metadata
- Still maturing; API may change
- Dataview covers all GSD needs

### Do NOT Use: Datacore

- Successor to Dataview but still in early development
- API unstable, documentation sparse
- Dataview 0.5.70 is stable and sufficient

### Do NOT Use: Symlinks/Junctions

- Officially discouraged by Obsidian team
- Cross-platform incompatibility (Windows vs Unix)
- Risk of data corruption and crashes
- Copy files instead

### Do NOT Use: Obsidian Sync/Publish

- Paid features, not relevant to GSD's local-first approach
- GSD vaults are project-local (`.planning/`)

### Do NOT Use: Custom Obsidian Plugin (for v1)

- High development and maintenance cost
- Must track Obsidian API changes across versions
- Community plugins cover v1 needs entirely
- Defer to v2 based on user feedback

### Do NOT Use: DataviewJS (for v1)

- Unnecessary complexity for dashboard queries
- Security implications (full vault access)
- DQL covers all GSD table/list/task query needs
- Harder for users to customize

### Do NOT Use: Mermaid for Phase Visualization

- JSON Canvas is native to Obsidian and interactive (drag nodes, zoom)
- Mermaid diagrams are static images in Obsidian
- Canvas supports file-node linking (click node -> opens phase doc)
- Use Canvas for roadmap visualization, not Mermaid

---

## Plugin Pre-Installation Strategy

### Approach 1: Guide-Based (Recommended for v1)

GSD generates:
1. `.obsidian/community-plugins.json` with plugin IDs
2. `OBSIDIAN-SETUP.md` with step-by-step instructions:
   - Open vault in Obsidian
   - Go to Settings > Community Plugins
   - Enable community plugins (one-time toggle)
   - Search and install: Dataview, Templater, Kanban, Shell Commands
   - Restart Obsidian

**Pros:** Simple, respects user agency, no network dependency during GSD install
**Cons:** Manual steps for user

### Approach 2: Auto-Download (Consider for v1.5)

GSD downloads plugin releases from GitHub:

```javascript
// For each plugin:
const plugins = [
  { id: 'dataview', repo: 'blacksmithgu/obsidian-dataview' },
  { id: 'templater-obsidian', repo: 'SilentVoid13/Templater' },
  { id: 'obsidian-kanban', repo: 'mgmeyers/obsidian-kanban' },
  { id: 'obsidian-shellcommands', repo: 'Taitava/obsidian-shellcommands' }
];

// Download from: https://github.com/{repo}/releases/latest/download/main.js
// Download from: https://github.com/{repo}/releases/latest/download/manifest.json
// Download from: https://github.com/{repo}/releases/latest/download/styles.css
// Place in: .obsidian/plugins/{id}/
```

**Pros:** Zero manual steps for user
**Cons:** Requires network, version pinning complexity, potential conflicts with user-installed versions

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Dashboard engine | Dataview (DQL) | Obsidian Bases | Bases lacks TASK view, inline metadata |
| Dashboard engine | Dataview (DQL) | DataviewJS | Overkill; security concerns; harder to maintain |
| Task boards | Kanban plugin | Tasks plugin | Kanban is visual board; Tasks is list-based. Board better matches phase workflow. |
| Template system | Templater | Core Templates plugin | Templater supports JS user scripts, dynamic dates, prompts |
| CLI integration | Shell Commands | Terminal plugin | Shell Commands has better event system and variable support |
| Visual roadmap | JSON Canvas | Mermaid diagrams | Canvas is interactive, native, supports file linking |
| Shared templates | File copy at setup | Symlinks | Symlinks officially discouraged, cross-platform issues |
| Plugin install | Guide-based | Auto-download | Simpler, no network dependency, user controls versions |
| v1 approach | Community plugins | Custom plugin | 90% of value without maintenance burden |

---

## Installation Script Pseudocode

```javascript
// In /gsd:obsidian-setup command implementation

async function setupObsidianVault(planningDir) {
  const obsidianDir = path.join(planningDir, '.obsidian');

  // 1. Create directory structure
  fs.mkdirSync(path.join(obsidianDir, 'plugins'), { recursive: true });
  fs.mkdirSync(path.join(obsidianDir, 'snippets'), { recursive: true });
  fs.mkdirSync(path.join(obsidianDir, 'themes'), { recursive: true });

  // 2. Write configuration files
  writeJSON(path.join(obsidianDir, 'app.json'), APP_CONFIG);
  writeJSON(path.join(obsidianDir, 'appearance.json'), APPEARANCE_CONFIG);
  writeJSON(path.join(obsidianDir, 'core-plugins.json'), CORE_PLUGINS);
  writeJSON(path.join(obsidianDir, 'core-plugins-migration.json'), CORE_PLUGINS_MIGRATION);
  writeJSON(path.join(obsidianDir, 'community-plugins.json'), COMMUNITY_PLUGINS);

  // 3. Write Dataview plugin settings (pre-configured)
  const dataviewDir = path.join(obsidianDir, 'plugins', 'dataview');
  fs.mkdirSync(dataviewDir, { recursive: true });
  writeJSON(path.join(dataviewDir, 'data.json'), DATAVIEW_SETTINGS);

  // 4. Copy dashboard templates
  copyTemplates(TEMPLATE_SOURCE, path.join(planningDir, '_templates'));

  // 5. Generate dashboard files
  generateDashboard(planningDir);
  generateKanbanBoard(planningDir);
  generateRoadmapCanvas(planningDir);

  // 6. Write CSS snippets
  writeFile(path.join(obsidianDir, 'snippets', 'gsd-dashboard.css'), CSS_CONTENT);

  // 7. Write setup guide
  writeFile(path.join(planningDir, 'OBSIDIAN-SETUP.md'), SETUP_GUIDE);
}
```

**Confidence: HIGH** -- All file operations use Node.js `fs` built-ins. No new dependencies.

---

## Version Compatibility Matrix

| Component | Minimum Version | Tested Against | Notes |
|-----------|----------------|----------------|-------|
| Obsidian Desktop | 1.4.0+ | 1.8.x | Canvas support requires 1.1+; Properties UI requires 1.4+ |
| Obsidian Mobile | 1.4.0+ | N/A | Same features but mobile-specific layout considerations |
| Dataview | 0.5.66+ | 0.5.70 | Stable API since 0.5.x series |
| Templater | 2.0.0+ | 2.18.0 | Major rewrite at 2.0; current API stable |
| Kanban | 2.0.0+ | 2.0.51 | v2.0 introduced native markdown editor; seeking maintainers |
| Shell Commands | 0.22.0+ | 0.23.0 | Event system matured in 0.22+; last release Nov 2024 |
| JSON Canvas Spec | 1.0 | 1.0 | Stable specification |
| Node.js (GSD) | 16.7.0+ | 22.x | `fs.mkdirSync` recursive option requires 10.12+ |

**Confidence: MEDIUM** -- Minimum versions based on feature requirements; not all combinations tested.

---

## Sources

### Official Documentation
- [Obsidian Configuration Folder](https://help.obsidian.md/configuration-folder)
- [Obsidian Symbolic Links and Junctions](https://help.obsidian.md/Symbolic+links+and+junctions)
- [Obsidian URI Scheme](https://help.obsidian.md/Extending+Obsidian/Obsidian+URI)
- [Obsidian Plugin Development](https://docs.obsidian.md/Plugins/Getting+started/Build+a+plugin)
- [JSON Canvas Specification 1.0](https://jsoncanvas.org/spec/1.0/)

### Plugin Repositories
- [Dataview Releases](https://github.com/blacksmithgu/obsidian-dataview/releases) -- v0.5.70
- [Templater Releases](https://github.com/SilentVoid13/Templater/releases) -- v2.18.0
- [Kanban Releases](https://github.com/mgmeyers/obsidian-kanban/releases) -- v2.0.51
- [Shell Commands Releases](https://github.com/Taitava/obsidian-shellcommands/releases) -- v0.23.0

### Plugin Documentation
- [Dataview Docs](https://blacksmithgu.github.io/obsidian-dataview/) -- DQL syntax, query types
- [Dataview DQL vs DataviewJS](https://blacksmithgu.github.io/obsidian-dataview/queries/dql-js-inline/)
- [Templater Script User Functions](https://silentvoid13.github.io/Templater/user-functions/script-user-functions.html)
- [Shell Commands Docs](https://publish.obsidian.md/shellcommands/Index)
- [Kanban Plugin Docs](https://publish.obsidian.md/kanban/)

### Community Resources
- [Obsidian Bases vs Dataview](https://obsidian.rocks/dataview-vs-datacore-vs-obsidian-bases/)
- [Dataview Task and Project Examples](https://forum.obsidian.md/t/dataview-task-and-project-examples/17011)
- [Obsidian Plugin Stats](https://www.obsidianstats.com/)
- [Pre-Install Plugins Discussion](https://forum.obsidian.md/t/manually-add-a-community-plugin/65053)
- [Vault Template Example](https://github.com/CyanVoxel/Obsidian-Vault-Template)

---

*Stack research: 2026-01-28*
