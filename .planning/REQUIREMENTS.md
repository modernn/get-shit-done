# Requirements: GSD Obsidian Integration

**Defined:** 2026-01-28
**Core Value:** Make GSD's densely interconnected project documents visible through Obsidian's graph view, dashboards, and visual task management.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation

- [ ] **FOUN-01**: All GSD-generated documents include YAML frontmatter with gsd_type, status, created, updated, tags, and document-specific fields (phase, plan, requirements, confidence)
- [ ] **FOUN-02**: All GSD-generated documents use `[[wikilinks]]` to reference related documents (ROADMAP links to phase plans, plans link to requirements, verification links to plans)
- [ ] **FOUN-03**: `/gsd:obsidian-setup` command scaffolds `.obsidian/` directory with plugin configs, workspace settings, and enabled community plugins (Dataview, Templater, Kanban, Shell Commands)
- [ ] **FOUN-04**: Plugin auto-configuration pre-generates `data.json` settings for Dataview (enable inline queries, JS queries disabled), Templater (template folder path), Kanban, and Shell Commands
- [ ] **FOUN-05**: CSS snippets installed in `.obsidian/snippets/` for multi-column dashboard layout, color-coded status tags, and GSD-branded callout styles
- [ ] **FOUN-06**: `.obsidian/` directory has correct `.gitignore` entries (workspace.json, cache, plugins downloaded at runtime) while preserving committed config (community-plugins.json, appearance.json, snippets)
- [ ] **FOUN-07**: Frontmatter schema uses strict conventions — quoted strings, flat structure, ISO dates, no `#` prefix on tags — to prevent YAML parsing failures in Obsidian

### Dashboards

- [ ] **DASH-01**: `_Dashboard.md` generated in `.planning/` with Dataview queries showing current phase, phase progress table, open tasks, recent activity, and requirements coverage
- [ ] **DASH-02**: Phase status tracking table uses Dataview TABLE query against phase documents with status, task count, and last-updated columns
- [ ] **DASH-03**: Requirements traceability matrix shows which phases cover which requirements, using Dataview query against frontmatter `requirements` field
- [ ] **DASH-04**: TODO aggregation view surfaces all captured TODOs from `.planning/todos/` with status, priority, and creation date
- [ ] **DASH-05**: `/gsd:obsidian-dashboard` command regenerates all dashboard files with current project data

### Workflow

- [ ] **WORK-01**: `_Kanban.md` generated in `.planning/` as a markdown-backed Kanban board with columns for Pending, In Progress, Complete, and Blocked phases
- [ ] **WORK-02**: Kanban board cards include phase name, goal summary, and requirement count, linking to phase plan documents
- [ ] **WORK-03**: `_GSD-Control-Panel.md` provides quick navigation links to all GSD documents, current phase indicator, and copy-paste command blocks for common GSD workflows
- [ ] **WORK-04**: Shell Commands plugin pre-configured with GSD commands (plan-phase, execute-phase, progress, verify-work) accessible from Obsidian command palette
- [ ] **WORK-05**: Templater templates installed for creating new phase discussions, capturing TODOs, and quick task notes from within Obsidian
- [ ] **WORK-06**: `/gsd:obsidian-sync` command force-refreshes all Obsidian artifacts (dashboards, Kanban, control panel) from current GSD state

### Automation

- [ ] **AUTO-01**: Post-execution hooks update Obsidian dashboards and Kanban board after GSD commands complete (new-project, execute-phase, complete-milestone)
- [ ] **AUTO-02**: `_Getting-Started.md` generated with explicit Restricted Mode warning, step-by-step plugin enable instructions, and recommended first actions
- [ ] **AUTO-03**: Installer `--obsidian` flag installs global Obsidian resources (templates, scripts, CSS snippets) to `~/.claude/gsd/obsidian/` during `npx get-shit-done-cc` installation

### Installer

- [ ] **INST-01**: `bin/install.js` modified to accept `--obsidian` flag and install Obsidian resources alongside standard GSD installation
- [ ] **INST-02**: Global Obsidian resources directory created at `~/.claude/gsd/obsidian/` with templates, CSS snippets, and plugin config defaults
- [ ] **INST-03**: Installation reports Obsidian resources location and next steps (run `/gsd:obsidian-setup` in a project)

### Templates

- [ ] **TMPL-01**: All 22+ existing GSD templates updated to emit YAML frontmatter with appropriate gsd_type, status, and document-specific metadata
- [ ] **TMPL-02**: All existing GSD templates updated to include `[[wikilinks]]` for cross-document references
- [ ] **TMPL-03**: New Obsidian-specific templates created for dashboards, Kanban boards, control panels, and getting-started guides
- [ ] **TMPL-04**: Templater-compatible templates created for in-Obsidian workflows (new discussion, add TODO, quick task)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Hub Vault

- **HUB-01**: Multi-project Hub vault created at `~/Obsidian/GSD-Hub/` with all-projects registry
- **HUB-02**: Cross-project timeline showing activity across all GSD projects
- **HUB-03**: `/gsd:obsidian-sync` extends to push project state to Hub vault
- **HUB-04**: Hub Dataview dashboards aggregate status from all registered projects

### Custom Plugin

- **PLUG-01**: Custom Obsidian plugin built in TypeScript for direct GSD command execution
- **PLUG-02**: Custom plugin provides sidebar panel with phase status and one-click command triggers
- **PLUG-03**: Custom plugin hooks into Kanban card movements to trigger GSD phase transitions

### Visual

- **VIS-01**: Canvas auto-generation (`/gsd:obsidian-canvas`) creates visual roadmap with phase nodes and dependency edges
- **VIS-02**: Mermaid diagram generation for dependency graphs and state machines
- **VIS-03**: Mobile-friendly simplified dashboard views for Obsidian iOS/Android

### Workflow

- **WFLOW-01**: Daily note integration with GSD status template
- **WFLOW-02**: Export formatted project reports from GSD data

## Out of Scope

| Feature | Reason |
|---------|--------|
| Bidirectional Obsidian to GSD sync | Architectural anti-pattern; GSD writes, Obsidian reads. Bidirectional sync introduces race conditions and state conflicts |
| Custom Obsidian plugin for v1 | Premature optimization; hybrid approach (Shell Commands + Kanban) validates integration needs first |
| Mobile shell command execution | Obsidian mobile lacks Node.js; Shell Commands plugin is desktop-only |
| VS Code + Foam support | Obsidian-first; evaluate alternatives after v1 proves the concept |
| Datacore or Obsidian Bases | Immature replacements for Dataview; not ready for production use |
| DataviewJS queries in v1 | DQL covers all v1 dashboard needs; JS queries add complexity and security surface |
| Symlinks for shared resources | Officially discouraged by Obsidian; breaks on Windows; use file copying |
| Paid/proprietary plugins | All plugins must be free and open source community plugins |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| FOUN-01 | Phase 1 | Pending |
| FOUN-02 | Phase 1 | Pending |
| FOUN-03 | Phase 1 | Pending |
| FOUN-04 | Phase 1 | Pending |
| FOUN-05 | Phase 1 | Pending |
| FOUN-06 | Phase 1 | Pending |
| FOUN-07 | Phase 1 | Pending |
| DASH-01 | Phase 2 | Pending |
| DASH-02 | Phase 2 | Pending |
| DASH-03 | Phase 2 | Pending |
| DASH-04 | Phase 2 | Pending |
| DASH-05 | Phase 4 | Pending |
| WORK-01 | Phase 2 | Pending |
| WORK-02 | Phase 2 | Pending |
| WORK-03 | Phase 2 | Pending |
| WORK-04 | Phase 3 | Pending |
| WORK-05 | Phase 3 | Pending |
| WORK-06 | Phase 4 | Pending |
| AUTO-01 | Phase 3 | Pending |
| AUTO-02 | Phase 1 | Pending |
| AUTO-03 | Phase 4 | Pending |
| INST-01 | Phase 4 | Pending |
| INST-02 | Phase 4 | Pending |
| INST-03 | Phase 4 | Pending |
| TMPL-01 | Phase 1 | Pending |
| TMPL-02 | Phase 1 | Pending |
| TMPL-03 | Phase 2 | Pending |
| TMPL-04 | Phase 3 | Pending |

**Coverage:**
- v1 requirements: 28 total
- Mapped to phases: 28
- Unmapped: 0

---
*Requirements defined: 2026-01-28*
*Last updated: 2026-01-28 after roadmap compaction (6 phases to 4)*
