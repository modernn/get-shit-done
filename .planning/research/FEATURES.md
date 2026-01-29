# Feature Landscape: Obsidian Integration for GSD

**Domain:** Obsidian-integrated project management visualization layer for a CLI/markdown-based meta-prompting framework
**Researched:** 2026-01-28
**Overall Confidence:** MEDIUM-HIGH (Obsidian plugin ecosystem is well-documented; GSD-specific integration patterns are novel)

---

## Table Stakes

Features users expect from an Obsidian-integrated project management tool. Missing any of these and the integration feels broken or pointless -- users would just keep reading raw markdown.

### TS-01: YAML Frontmatter on All GSD Documents

**Why Expected:** Obsidian's entire property/metadata system, Dataview queries, graph view filtering, and search all rely on frontmatter. Without it, Obsidian treats GSD files as dumb text.
**Complexity:** Medium
**Dependencies:** Must be added to all 22+ GSD templates; requires careful schema design upfront
**Notes:** Obsidian natively renders frontmatter as a "Properties" panel in the editor. Dataview indexes all frontmatter fields automatically.

**Recommended Schema:**

```yaml
---
# All GSD documents
gsd_type: project | requirements | roadmap | state | research | plan | summary | verification | todo
gsd_project: "Project Name"
status: not-started | in-progress | complete | blocked | deferred
created: 2026-01-28
updated: 2026-01-28
tags:
  - gsd
  - gsd/phase-1
aliases: []

# Phase-specific documents add:
phase: 1
plan: 2
depends_on: []
requirements: [REQ-01, REQ-02]

# Research documents add:
confidence: high | medium | low
research_mode: ecosystem | feasibility | comparison
---
```

**Confidence:** HIGH -- Obsidian official documentation and Dataview docs confirm all YAML frontmatter fields are automatically available as queryable metadata. Property types (text, number, date, checkbox, list) are natively supported.

---

### TS-02: Wikilinks Between GSD Documents

**Why Expected:** Wikilinks are Obsidian's core linking mechanism. They enable graph view, backlinks panel, hover-preview, and "what references this?" queries. Without them, GSD documents are isolated files that happen to be in the same folder.
**Complexity:** Low-Medium
**Dependencies:** Requires consistent file naming conventions; link targets must match filenames exactly (case-insensitive)
**Notes:** PROJECT.md already says "always-on wikilinks" was decided. Wikilinks render as plain `[[text]]` in non-Obsidian viewers -- harmless degradation.

**Implementation Pattern:**

```markdown
# In ROADMAP.md
### Phase 1: Foundation
**Requirements**: [[REQUIREMENTS#Authentication|AUTH-01]], [[REQUIREMENTS#Authentication|AUTH-02]]
**Plan**: [[phases/1-foundation/1-PLAN|Phase 1 Plan]]

# In a PLAN.md
**Phase**: See [[ROADMAP#Phase 1: Foundation]]
**Verifies**: [[REQUIREMENTS#AUTH-01]]
```

**Linking conventions to follow:**
- Use `[[filename]]` for same-folder links (e.g., `[[ROADMAP]]`)
- Use `[[folder/filename]]` for cross-folder links (e.g., `[[phases/1-foundation/1-PLAN]]`)
- Use `[[filename#heading]]` for section links (e.g., `[[REQUIREMENTS#Authentication]]`)
- Use `[[filename#heading|display text]]` for aliased links (e.g., `[[REQUIREMENTS#AUTH-01|AUTH-01]]`)
- Use `[[filename#^block-id]]` for block references where precision matters

**Confidence:** HIGH -- Obsidian official docs confirm wikilink syntax, resolution order (exact filename > normalized > path), and backlink generation.

---

### TS-03: Dataview Project Dashboard

**Why Expected:** This is the primary value proposition. Users want a single note they can open that shows project status at a glance -- current phase, progress, recent activity, open tasks. Without this, opening Obsidian adds zero value over running `/gsd:progress` in the CLI.
**Complexity:** Medium
**Dependencies:** TS-01 (frontmatter), TS-02 (wikilinks)
**Notes:** Dashboard should be a `_Dashboard.md` file in `.planning/` that uses Dataview queries. Dataview supports TABLE, LIST, TASK, and CALENDAR query types.

**Example Dashboard Queries:**

```markdown
# Project Dashboard

## Current Status
> [!info] Phase Progress
> Phase 2 of 5 -- "Core Features"

## Phase Overview

```dataview
TABLE status, requirements, phase AS "Phase #"
FROM ".planning"
WHERE gsd_type = "plan" OR gsd_type = "summary"
SORT phase ASC
```

## Open Tasks Across All Plans

```dataview
TASK
FROM ".planning/phases"
WHERE !completed
GROUP BY file.link
```

## Recent Activity

```dataview
TABLE updated AS "Last Updated", status
FROM ".planning"
WHERE gsd_type != "research"
SORT updated DESC
LIMIT 10
```

## Requirements Coverage

```dataview
TABLE status, phase AS "Phase"
FROM ".planning"
WHERE gsd_type = "requirements"
```
```

**Confidence:** HIGH -- Dataview query syntax confirmed via official docs. TABLE, TASK, LIST queries all work with frontmatter fields. FROM supports folder paths.

---

### TS-04: Phase Status Tracking Table

**Why Expected:** The ROADMAP.md already has a progress table. In Obsidian, this should be live-updating rather than manually maintained.
**Complexity:** Low-Medium
**Dependencies:** TS-01 (frontmatter on phase docs)
**Notes:** Uses Dataview TABLE query against phase documents.

**Example Query:**

```dataview
TABLE
  status AS "Status",
  length(filter(file.tasks, (t) => t.completed)) + "/" + length(file.tasks) AS "Tasks",
  updated AS "Last Updated"
FROM ".planning/phases"
WHERE gsd_type = "plan" OR gsd_type = "summary"
SORT phase ASC
```

**Progress bar variant (DataviewJS):**

```dataviewjs
const pages = dv.pages('"phases"').where(p => p.gsd_type === "plan");
const rows = pages.map(p => {
  const tasks = p.file.tasks;
  const done = tasks.where(t => t.completed).length;
  const total = tasks.length;
  const pct = total > 0 ? Math.round((done/total)*100) : 0;
  const bar = `<progress value="${done}" max="${total}"></progress> ${pct}%`;
  return [p.file.link, p.status, bar, p.updated];
});
dv.table(["Phase", "Status", "Progress", "Updated"], rows);
```

**Confidence:** MEDIUM-HIGH -- TABLE queries confirmed. DataviewJS progress bar pattern widely used in community (multiple forum posts and tutorials confirm `<progress>` tag approach and `dv.pages()` API).

---

### TS-05: Backlinks and Graph View Functionality

**Why Expected:** Graph view is one of Obsidian's flagship features. Users who open a GSD vault in Obsidian will immediately try graph view. If documents aren't linked, the graph is a disconnected mess of dots, which signals "this isn't working."
**Complexity:** Low (automatic once TS-02 is implemented)
**Dependencies:** TS-02 (wikilinks)
**Notes:** Graph view is built-in to Obsidian core -- no plugin needed. Backlinks panel shows all documents that reference the current file. Both are automatic once wikilinks exist.

**What makes graph view useful for GSD:**
- PROJECT.md should be the hub node (most connected)
- Phase plans should cluster around their respective ROADMAP sections
- Research docs should link back to the requirements they inform
- Verification docs should link to the plans they verify

**Confidence:** HIGH -- Graph view is core Obsidian functionality, confirmed by official docs.

---

### TS-06: Basic CSS Styling for Dashboard Layout

**Why Expected:** Without CSS, dashboards are just long single-column scrolls of Dataview tables. Multi-column layout for the dashboard note makes it feel like an actual dashboard rather than a long document.
**Complexity:** Low
**Dependencies:** None (CSS snippets are independent)
**Notes:** Place CSS file in `.obsidian/snippets/` and enable in Obsidian settings.

**Recommended Approach: Modular CSS Layout (efemkay)**

Use callout-based multi-column layout:

```markdown
> [!multi-column]
>
> > [!info] Current Phase
> > Phase 2: Core Features
> > Status: In Progress
>
> > [!success] Progress
> > 8/20 plans complete (40%)
>
> > [!warning] Blockers
> > None currently
```

The `obsidian-modular-css-layout` snippet by efemkay is the community standard for multi-column dashboards. It uses callout metadata like `[!multi-column]` to create columns from nested callouts. It supports fixed-width, center-aligned, and responsive layouts.

**Confidence:** MEDIUM-HIGH -- efemkay's modular CSS is the most widely referenced solution. Confirmed via GitHub repo (MIT licensed) and multiple Obsidian forum tutorials.

---

### TS-07: Plugin Auto-Configuration

**Why Expected:** The user is new to Obsidian. If they have to manually install and configure 4-5 plugins, the experience feels broken before it starts. GSD's philosophy is "just works."
**Complexity:** Medium-High
**Dependencies:** None
**Notes:** Obsidian plugins can be pre-installed by placing files in `.obsidian/plugins/{plugin-name}/`. This includes `manifest.json`, `main.js`, `styles.css`, and `data.json` (plugin settings). This is how theme/plugin distributors work.

**Required plugins to pre-configure:**
| Plugin | Purpose | Can Pre-Install? |
|--------|---------|-----------------|
| Dataview | Dashboard queries | Yes -- config in `data.json` |
| Templater | Template system | Yes -- config in `data.json` |
| Kanban | Board views | Yes -- config in `data.json` |
| Shell Commands | CLI integration | Yes -- config in `data.json` |

**Confidence:** MEDIUM -- Pre-installing plugin files is a known pattern, confirmed by community examples (Rainbell129's Homepage, various starter vaults). However, Obsidian does NOT auto-enable plugins placed in the directory; users still need to go to Settings > Community Plugins > Enable. The installer can pre-populate `community-plugins.json` to list them, but user confirmation is still required for security reasons.

---

## Differentiators

Features that set GSD's Obsidian integration apart from "just putting markdown files in a vault." These provide genuine value that makes users prefer the Obsidian view over the CLI.

### DF-01: Kanban Board for Phase/Plan Management

**Value Proposition:** Visual drag-and-drop workflow that maps directly to GSD's phase lifecycle (not-started > in-progress > complete). Users can see at a glance what's being worked on across all phases.
**Complexity:** Medium
**Dependencies:** TS-01 (frontmatter with status field)
**Notes:** The Kanban plugin stores boards as markdown files with a specific format.

**Pre-generated board format:**

```markdown
---
kanban-plugin: basic
---

## Not Started

- [ ] [[phases/3-integration/3-PLAN|Phase 3: Integration]]
- [ ] [[phases/4-polish/4-PLAN|Phase 4: Polish]]

## In Progress

- [ ] [[phases/2-core/2-PLAN|Phase 2: Core Features]]

## Complete

**Complete**

- [x] [[phases/1-foundation/1-PLAN|Phase 1: Foundation]]
```

**Key considerations:**
- Cards are standard markdown checkboxes with wikilinks -- they link directly to phase plans
- Board is a single `.md` file that GSD can regenerate/update
- Kanban plugin is currently seeking new maintainers (last release: 2.0.51, May 2024) -- risk factor
- Alternative: "Task Board" plugin provides similar Kanban-style interface with more active development

**Confidence:** MEDIUM -- Kanban format confirmed via GitHub repo and community docs. Maintenance status is a concern (532 open issues, seeking maintainers), but the plugin still works and has 4000+ stars.

---

### DF-02: Shell Commands Integration for GSD CLI Triggers

**Value Proposition:** Users can trigger GSD commands from within Obsidian without switching to a terminal. This is the "control panel" feature -- buttons/hotkeys that run `/gsd:plan-phase`, `/gsd:execute-phase`, etc.
**Complexity:** Medium-High
**Dependencies:** Shell Commands plugin installation
**Notes:** Shell Commands plugin supports hotkeys, command palette, URI links, and event-based triggers.

**Pre-configured shell commands:**

```json
{
  "commands": [
    {
      "id": "gsd-progress",
      "shell_command": "cd {{vault_path}} && claude /gsd:progress",
      "alias": "GSD: Show Progress",
      "output_handling": "notification"
    },
    {
      "id": "gsd-plan-phase",
      "shell_command": "cd {{vault_path}} && claude /gsd:plan-phase",
      "alias": "GSD: Plan Current Phase",
      "output_handling": "open_in_tab"
    },
    {
      "id": "gsd-execute",
      "shell_command": "cd {{vault_path}} && claude /gsd:execute-phase",
      "alias": "GSD: Execute Current Phase",
      "output_handling": "notification"
    }
  ]
}
```

**Available variables:**
- `{{vault_path}}` -- Vault root directory
- `{{file_path}}` -- Current file's full path
- `{{file_name}}` -- Current file name
- `{{title}}` -- Current file title
- `{{clipboard}}` -- Clipboard contents

**Confidence:** MEDIUM -- Shell Commands plugin is well-documented (published docs at publish.obsidian.md/shellcommands). The exact JSON config format for pre-loading commands via `data.json` needs validation at implementation time. The plugin supports working directory configuration and output handling modes.

---

### DF-03: Requirements Traceability Matrix Dashboard

**Value Proposition:** Interactive view showing which requirements map to which phases, their status, and coverage gaps. This is something even dedicated PM tools often do poorly. With Dataview, it can be live-updating.
**Complexity:** Medium
**Dependencies:** TS-01 (frontmatter with requirements field), TS-02 (wikilinks to requirements)
**Notes:** Requires that plan documents include `requirements: [REQ-ID, ...]` in frontmatter.

**Example Dataview Query:**

```dataview
TABLE
  requirements AS "Requirements",
  phase AS "Phase",
  status AS "Status"
FROM ".planning/phases"
WHERE gsd_type = "plan"
SORT phase ASC
```

**DataviewJS for coverage analysis:**

```dataviewjs
const plans = dv.pages('"phases"').where(p => p.gsd_type === "plan");
const allReqs = new Set();
const coveredReqs = new Set();
plans.forEach(p => {
  if (p.requirements) {
    p.requirements.forEach(r => {
      allReqs.add(r);
      if (p.status === "complete") coveredReqs.add(r);
    });
  }
});
const coverage = allReqs.size > 0
  ? Math.round((coveredReqs.size / allReqs.size) * 100)
  : 0;
dv.paragraph(`**Coverage:** ${coveredReqs.size}/${allReqs.size} requirements verified (${coverage}%)`);
```

**Confidence:** MEDIUM -- Dataview supports array fields in frontmatter and `contains()` function for filtering. The exact query patterns need testing with real GSD data to validate nesting and field access.

---

### DF-04: Templater Templates for GSD Workflows

**Value Proposition:** Users can create new phase discussions, plans, or TODOs from within Obsidian using templates that auto-populate frontmatter and wikilinks. This bridges the gap between "reading in Obsidian" and "working in Obsidian."
**Complexity:** Medium
**Dependencies:** Templater plugin, TS-01 (frontmatter schema)
**Notes:** Templater supports JavaScript execution, folder-based default templates, and dynamic variable insertion.

**Example: New Phase Discussion Template**

```markdown
---
gsd_type: context
gsd_project: "<% tp.frontmatter.gsd_project || 'Unknown' %>"
phase: <% await tp.system.prompt("Phase number?") %>
status: not-started
created: <% tp.date.now("YYYY-MM-DD") %>
updated: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - gsd
  - gsd/phase-<% await tp.system.prompt("Phase number?") %>
---

# Phase <% tp.frontmatter.phase %> Discussion

## Context
See [[ROADMAP]] for phase goals.
See [[REQUIREMENTS]] for related requirements.

## Discussion Points

-

## Decisions Made

| Decision | Rationale | Outcome |
|----------|-----------|---------|
|  |  | -- Pending |

## Next Steps

- [ ] Create plan: `/gsd:plan-phase <% tp.frontmatter.phase %>`
```

**Confidence:** MEDIUM -- Templater syntax (`tp.date.now()`, `tp.system.prompt()`, `tp.frontmatter`) confirmed via GitHub repo and community tutorials. Folder-based default templates are a documented Templater feature.

---

### DF-05: Control Panel Note

**Value Proposition:** A single note (`_GSD-Control-Panel.md`) that serves as a command center with quick-access links, current status, and action buttons. Users open this note to orient themselves and take action.
**Complexity:** Low-Medium
**Dependencies:** TS-03 (dashboard queries), DF-02 (shell commands for buttons)
**Notes:** Uses callouts, wikilinks, and Dataview inline queries.

**Example Control Panel:**

```markdown
# GSD Control Panel

> [!tip] Current Position
> **Phase:** `= this.current_phase` | **Status:** `= this.current_status`
> **Last Activity:** `= this.last_activity`

## Quick Navigation

| Document | Description |
|----------|-------------|
| [[PROJECT]] | Vision, requirements, constraints |
| [[ROADMAP]] | Phase structure and progress |
| [[REQUIREMENTS]] | Requirement definitions and traceability |
| [[STATE]] | Current position and session continuity |
| [[_Dashboard]] | Full project dashboard |

## Actions

> [!note] Common Commands
> - Plan current phase: `Ctrl+Shift+P` > "GSD: Plan Current Phase"
> - Execute current phase: `Ctrl+Shift+P` > "GSD: Execute Phase"
> - Check progress: `Ctrl+Shift+P` > "GSD: Show Progress"
> - Add TODO: `Ctrl+Shift+P` > "GSD: Add TODO"

## Recent Changes

```dataview
LIST
FROM ".planning"
SORT file.mtime DESC
LIMIT 5
```
```

**Confidence:** HIGH -- Uses only standard Obsidian markdown, callouts, wikilinks, and basic Dataview queries. No exotic features.

---

### DF-06: Color-Coded Status Tags

**Value Proposition:** Visual status indicators that make document status scannable at a glance. Tags like `#gsd/status/complete` render in green, `#gsd/status/blocked` in red.
**Complexity:** Low
**Dependencies:** TS-06 (CSS snippets)
**Notes:** Requires CSS snippet to style tags by name.

**CSS Snippet:**

```css
/* GSD Status Tag Colors */
.tag[href="#gsd/status/complete"],
a.tag[href="#gsd/status/complete"] {
  background-color: #2d5a27;
  color: #a3d977;
}

.tag[href="#gsd/status/in-progress"],
a.tag[href="#gsd/status/in-progress"] {
  background-color: #4a3d0a;
  color: #f0c040;
}

.tag[href="#gsd/status/blocked"],
a.tag[href="#gsd/status/blocked"] {
  background-color: #5a1a1a;
  color: #ff6b6b;
}

.tag[href="#gsd/status/not-started"],
a.tag[href="#gsd/status/not-started"] {
  background-color: #2a2a3a;
  color: #8888aa;
}

.tag[href="#gsd/status/deferred"],
a.tag[href="#gsd/status/deferred"] {
  background-color: #3a2a3a;
  color: #b088b0;
}
```

**Confidence:** HIGH -- CSS tag styling is a well-documented Obsidian feature. The `.tag[href="..."]` selector pattern is used in multiple community CSS snippet collections.

---

### DF-07: Auto-Update Dashboard After GSD Commands (Hooks)

**Value Proposition:** When a user runs `/gsd:execute-phase` and it completes, the dashboard automatically reflects the new state. Without this, users have to manually regenerate dashboards.
**Complexity:** Medium
**Dependencies:** GSD hook system (already exists for session hooks)
**Notes:** GSD already has a hook system. Add post-execution hooks that update frontmatter on phase documents and regenerate/update the Kanban board.

**Implementation approach:**
- Dataview queries are LIVE -- they re-evaluate when files change. So if GSD updates frontmatter on a plan document (changing `status: in-progress` to `status: complete`), the dashboard TABLE query automatically reflects this.
- The Kanban board is a static markdown file, so it needs regeneration. GSD post-hooks should move cards between columns.
- The `updated` frontmatter field should be set to current date on any GSD-modified file.

**What is automatically live (no hook needed):**
- Dataview TABLE/LIST/TASK queries (re-evaluated on file change)
- Backlinks panel
- Graph view

**What needs explicit hooks:**
- Kanban board card positions
- Any computed aggregate values stored in frontmatter

**Confidence:** MEDIUM -- Dataview's live re-evaluation is confirmed by official docs ("automatically current"). Hook integration depends on GSD's existing hook system, which is documented in the codebase.

---

### DF-08: TODO Aggregation Dashboard

**Value Proposition:** Surfaces all TODOs captured via `/gsd:add-todo` in a single queryable view, tagged by urgency and topic. GSD already stores TODOs in `.planning/todos/` but they're invisible unless you browse the folder.
**Complexity:** Low
**Dependencies:** TS-01 (frontmatter on TODO files), TS-03 (dashboard)
**Notes:** Simple Dataview query against the todos folder.

**Example Query:**

```dataview
TABLE
  status AS "Status",
  urgency AS "Urgency",
  created AS "Captured"
FROM ".planning/todos"
WHERE gsd_type = "todo"
SORT urgency DESC, created DESC
```

**TASK view variant (shows inline checkboxes):**

```dataview
TASK
FROM ".planning/todos"
WHERE !completed
SORT file.ctime DESC
```

**Confidence:** HIGH -- Standard Dataview folder query. No exotic features required.

---

## Anti-Features

Features to explicitly NOT build in v1. These are common mistakes in Obsidian project management setups.

### AF-01: Hub Vault / Multi-Project Aggregation

**Why Avoid:** The PROJECT.md already defers this to v2. Building a hub vault adds significant complexity (symlinks, cross-vault queries, vault registry) for a feature most users won't need initially. Single-project visualization is the core value.
**What to Do Instead:** Focus on making per-project `.planning/` an excellent standalone vault. Add hub vault support in v2 when the per-project patterns are proven.
**Risk if built:** Cross-platform symlink issues on Windows, complex vault management, split attention from core features.

---

### AF-02: Custom Obsidian Plugin

**Why Avoid:** Building a custom plugin requires TypeScript/Obsidian API knowledge, ongoing maintenance as Obsidian updates, and community plugin review for distribution. The hybrid approach (Shell Commands + Kanban + Dataview) achieves 90% of the value at 10% of the cost. The PROJECT.md already decided to defer this.
**What to Do Instead:** Use existing community plugins with pre-configured settings. Pivot to a custom plugin only if the hybrid approach hits a complexity ceiling.
**Risk if built:** Maintenance burden, Obsidian API breaking changes, reviewer bottleneck for community plugin listing.

---

### AF-03: Real-Time Bidirectional Sync

**Why Avoid:** GSD writes files; Obsidian reads files. This is a one-way data flow (GSD -> filesystem -> Obsidian). Trying to make Obsidian edits flow back to GSD (e.g., checking a task in Obsidian updates ROADMAP.md which GSD then reads) creates sync conflicts and race conditions.
**What to Do Instead:** Obsidian is the READ layer; GSD CLI is the WRITE layer. Shell Commands plugin provides "write" actions by triggering GSD commands, not by editing files directly.
**Risk if built:** Data corruption, merge conflicts, state inconsistency between what GSD thinks the state is and what Obsidian shows.

---

### AF-04: Canvas Auto-Generation in v1

**Why Avoid:** Canvas files (`.canvas`) have a JSON format, not markdown. Generating them requires understanding Obsidian's canvas schema (nodes, edges, coordinates, dimensions). The visual layout algorithm is non-trivial. Dashboards cover the same "see project structure" need with simpler implementation.
**What to Do Instead:** Defer to v2. Users who want canvas can manually create one. Document how to do it in the guide.
**Risk if built:** Layout algorithm complexity, fragile canvas JSON format, maintenance burden when canvas format changes.

---

### AF-05: Mobile-Optimized Views

**Why Avoid:** Shell Commands plugin requires desktop Obsidian (Electron/Node.js). Mobile Obsidian lacks CLI access. Building mobile-optimized dashboards for a tool that can only be controlled from desktop creates confusing UX.
**What to Do Instead:** Document that Obsidian mobile can view dashboards (read-only) but GSD actions require desktop. Don't invest in mobile-specific CSS or layouts.
**Risk if built:** User confusion about why buttons don't work on mobile, wasted effort on a secondary use case.

---

### AF-06: Over-Engineered Frontmatter Schema

**Why Avoid:** Adding 15+ frontmatter fields to every document creates maintenance burden. Every GSD template must emit them, every hook must update them, and schema changes require touching every template. Start with the minimum viable schema and add fields as needed.
**What to Do Instead:** Start with 5-7 core fields (gsd_type, gsd_project, status, phase, created, updated, tags). Add fields incrementally when a specific Dataview query needs them.
**Risk if built:** Template bloat, inconsistent frontmatter across documents, friction when updating schema.

---

### AF-07: Daily Note Integration

**Why Avoid:** Daily notes are a personal knowledge management feature that doesn't map to project management workflows. GSD's unit of work is a "phase plan," not a "day." Mixing personal PKM patterns with project management creates confusion.
**What to Do Instead:** Defer to v2. If users want daily notes, they can add them manually.
**Risk if built:** Scope creep into personal productivity territory, conflating project tracking with time tracking.

---

## Feature Dependencies

```
TS-01 (Frontmatter Schema)
  |
  +---> TS-02 (Wikilinks) ---> TS-05 (Graph View / Backlinks)
  |       |
  |       +---> TS-03 (Dashboard) ---> DF-05 (Control Panel)
  |       |       |                       |
  |       |       +---> TS-04 (Phase Status Table)
  |       |       +---> DF-03 (Requirements Matrix)
  |       |       +---> DF-08 (TODO Aggregation)
  |       |
  |       +---> DF-01 (Kanban Board)
  |
  +---> DF-04 (Templater Templates)
  +---> DF-06 (Status Tag Colors)

TS-06 (CSS Styling) ---> DF-06 (Status Tag Colors)
                    ---> TS-03 (Dashboard -- multi-column layout)

TS-07 (Plugin Auto-Config) ---> All plugin-dependent features
                                 (Dataview, Kanban, Templater, Shell Commands)

DF-02 (Shell Commands) ---> DF-05 (Control Panel -- action buttons)
                       ---> DF-07 (Auto-Update Hooks)
```

**Critical path:** TS-01 (Frontmatter) > TS-02 (Wikilinks) > TS-03 (Dashboard) -- these must be built first and in this order.

---

## MVP Recommendation

For MVP, prioritize in this order:

### Phase 1: Foundation (Table Stakes)
1. **TS-01** -- YAML frontmatter schema design and template modification
2. **TS-02** -- Wikilink insertion into all GSD templates
3. **TS-07** -- Plugin auto-configuration (install files for Dataview, Templater, Kanban, Shell Commands)
4. **TS-06** -- Basic CSS snippet for dashboard layout and status colors

### Phase 2: Core Dashboards (Table Stakes + First Differentiators)
5. **TS-03** -- Dataview project dashboard (`_Dashboard.md`)
6. **TS-04** -- Phase status tracking table
7. **DF-05** -- Control panel note (`_GSD-Control-Panel.md`)
8. **DF-08** -- TODO aggregation view

### Phase 3: Enhanced Workflows (Differentiators)
9. **DF-01** -- Kanban board for phase management
10. **DF-02** -- Shell Commands integration
11. **DF-04** -- Templater templates for GSD workflows
12. **DF-06** -- Color-coded status tags

### Phase 4: Polish and Automation
13. **DF-03** -- Requirements traceability matrix
14. **DF-07** -- Auto-update hooks after GSD commands
15. **TS-05** -- Graph view optimization (ensure link density is meaningful)

### Defer to Post-MVP:
- **AF-01** Hub vault -- requires cross-vault infrastructure
- **AF-02** Custom plugin -- premature optimization
- **AF-04** Canvas generation -- complex layout algorithm
- **AF-07** Daily notes -- scope creep

---

## Plugin Ecosystem Risk Assessment

| Plugin | Stars | Last Release | Maintenance Risk | Mitigation |
|--------|-------|--------------|-----------------|------------|
| Dataview | 12k+ | Active | LOW | De facto standard; community would fork if abandoned |
| Templater | 7k+ | Active | LOW | Widely used; template ecosystem depends on it |
| Kanban | 4k+ | May 2024 | MEDIUM | Seeking new maintainers; 532 open issues. Consider Task Board plugin as fallback |
| Shell Commands | 1.4k+ | Nov 2024 | LOW-MEDIUM | Solo maintainer; well-documented. Alternative: Terminal plugin |
| Modular CSS Layout | ~500 | Active | LOW | Pure CSS; no plugin dependency |

**Key risk:** The Kanban plugin is the weakest link. If it becomes unmaintained, alternatives include:
- **Task Board plugin** -- Kanban-style interface for tasks, inspired by GitHub project boards
- **CardBoard plugin** -- Kanban for markdown tasks
- **MKanban (folder-based fork)** -- Fork with folder-based board structure
- Fall back to Dataview TABLE with status column (less visual but more stable)

---

## Sources

### HIGH Confidence (Official Documentation)
- [Obsidian Metadata/Properties](https://help.obsidian.md/Editing+and+formatting/Metadata)
- [Obsidian Internal Links](https://help.obsidian.md/links)
- [Obsidian CSS Snippets](https://help.obsidian.md/snippets)
- [Dataview Documentation](https://blacksmithgu.github.io/obsidian-dataview/)
- [Dataview Query Types](https://blacksmithgu.github.io/obsidian-dataview/queries/query-types/)
- [Dataview Add Metadata](https://blacksmithgu.github.io/obsidian-dataview/annotation/add-metadata/)
- [Obsidian Kanban GitHub](https://github.com/mgmeyers/obsidian-kanban)
- [Shell Commands GitHub](https://github.com/Taitava/obsidian-shellcommands)
- [Shell Commands Documentation](https://publish.obsidian.md/shellcommands/Index)
- [Templater GitHub](https://github.com/SilentVoid13/Templater)

### MEDIUM Confidence (Community Sources, Cross-Referenced)
- [Dataview Dashboard Examples - XDA Developers](https://www.xda-developers.com/used-obsidians-dataview-plugin-live-dashboard/)
- [Canvas + Dataview for Visual PM - XDA Developers](https://www.xda-developers.com/use-obsidian-canvas-dataview-plugins-manage-projects-visually/)
- [Modular CSS Layout - efemkay GitHub](https://github.com/efemkay/obsidian-modular-css-layout)
- [Multi-Column Callout Docs](https://efemkay.github.io/obsidian-modular-css-layout/multi-column/02-multi-column-callout/)
- [Obsidian CSS Snippets Collection](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets)
- [Dataview Progress Bar Forum Post](https://forum.obsidian.md/t/dataview-progress-bar-for-tasks-in-current-page/77024)
- [Obsidian PM Workflow Forum Post](https://forum.obsidian.md/t/my-project-management-workflow-an-in-depth-explanation/82508)
- [Obsidian Project Management Guide - Obsibrain](https://blog.obsibrain.com/other-articles/obsidian-project-management-a-complete-guide-to-mastering-complex-projects)
- [Replacing the Projects Plugin - Practical PKM](https://practicalpkm.com/replacing-the-projects-plugin/)
- [WunderTech Dataview Guide 2026](https://www.wundertech.net/dataview-obsidian/)
- [Dashboard++ Forum Post](https://forum.obsidian.md/t/dashboard-a-simple-organization-and-navigation-method-for-obsidian-vaults/33197)

### LOW Confidence (Single Source, Needs Validation)
- Kanban `data.json` exact pre-configuration format needs testing at implementation time
- Shell Commands `data.json` exact format for pre-loading commands needs testing
- Templater folder-based auto-template assignment needs testing with `.planning/` directory structure
- Obsidian `community-plugins.json` format for pre-listing plugins needs validation

---

*Researched: 2026-01-28*
*Confidence: MEDIUM-HIGH overall -- plugin APIs and query syntax are well-documented; GSD-specific integration patterns need validation during implementation*
