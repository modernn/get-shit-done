# Roadmap

**Project:** GSD Obsidian Integration
**Created:** 2026-01-28
**Phases:** 4

## Overview

This roadmap transforms GSD's `.planning/` directory into a rich Obsidian vault through 4 phases: vault scaffolding and metadata first (foundation, frontmatter, wikilinks, templates), then dashboards and visual tools (Dataview dashboards, Kanban, control panel), then workflow tooling (Shell Commands, Templater, auto-update hooks), and finally CLI commands and installer integration. Each phase delivers a complete, verifiable capability. The structure front-loads the entire metadata layer so dashboards and visual tools can query fully-formed frontmatter from Phase 1.

## Phases

### Phase 1: Vault Foundation & Metadata

**Goal:** User can run `/gsd:obsidian-setup` and open `.planning/` in Obsidian as a fully configured vault where every GSD document carries YAML frontmatter, wikilink cross-references, and working plugin configuration -- enabling Properties panel, graph view, backlinks, and Dataview queries out of the box.
**Depends on:** Nothing (first phase)
**Requirements:** FOUN-01, FOUN-02, FOUN-03, FOUN-04, FOUN-05, FOUN-06, FOUN-07, AUTO-02, TMPL-01, TMPL-02

**Success Criteria:**
1. User runs `/gsd:obsidian-setup` and an `.obsidian/` directory is created inside `.planning/` with community-plugins.json, appearance.json, plugin config directories, and CSS snippets
2. User opens `.planning/` as an Obsidian vault and sees Dataview, Templater, Kanban, and Shell Commands listed as installed plugins (ready to enable), with `_Getting-Started.md` explaining Restricted Mode and next steps
3. User opens any GSD-generated document in Obsidian and sees a populated Properties panel (gsd_type, status, created, tags, and document-specific fields) with strict YAML conventions (quoted strings, flat structure, ISO dates)
4. User clicks a `[[wikilink]]` in any GSD document and navigates directly to the referenced document; Graph View shows a connected network of GSD documents with visible relationships
5. User can commit the vault config to git without workspace cache or runtime plugin files cluttering the repo

**Plans:** (created by /gsd:plan-phase)

---

### Phase 2: Dashboards & Visual Tools

**Goal:** User has a live-updating project dashboard, a drag-and-drop Kanban board for phase lifecycle, and a control panel for quick navigation -- the primary visual value of the Obsidian integration.
**Depends on:** Phase 1 (dashboards query frontmatter metadata; Kanban cards use wikilinks; all plugins configured)
**Requirements:** DASH-01, DASH-02, DASH-03, DASH-04, WORK-01, WORK-02, WORK-03, TMPL-03

**Success Criteria:**
1. User opens `_Dashboard.md` and sees current phase, phase progress table (status, task count, last-updated), open tasks summary, requirements coverage, and TODO aggregation -- all rendered live by Dataview with multi-column CSS layout
2. User completes a phase or updates a plan, and the dashboard reflects the new status automatically on next Dataview refresh (within seconds)
3. User opens `_Kanban.md` in Obsidian and sees a board with columns for Pending, In Progress, Complete, and Blocked, with phase cards showing name, goal summary, and requirement count
4. User clicks a phase card on the Kanban board and navigates to the linked phase plan document
5. User opens `_GSD-Control-Panel.md` and sees quick navigation links to all GSD documents, current phase indicator, and copy-paste command blocks for common GSD workflows

**Plans:** (created by /gsd:plan-phase)

---

### Phase 3: Workflow Tooling

**Goal:** User can work entirely within Obsidian -- triggering GSD commands from the command palette, creating new discussions and TODOs via Templater templates, and having dashboards auto-update after GSD operations.
**Depends on:** Phase 2 (dashboards and Kanban must exist for auto-update hooks to refresh them; control panel provides navigation context), Phase 1 (Shell Commands and Templater plugins configured)
**Requirements:** WORK-04, WORK-05, TMPL-04, AUTO-01

**Success Criteria:**
1. User opens Obsidian command palette, types a GSD command name (e.g., "plan-phase", "execute-phase"), and the Shell Commands plugin executes it in the terminal
2. User triggers a Templater template from within Obsidian to create a new phase discussion note or capture a TODO, and the resulting file has correct frontmatter and wikilinks
3. After a GSD command completes (new-project, execute-phase, complete-milestone), dashboards and Kanban board are automatically refreshed via post-execution hooks

**Plans:** (created by /gsd:plan-phase)

---

### Phase 4: Commands & Installer

**Goal:** The Obsidian integration is installable via `--obsidian` flag, all regeneration/sync commands work, and global resources are available for new projects.
**Depends on:** Phase 3 (all Obsidian artifacts must exist before sync/regeneration commands can refresh them), Phase 2 (dashboard regeneration command)
**Requirements:** DASH-05, WORK-06, INST-01, INST-02, INST-03, AUTO-03

**Success Criteria:**
1. User runs `/gsd:obsidian-dashboard` and all dashboard files are regenerated with current project data
2. User runs `/gsd:obsidian-sync` and all Obsidian artifacts (dashboards, Kanban, control panel) are force-refreshed from current GSD state
3. User runs `npx get-shit-done-cc --obsidian` and Obsidian resources (templates, CSS snippets, plugin config defaults) are installed to `~/.claude/gsd/obsidian/`
4. After installation, user sees a report showing the Obsidian resources location and next steps (run `/gsd:obsidian-setup` in a project)

**Plans:** (created by /gsd:plan-phase)

---

## Progress

| Phase | Status | Completed |
|-------|--------|-----------|
| 1 - Vault Foundation & Metadata | Not started | -- |
| 2 - Dashboards & Visual Tools | Not started | -- |
| 3 - Workflow Tooling | Not started | -- |
| 4 - Commands & Installer | Not started | -- |

---

*Roadmap for milestone: v1.0*
