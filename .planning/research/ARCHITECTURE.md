# Architecture Patterns: Obsidian Integration for GSD

**Domain:** CLI meta-prompting framework + Obsidian knowledge management integration
**Researched:** 2026-01-28
**Overall confidence:** HIGH (existing codebase thoroughly analyzed; Obsidian filesystem conventions well-documented)

## Recommended Architecture

### Design Principle: File-Over-App, Additive-Only

GSD already emits markdown files to `.planning/`. Obsidian already reads markdown files from a vault directory. The integration architecture exploits this natural overlap: **GSD writes files that Obsidian reads, with Obsidian-aware metadata baked into the generation process.** No runtime coupling. No Obsidian API calls. No custom plugin required. The entire integration operates at the filesystem level.

The architecture must also be **cleanly additive** to the existing GSD codebase, preserving upstream mergeability. New files preferred over modifying existing files. The only existing files that need light modification are the installer (`bin/install.js`) and potentially a few templates that would gain optional Obsidian-aware frontmatter.

### Architecture Overview

```
+-------------------------------------------------------------------+
|                          GSD NPM Package                          |
|-------------------------------------------------------------------|
|                                                                   |
|  [Existing Layer - Unchanged]                                     |
|  commands/gsd/*.md  -->  workflows/*.md  -->  templates/*.md      |
|       |                       |                     |             |
|       v                       v                     v             |
|  Slash commands         Process docs          Output shapes       |
|                                                                   |
|  [New Layer - Obsidian Integration]                               |
|  commands/gsd/obsidian-*.md     (4 new commands)                  |
|  agents/gsd-obsidian-*.md       (2 new agents)                    |
|  get-shit-done/                                                   |
|    templates/obsidian/          (vault scaffolding templates)     |
|    workflows/obsidian-*.md      (Obsidian-specific workflows)     |
|    references/obsidian.md       (Obsidian conventions reference)  |
|                                                                   |
|  [Modified - Installer]                                           |
|  bin/install.js                 (--obsidian flag + copy logic)    |
|                                                                   |
+-------------------------------------------------------------------+
          |                                    |
          | npx install --obsidian             | GSD commands emit
          v                                    v
+---------------------+          +---------------------------+
|  ~/.claude/         |          |  Project/.planning/       |
|  get-shit-done/     |          |  (per-project vault)      |
|    obsidian/        |          |                           |
|      templates/     |          |  .obsidian/  (if enabled) |
|      scripts/       |          |    app.json               |
|      hub/           |          |    community-plugins.json |
|                     |          |    workspace.json         |
|                     |          |  _Dashboard.md            |
|                     |          |  _Kanban.md               |
|                     |          |  roadmap.canvas           |
|                     |          |  [existing GSD files]     |
+---------------------+          +---------------------------+
                                          |
                                          | symlink/copy
                                          v
                               +---------------------+
                               | ~/Obsidian/GSD-Hub/ |
                               | (multi-project hub) |
                               |   _All-Projects.md  |
                               |   _Timeline.md      |
                               |   projects/          |
                               |     ProjectA.md     |
                               |     ProjectB.md     |
                               +---------------------+
```

### Component Boundaries

| Component | Responsibility | Location in Repo | Installed To | Communicates With |
|-----------|---------------|------------------|--------------|-------------------|
| **Obsidian Commands** | User-facing slash commands for Obsidian features | `commands/gsd/obsidian-*.md` | `~/.claude/commands/gsd/` | Workflows, Templates |
| **Obsidian Workflows** | Multi-step process orchestration for Obsidian tasks | `get-shit-done/workflows/obsidian-*.md` | `~/.claude/get-shit-done/workflows/` | Templates, Agents |
| **Obsidian Templates** | Scaffolding for vault structure, dashboards, canvas | `get-shit-done/templates/obsidian/` | `~/.claude/get-shit-done/templates/obsidian/` | Written by Workflows |
| **Obsidian Reference** | Conventions doc: frontmatter schema, plugin config | `get-shit-done/references/obsidian.md` | `~/.claude/get-shit-done/references/` | Read by Commands, Agents |
| **Obsidian Agents** | Subagents for dashboard generation, canvas creation | `agents/gsd-obsidian-*.md` | `~/.claude/agents/` | Spawned by Commands |
| **Installer Extension** | `--obsidian` flag handling, Hub vault creation | `bin/install.js` (modified) | N/A (runs once) | Filesystem |
| **Hub Vault** | Multi-project overview, cross-project timeline | Generated by installer | `~/Obsidian/GSD-Hub/` | Per-project vaults |
| **Per-Project Vault Config** | `.obsidian/` directory in each project's `.planning/` | Generated by `obsidian-setup` | `.planning/.obsidian/` | Obsidian app reads |

## Data Flow

### Direction 1: GSD Output to Obsidian Display (Primary)

This is the main data flow. GSD commands produce markdown files. Obsidian reads them.

```
GSD Command Execution
    |
    v
Templates emit markdown with Obsidian-aware frontmatter
    |
    +---> .planning/PROJECT.md          (standard GSD output)
    +---> .planning/ROADMAP.md          (standard GSD output)
    +---> .planning/STATE.md            (standard GSD output)
    +---> .planning/phases/XX-name/     (standard GSD output)
    |         XX-YY-PLAN.md
    |         XX-YY-SUMMARY.md
    |         XX-VERIFICATION.md
    |
    +---> .planning/_Dashboard.md       (Obsidian-specific: Dataview queries)
    +---> .planning/_Kanban.md          (Obsidian-specific: phase Kanban board)
    +---> .planning/roadmap.canvas      (Obsidian-specific: visual roadmap)
    |
    v
Obsidian renders all files (no action needed - auto-refresh on file change)
```

**Key insight:** Obsidian auto-detects file changes on disk. There is no push/sync mechanism needed. When GSD writes a file, Obsidian picks it up immediately. This is the "auto-sync" feature requested in the prompt -- it is already intrinsic to Obsidian's architecture.

### Direction 2: Obsidian to GSD Commands (Secondary -- via Shell Commands plugin)

Users can trigger GSD commands from within Obsidian notes using the Shell Commands plugin or Templater system commands.

```
User clicks button/hotkey in Obsidian
    |
    v
Shell Commands plugin executes:
    claude --command "/gsd:execute-phase 1"
    (or equivalent CLI invocation)
    |
    v
Claude Code runs GSD command
    |
    v
GSD writes output files to .planning/
    |
    v
Obsidian auto-refreshes display
```

**Caveat (MEDIUM confidence):** The `claude` CLI command integration depends on Claude Code supporting a `--command` flag or similar non-interactive invocation mechanism. This needs verification. Fallback: Shell Commands can open a terminal with the command pre-typed, or Templater can copy the command to clipboard.

### Direction 3: Hub Vault Aggregation (Triggered)

Hub vault aggregation is explicit, not automatic. Users run `/gsd:obsidian-sync` to push project state to the Hub.

```
/gsd:obsidian-sync
    |
    v
Read .planning/PROJECT.md, STATE.md, ROADMAP.md
    |
    v
Generate/update ~/Obsidian/GSD-Hub/projects/ProjectName.md
    |
    v
Update ~/Obsidian/GSD-Hub/_All-Projects.md (registry)
Update ~/Obsidian/GSD-Hub/_Timeline.md (activity feed)
    |
    v
Hub vault displays aggregated view across all projects
```

**Design decision:** Hub sync is manual (not hook-based) because:
1. Hooks add complexity and fragility
2. Users may not want Hub vault (it is optional)
3. Hook-based sync would slow down every GSD command
4. Manual sync gives user control over what gets published

## Obsidian Vault Filesystem Structure

### Per-Project Vault: `.planning/.obsidian/`

When a user runs `/gsd:obsidian-setup`, GSD creates this structure inside the project's `.planning/` directory:

```
.planning/
  .obsidian/
    app.json                        # Core settings (restricted mode off)
    appearance.json                 # Theme, font settings
    community-plugins.json          # ["dataview", "obsidian-kanban", "templater-obsidian"]
    core-plugins.json               # Enable: backlinks, graph, canvas, tags, outline
    core-plugins-migration.json     # Version migration tracking
    workspace.json                  # Default layout (Dashboard left, editor right)
    hotkeys.json                    # Custom hotkeys for GSD commands
    plugins/
      dataview/
        data.json                   # {enableJs: true, enableInlineJs: true, ...}
      obsidian-kanban/
        data.json                   # {} (default settings sufficient)
      templater-obsidian/
        data.json                   # {templates_folder: ".obsidian-templates", ...}
      obsidian-shellcommands/       # OPTIONAL -- only if CLI integration desired
        data.json                   # Pre-configured GSD commands

  .obsidian-templates/              # Templater template folder (outside .obsidian/)
    new-discussion.md               # Template: Start phase discussion
    new-todo.md                     # Template: Add captured TODO
    daily-log.md                    # Template: Daily dev log entry

  _Dashboard.md                     # Dataview-powered project dashboard
  _Kanban.md                        # Phase Kanban board (markdown-backed)
  _Control-Panel.md                 # Quick links to GSD commands
  roadmap.canvas                    # JSON Canvas visual roadmap

  [... existing GSD files unchanged ...]
  PROJECT.md
  REQUIREMENTS.md
  ROADMAP.md
  STATE.md
  config.json
  phases/
  research/
  todos/
```

### Hub Vault: `~/Obsidian/GSD-Hub/`

Created by the installer when `--obsidian` flag is used:

```
~/Obsidian/GSD-Hub/
  .obsidian/
    app.json                        # Core settings
    appearance.json                 # Theme settings
    community-plugins.json          # ["dataview"]
    core-plugins.json               # Enable: backlinks, graph, canvas
    workspace.json                  # Default layout

  _All-Projects.md                  # Registry + Dataview table of all projects
  _Timeline.md                      # Cross-project activity feed (Dataview)
  _Getting-Started.md               # Setup guide and orientation
  projects/                         # One stub per registered project
    .gitkeep
```

### Critical Note on Plugin Files

GSD **cannot and should not** distribute actual Obsidian plugin code (main.js, manifest.json, styles.css). These are copyrighted works by their respective plugin authors and must be installed by the user through Obsidian's plugin browser.

**What GSD CAN do:**
- Create the `.obsidian/community-plugins.json` listing which plugins should be enabled
- Create `.obsidian/plugins/<plugin-id>/data.json` files with pre-configured settings
- Create a `_Getting-Started.md` that instructs the user to install the required plugins
- Detect whether plugins are installed and warn if missing

**What GSD MUST NOT do:**
- Bundle or distribute plugin main.js/manifest.json/styles.css files
- Download plugins from GitHub on behalf of the user
- Modify the Obsidian binary or core configuration

This means the first time a user opens the vault in Obsidian, they will see a prompt about community plugins. The `_Getting-Started.md` file will walk them through installing the 3-4 required plugins.

## Plugin Configuration via data.json (Pre-Configuration)

Each plugin's settings are stored in `.obsidian/plugins/<plugin-id>/data.json`. GSD can write these files before the user opens Obsidian, pre-configuring plugin behavior.

### Dataview Plugin (`dataview/data.json`)

```json
{
  "renderNullAs": "\\-",
  "taskCompletionTracking": true,
  "taskCompletionUseEmojiShorthand": false,
  "taskCompletionText": "completion",
  "recursiveSubTaskCompletion": false,
  "warnOnEmptyResult": true,
  "refreshEnabled": true,
  "refreshInterval": 2500,
  "defaultDateFormat": "MMMM dd, yyyy",
  "defaultDateTimeFormat": "h:mm a - MMMM dd, yyyy",
  "maxRecursiveRenderDepth": 4,
  "tableIdColumnName": "File",
  "tableGroupColumnName": "Group",
  "showResultCount": true,
  "allowHtml": false,
  "inlineQueryPrefix": "=",
  "enableDataviewJs": false,
  "enableInlineDataviewJs": false
}
```

**Confidence: HIGH** -- Dataview settings are well-documented and stable across versions.

### Kanban Plugin (`obsidian-kanban/data.json`)

```json
{
  "new-card-insertion-method": "prepend",
  "lane-width": 272,
  "show-checkboxes": false,
  "date-format": "YYYY-MM-DD",
  "prepend-archive-format": "",
  "prepend-archive-separator": "---"
}
```

Kanban boards are primarily stored as markdown files, not in data.json. The plugin-level data.json stores only global defaults. Individual board settings are embedded in each board's markdown file as a YAML frontmatter block and trailing settings block.

**Confidence: HIGH** -- Kanban board format is markdown-based and widely documented.

### Shell Commands Plugin (`obsidian-shellcommands/data.json`)

Pre-configured GSD commands. Each command has a unique numeric key.

```json
{
  "settings_version": "prior-to-0.7.0-TODO-verify-current",
  "shell_commands": {
    "1": {
      "platform_specific_commands": {
        "default": "echo 'Run: /gsd:progress' | pbcopy",
        "windows": "echo /gsd:progress | clip"
      },
      "alias": "GSD: Check Progress",
      "confirm_execution": false,
      "output_channels": {
        "stdout": "notification",
        "stderr": "notification"
      },
      "command_palette_availability": "enabled"
    },
    "2": {
      "platform_specific_commands": {
        "default": "echo 'Run: /gsd:execute-phase' | pbcopy",
        "windows": "echo /gsd:execute-phase | clip"
      },
      "alias": "GSD: Execute Phase",
      "confirm_execution": false,
      "output_channels": {
        "stdout": "notification",
        "stderr": "notification"
      },
      "command_palette_availability": "enabled"
    }
  }
}
```

**Confidence: LOW** -- Shell Commands plugin data.json format has undergone multiple schema migrations. The `settings_version` field is critical and must match the installed plugin version. Pre-configuring this is fragile. **Recommendation:** Make Shell Commands plugin configuration optional and clearly document it as experimental. Prefer the Templater-based approach (copy command to clipboard) as the primary integration path.

### Templater Plugin (`templater-obsidian/data.json`)

```json
{
  "templates_folder": ".obsidian-templates",
  "templates_pairs": [["", ""]],
  "trigger_on_file_creation": false,
  "auto_jump_to_cursor": true,
  "enable_system_commands": false,
  "shell_path": "",
  "user_scripts_folder": "",
  "enable_folder_templates": false,
  "folder_templates": [],
  "syntax_highlighting": true,
  "enabled_templates_hotkeys": [],
  "startup_templates": []
}
```

**Confidence: MEDIUM** -- Templater settings are documented but the `enable_system_commands` and `user_scripts_folder` options have security implications that Obsidian may prompt about.

## Obsidian workspace.json for Default Layout

GSD should pre-configure a useful default workspace layout:

```json
{
  "main": {
    "id": "main",
    "type": "split",
    "children": [
      {
        "id": "left-pane",
        "type": "tabs",
        "children": [
          {
            "id": "dashboard-leaf",
            "type": "leaf",
            "state": {
              "type": "markdown",
              "state": {
                "file": "_Dashboard.md",
                "mode": "preview"
              }
            }
          }
        ]
      }
    ],
    "direction": "vertical"
  },
  "left": {
    "id": "left",
    "type": "split",
    "children": [
      {
        "id": "left-tabs",
        "type": "tabs",
        "children": [
          {
            "id": "file-explorer-leaf",
            "type": "leaf",
            "state": {
              "type": "file-explorer",
              "state": {}
            }
          },
          {
            "id": "search-leaf",
            "type": "leaf",
            "state": {
              "type": "search",
              "state": {
                "query": "",
                "matchingCase": false,
                "explainSearch": false
              }
            }
          }
        ],
        "currentTab": 0
      }
    ],
    "direction": "horizontal",
    "width": 250,
    "collapsed": false
  },
  "right": {
    "id": "right",
    "type": "split",
    "children": [
      {
        "id": "right-tabs",
        "type": "tabs",
        "children": [
          {
            "id": "outline-leaf",
            "type": "leaf",
            "state": {
              "type": "outline",
              "state": {}
            }
          },
          {
            "id": "backlink-leaf",
            "type": "leaf",
            "state": {
              "type": "backlink",
              "state": {
                "collapseAll": false,
                "extraContext": false,
                "sortOrder": "alphabetical"
              }
            }
          }
        ],
        "currentTab": 0
      }
    ],
    "direction": "horizontal",
    "width": 250,
    "collapsed": true
  },
  "active": "dashboard-leaf",
  "lastOpenFiles": ["_Dashboard.md", "_Kanban.md", "ROADMAP.md", "STATE.md"]
}
```

**Confidence: MEDIUM** -- Workspace JSON structure is undocumented officially but well-observed from real vaults. The structure may vary between Obsidian versions. GSD should generate this but note it may need adjustment.

## JSON Canvas Generation for Visual Roadmaps

The `/gsd:obsidian-canvas` command generates a `.canvas` file (JSON Canvas 1.0 format) from ROADMAP.md data.

### Canvas File Format

A `.canvas` file contains two arrays: `nodes` and `edges`.

```json
{
  "nodes": [
    {
      "id": "phase-1",
      "type": "text",
      "text": "## Phase 1: Foundation\n\n**Goal:** Set up project infrastructure\n**Status:** Complete\n**Requirements:** AUTH-01, AUTH-02",
      "x": 0,
      "y": 0,
      "width": 300,
      "height": 200,
      "color": "4"
    },
    {
      "id": "phase-2",
      "type": "text",
      "text": "## Phase 2: Core Features\n\n**Goal:** Build user-facing features\n**Status:** In progress\n**Requirements:** FEAT-01, FEAT-02",
      "x": 400,
      "y": 0,
      "width": 300,
      "height": 200,
      "color": "5"
    }
  ],
  "edges": [
    {
      "id": "edge-1-2",
      "fromNode": "phase-1",
      "fromSide": "right",
      "toNode": "phase-2",
      "toSide": "left",
      "label": "depends on"
    }
  ]
}
```

### Color Mapping for Phase Status

| Phase Status | Color Preset | Hex Fallback |
|-------------|-------------|-------------|
| Not started | (no color) | Default |
| In progress | `"5"` (cyan) | `"#00BCD4"` |
| Complete | `"4"` (green) | `"#4CAF50"` |
| Blocked | `"1"` (red) | `"#F44336"` |
| Deferred | `"3"` (yellow) | `"#FF9800"` |

**Confidence: HIGH** -- JSON Canvas is an open specification at version 1.0, published by Obsidian. Stable format.

### Canvas Layout Algorithm

For roadmap visualization, use a simple left-to-right flow:

```
Phase Layout:
- X position: phase_index * (node_width + gap)
- Y position: 0 for main flow, offset for inserted phases (2.1, 2.2)
- Node width: 300px, height: 200px
- Gap: 100px between nodes
- Edges: fromSide="right", toSide="left"
- Inserted phases (decimal): Y offset = 250px below parent
```

## Kanban Board Generation

The `/gsd:obsidian-setup` command generates a Kanban board from ROADMAP.md phases.

### Kanban Markdown Format

```markdown
---
kanban-plugin: basic
---

## Backlog

- [ ] **Phase 4: Polish** -- UI refinements and edge cases

## Planning

- [ ] **Phase 3: Integration** -- Connect subsystems

## In Progress

- [ ] **Phase 2: Core Features** -- User-facing functionality

## Done
**Complete**

- [x] **Phase 1: Foundation** -- Project infrastructure @{2026-01-15}
```

**Confidence: HIGH** -- Kanban boards are plain markdown with a YAML frontmatter flag. This is one of the simplest integration points.

## Dataview Dashboard Queries

The `_Dashboard.md` file uses Dataview queries against GSD's existing file structure. GSD files already contain parseable metadata.

### Dashboard Template Structure

```markdown
# Project Dashboard

## Current Status

> [!info] Current Phase
> Phase:: [[ROADMAP#Phase X]]
> Status:: In Progress
> Last Activity:: <% tp.file.last_modified_date("YYYY-MM-DD") %>

## Phase Progress

```dataview
TABLE WITHOUT ID
  file.name as "Phase",
  phase as "Phase ID",
  duration as "Duration",
  completed as "Completed"
FROM "phases"
WHERE contains(file.name, "SUMMARY")
SORT completed ASC
```

## Recent Activity

```dataview
TABLE WITHOUT ID
  file.name as "File",
  file.mtime as "Modified"
FROM ""
WHERE file.mtime >= date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 10
```

## Pending TODOs

```dataview
LIST
FROM "todos/pending"
SORT file.ctime DESC
```
```

**Confidence: MEDIUM** -- Dataview query syntax is well-documented, but the exact paths and frontmatter keys depend on how GSD structures its output. The queries above assume GSD's existing directory structure and the YAML frontmatter already present in SUMMARY.md files.

### Frontmatter Already Available in GSD

GSD's SUMMARY.md template already includes rich YAML frontmatter:

```yaml
---
phase: XX-name
plan: YY
subsystem: auth
tags: [jwt, stripe]
duration: Xmin
completed: YYYY-MM-DD
key-decisions:
  - "Decision 1"
patterns-established:
  - "Pattern 1"
---
```

This frontmatter is **directly queryable by Dataview** without any modification to GSD's existing templates. This is a major architectural advantage -- the existing template design already supports Obsidian integration.

## Component Boundaries: Package vs Generated vs Global

### In the NPM Package (shipped with `get-shit-done-cc`)

```
commands/gsd/
  obsidian-setup.md        # Enable Obsidian for current project
  obsidian-dashboard.md    # Regenerate dashboard
  obsidian-sync.md         # Sync to Hub vault
  obsidian-canvas.md       # Generate/update roadmap canvas

agents/
  gsd-obsidian-setup.md    # Subagent for vault scaffolding
  gsd-obsidian-canvas.md   # Subagent for canvas generation

get-shit-done/
  workflows/
    obsidian-setup.md      # Multi-step vault setup process
    obsidian-sync.md       # Hub sync process
  templates/
    obsidian/
      vault-config/        # .obsidian/ scaffolding files (JSON configs)
        app.json
        appearance.json
        community-plugins.json
        core-plugins.json
        workspace.json
        plugins/
          dataview/
            data.json
          obsidian-kanban/
            data.json
          templater-obsidian/
            data.json
      dashboard.md         # Template for _Dashboard.md
      kanban.md            # Template for _Kanban.md
      control-panel.md     # Template for _Control-Panel.md
      getting-started.md   # Template for _Getting-Started.md
      canvas-template.json # Template for roadmap.canvas
      hub/
        all-projects.md    # Template for Hub _All-Projects.md
        timeline.md        # Template for Hub _Timeline.md
        project-stub.md    # Template for Hub projects/ProjectName.md
  references/
    obsidian.md            # Obsidian conventions reference doc
```

### Generated Per-Project (by `/gsd:obsidian-setup`)

```
.planning/
  .obsidian/               # Obsidian vault configuration
    [copied from templates/obsidian/vault-config/]
  .obsidian-templates/     # Templater templates
    [generated from templates]
  _Dashboard.md            # Project dashboard with Dataview queries
  _Kanban.md               # Phase Kanban board
  _Control-Panel.md        # GSD command quick links
  _Getting-Started.md      # Plugin installation guide
  roadmap.canvas           # Visual roadmap (JSON Canvas)
```

### Generated Once Globally (by installer `--obsidian`)

```
~/Obsidian/GSD-Hub/
  .obsidian/               # Hub vault configuration
  _All-Projects.md         # Project registry
  _Timeline.md             # Cross-project activity
  _Getting-Started.md      # Hub setup guide
  projects/                # Per-project stubs
```

### Key Boundary Rules

1. **NPM package contains only templates and instructions** -- never actual Obsidian plugin code
2. **Per-project generation is idempotent** -- running obsidian-setup twice produces the same result
3. **Hub vault is optional** -- projects work standalone without Hub
4. **Obsidian files use underscore prefix** (`_Dashboard.md`) to sort them to the top of the file explorer and visually distinguish them from GSD's existing planning files
5. **`.obsidian/` directory goes inside `.planning/`** -- making `.planning/` itself the vault root, not the project root. This prevents Obsidian from indexing source code.

## Cross-Platform Considerations

### Symlinks: Avoid

The original prompt suggested symlinks to share global templates across project vaults. **This is architecturally wrong for this use case.** Reasons:

1. **Obsidian officially warns against symlinks** in vaults, citing data corruption and crash risks
2. **Windows symlinks require Developer Mode** or admin privileges -- unacceptable for a dev tool
3. **Junctions (Windows-only)** don't work cross-platform
4. **Git doesn't follow symlinks** -- breaks version control of `.planning/`
5. **Obsidian Sync doesn't handle symlinks** reliably

**Recommended alternative:** Copy templates during `/gsd:obsidian-setup`. Templates are small (a few KB each). The minor duplication is far preferable to the complexity and fragility of symlinks. If templates need updating, users can re-run `/gsd:obsidian-setup` (idempotent).

### Path Handling

GSD's installer already handles cross-platform paths (forward slashes in Node.js, proper `$HOME` expansion). The Obsidian integration should follow the same patterns:

- Use `path.join()` for all path construction
- Use forward slashes in markdown file references
- Use `os.homedir()` for `~/` expansion
- The Hub vault path (`~/Obsidian/GSD-Hub/`) should be configurable via `--obsidian-hub-path` flag

### .gitignore Considerations

The `.obsidian/` directory inside `.planning/` should be gitignored by default:

```
# In .planning/.gitignore or project .gitignore
.planning/.obsidian/
```

Rationale: `.obsidian/` contains user-specific workspace state, plugin caches, and other local configuration. It should not be committed. The Obsidian-specific markdown files (`_Dashboard.md`, `_Kanban.md`, etc.) CAN be committed since they are useful documentation even without Obsidian.

## Integration Points with Existing GSD Commands

### Commands That Should Update Obsidian Artifacts

| Existing Command | Obsidian Update | Mechanism |
|-----------------|-----------------|-----------|
| `/gsd:new-project` | Offer obsidian-setup at end | New prompt in Phase 10 (Done) |
| `/gsd:execute-phase` | Kanban board status update | Post-execution hook in workflow |
| `/gsd:complete-milestone` | Canvas color update | Post-completion hook in workflow |
| `/gsd:add-todo` | No change needed | Dataview query auto-picks up new TODO files |
| `/gsd:progress` | No change needed | Reads STATE.md which Obsidian also reads |

### Implementation Strategy for Existing Command Integration

**Option A (Recommended): Separate refresh command**
- Existing commands remain unchanged
- Users run `/gsd:obsidian-dashboard` after significant changes
- Simplest, cleanest, most maintainable
- Preserves upstream mergeability

**Option B: Post-execution hooks in workflows**
- Add optional Obsidian update step at end of execute-phase.md, etc.
- Gated behind `obsidian.enabled` flag in config.json
- More automatic but modifies existing files

**Option C: Session hook**
- Add Obsidian refresh to session hooks (like gsd-statusline.js)
- Runs after every command
- Most automatic but highest overhead

**Recommendation:** Start with Option A for initial implementation. Graduate to Option B after the core integration is stable. Avoid Option C (too aggressive).

### config.json Extension

Add optional Obsidian configuration to `.planning/config.json`:

```json
{
  "obsidian": {
    "enabled": true,
    "hub_path": "~/Obsidian/GSD-Hub",
    "auto_refresh": false,
    "plugins": ["dataview", "obsidian-kanban", "templater-obsidian"]
  }
}
```

## Suggested Build Order

Dependencies between components dictate the build sequence:

### Phase 1: Foundation -- Vault Scaffolding (No Dependencies)

Build the core vault configuration generator:
1. Obsidian reference document (`references/obsidian.md`)
2. Vault config templates (`.obsidian/` JSON files)
3. `/gsd:obsidian-setup` command and workflow
4. Per-project vault scaffolding logic

**Delivers:** Users can run `/gsd:obsidian-setup` and open `.planning/` as an Obsidian vault with correct configuration.

**Why first:** Everything else depends on having a properly configured vault.

### Phase 2: Dashboards -- Dataview Integration (Depends on Phase 1)

Build the dashboard and Kanban board generators:
1. Dashboard template with Dataview queries
2. Kanban board template (markdown-backed)
3. Control panel template
4. Getting-started guide template
5. Dashboard generation in obsidian-setup workflow

**Delivers:** Opening the vault shows a useful dashboard with live project data.

**Why second:** Dashboards provide immediate value and validate the vault structure from Phase 1.

### Phase 3: Canvas -- Visual Roadmap (Depends on Phase 1)

Build the canvas generator:
1. Canvas generation agent
2. `/gsd:obsidian-canvas` command
3. Layout algorithm for phase nodes
4. Color mapping for phase status

**Delivers:** Visual roadmap in Obsidian Canvas view.

**Why third:** Canvas is valuable but independent of dashboards. Can be built in parallel with Phase 2 if resources allow.

### Phase 4: Hub Vault -- Multi-Project (Depends on Phases 1-2)

Build the Hub vault and sync mechanism:
1. Hub vault templates
2. Installer `--obsidian` flag for Hub creation
3. `/gsd:obsidian-sync` command
4. Project registration in Hub

**Delivers:** Multi-project overview in Hub vault.

**Why fourth:** Hub depends on per-project vaults working correctly. It is also the most complex and least essential for initial value.

### Phase 5: Polish -- Existing Command Integration (Depends on Phases 1-4)

Add optional Obsidian hooks to existing GSD commands:
1. config.json `obsidian` section
2. Post-execution Kanban/canvas refresh
3. Automatic obsidian-setup offer in new-project flow
4. Template refinements based on usage

**Delivers:** Seamless integration where Obsidian views stay current automatically.

**Why last:** This modifies existing files, so it should only happen after the Obsidian layer is proven stable.

## Anti-Patterns to Avoid

### Anti-Pattern 1: Custom Obsidian Plugin

**What:** Building a custom Obsidian plugin to integrate with GSD
**Why bad:** Massive complexity increase. Plugin development requires TypeScript, Obsidian API knowledge, separate build pipeline, maintenance burden, security review. GSD's entire value proposition is simplicity.
**Instead:** Use filesystem-level integration with existing community plugins (Dataview, Kanban, Shell Commands).

### Anti-Pattern 2: Real-Time Sync via File Watchers

**What:** Running a background process that watches `.planning/` and updates Obsidian artifacts
**Why bad:** Resource overhead, platform-specific file watcher issues, process management complexity. Obsidian already watches the filesystem for changes.
**Instead:** Generate Obsidian artifacts at command time. Obsidian's built-in file watcher handles the rest.

### Anti-Pattern 3: Obsidian as the Primary Interface

**What:** Making Obsidian the main way to interact with GSD (replacing Claude Code CLI)
**Why bad:** GSD is a CLI-first tool. Obsidian is a visualization layer. Inverting this creates coupling and complexity.
**Instead:** GSD commands remain the primary interface. Obsidian is a read-mostly companion that can optionally trigger commands.

### Anti-Pattern 4: Distributing Plugin Binaries

**What:** Bundling Obsidian plugin main.js files in the npm package
**Why bad:** License violations, version mismatches, security concerns. Plugin updates would require GSD releases.
**Instead:** Generate configuration only. Document required plugins. Let users install via Obsidian's plugin browser.

### Anti-Pattern 5: Modifying .planning/ Root Structure

**What:** Reorganizing `.planning/` to better suit Obsidian (e.g., nested folders for Obsidian categories)
**Why bad:** Breaks GSD's existing file conventions that all commands depend on.
**Instead:** Add Obsidian-specific files alongside existing files using underscore prefix convention.

## Upstream Mergeability Assessment

### Files That Are Purely Additive (Safe to Upstream)

- All new files in `commands/gsd/obsidian-*.md`
- All new files in `agents/gsd-obsidian-*.md`
- All new files in `get-shit-done/templates/obsidian/`
- All new files in `get-shit-done/workflows/obsidian-*.md`
- New file `get-shit-done/references/obsidian.md`

### Files That Require Modification (Need Care for Upstream)

- `bin/install.js` -- Adding `--obsidian` flag handling
- `get-shit-done/templates/config.json` -- Adding `obsidian` section schema

### Files That Should NOT Be Modified

- Existing command files (commands/gsd/*.md)
- Existing workflow files (get-shit-done/workflows/*.md)
- Existing template files (get-shit-done/templates/*.md) -- except config.json
- Existing agent files (agents/gsd-*.md)

**Mergeability verdict:** HIGH. The vast majority of changes are new files. The only existing file requiring meaningful modification is `bin/install.js`, and that modification is a clean extension (new flag, new code block).

## Sources

### Obsidian Filesystem Structure
- [Obsidian Help: How Obsidian stores data](https://help.obsidian.md/data-storage)
- [Obsidian Help: Settings](https://help.obsidian.md/settings)
- [Obsidian Help: CSS Snippets](https://help.obsidian.md/snippets)
- [Obsidian Help: Community Plugins](https://help.obsidian.md/community-plugins)
- [Obsidian Help: Symbolic links and junctions](https://help.obsidian.md/Files+and+folders/Symbolic+links+and+junctions)

### JSON Canvas Specification
- [JSON Canvas Spec 1.0](https://jsoncanvas.org/spec/1.0/)
- [JSON Canvas GitHub](https://github.com/obsidianmd/jsoncanvas)
- [JSON Canvas Sample File](https://github.com/obsidianmd/jsoncanvas/blob/main/sample.canvas)

### Plugin Documentation
- [Dataview Documentation](https://blacksmithgu.github.io/obsidian-dataview/)
- [Obsidian Kanban GitHub](https://github.com/mgmeyers/obsidian-kanban)
- [Shell Commands Plugin](https://github.com/Taitava/obsidian-shellcommands)
- [Templater User Scripts](https://silentvoid13.github.io/Templater/user-functions/script-user-functions.html)
- [Templater System Commands](https://silentvoid13.github.io/Templater/user-functions/system-user-functions.html)

### Plugin Configuration
- [Obsidian Plugin API: saveData](https://docs.obsidian.md/Reference/TypeScript+API/Plugin/saveData)
- [Obsidian Forum: Plugin settings data.json](https://forum.obsidian.md/t/community-plugin-settings-file-data-json-files-should-be-in-external-folder/48515)
- [Shell Commands data.json example](https://csgitlab.reading.ac.uk/zd009253/software-coursework-2/-/blob/main/.obsidian/plugins/obsidian-shellcommands/data.json)

### Workspace Configuration
- [Obsidian Forum: workspace.json](https://forum.obsidian.md/t/what-does-workspace-json-do/68392)
- [Obsidian Developer Docs: Workspace](https://docs.obsidian.md/Plugins/User+interface/Workspace)
- [Obsidian Help: Workspaces](https://help.obsidian.md/plugins/workspaces)
