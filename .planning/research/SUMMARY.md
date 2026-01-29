# Project Research Summary

**Project:** GSD Obsidian Integration
**Domain:** CLI meta-prompting framework + Obsidian knowledge management visualization layer
**Researched:** 2026-01-28
**Confidence:** HIGH

## Executive Summary

The GSD Obsidian integration is a filesystem-level bridge between a CLI-based project management framework and a markdown-first knowledge management tool. The expert approach is clear: **do not build a custom Obsidian plugin.** Instead, GSD generates pre-configured vault structures (`.obsidian/` configuration JSON, Dataview-powered dashboards, Kanban markdown boards, and JSON Canvas files) using only Node.js `fs` operations -- zero new runtime dependencies. Community plugins (Dataview, Templater, Kanban, Shell Commands) handle all rendering inside Obsidian. This "file-over-app" architecture exploits the natural overlap where GSD already writes markdown to `.planning/` and Obsidian already reads markdown from vault directories.

The recommended approach is a layered, additive integration: new files are added alongside existing GSD artifacts (prefixed with `_` for Obsidian-specific files like `_Dashboard.md`), existing GSD templates gain optional YAML frontmatter, and `.planning/` itself becomes the Obsidian vault root. The entire integration is purely additive to the GSD codebase -- no existing commands or workflows are modified -- preserving upstream mergeability. The key technical insight is that Dataview DQL queries against GSD's existing frontmatter metadata provide live-updating dashboards without any sync mechanism, because Obsidian's filesystem watcher handles change detection automatically.

The primary risks are: (1) the Restricted Mode trust gate on first vault open, which silently disables all plugins and makes dashboards render as raw markdown; (2) Windows symlink failures, which are completely avoided by using file copying instead; (3) Kanban plugin fragility and uncertain maintenance future; and (4) race conditions when CLI writes files while Obsidian is open. All four are well-understood and have documented prevention strategies. The critical architectural decision -- no symlinks, no plugin distribution, no bidirectional sync -- eliminates the most dangerous failure modes upfront.

## Key Findings

### Recommended Stack

GSD's Obsidian integration requires **zero new runtime dependencies**. The entire stack is Node.js built-in `fs`/`path`/`os` modules writing JSON configuration files and markdown templates. Obsidian's configuration is entirely JSON-based (`.obsidian/*.json`), and all content files are markdown with YAML frontmatter -- both formats GSD already produces.

**Core technologies:**
- **Node.js fs built-ins (>=16.7.0):** Vault scaffolding, config generation, dashboard creation -- matches GSD's existing zero-dependency constraint
- **Dataview DQL queries (v0.5.70):** Dashboard engine for live-updating phase tables, task lists, and activity feeds -- SQL-like syntax, sandboxed, read-only
- **JSON Canvas spec (v1.0):** Visual roadmap generation as interactive node graphs -- open standard, MIT-licensed, native Obsidian format
- **YAML frontmatter:** Primary metadata layer enabling all Dataview queries -- GSD's SUMMARY.md templates already include queryable frontmatter

**Community plugins (user-installed, GSD provides config only):**
- Dataview (10M+ downloads, maintained) -- dashboard queries
- Templater (3.5M+ downloads, actively maintained) -- template insertion with dynamic variables
- Kanban (2M+ downloads, **seeking new maintainers**) -- visual phase boards
- Shell Commands (500K+ downloads, stable) -- optional CLI integration

**What NOT to use:** Obsidian Bases (immature, no TASK view), Datacore (unstable), DataviewJS (overkill for v1), symlinks (officially discouraged), custom Obsidian plugin (defer to v2), Mermaid diagrams (Canvas is superior).

### Expected Features

**Must have (table stakes):**
- **TS-01: YAML frontmatter on all GSD documents** -- enables all Dataview queries and Properties panel
- **TS-02: Wikilinks between GSD documents** -- enables graph view, backlinks, and navigation
- **TS-03: Dataview project dashboard** -- the primary value proposition; single-page project status
- **TS-04: Phase status tracking table** -- live-updating progress view
- **TS-05: Graph view and backlinks** -- automatic once wikilinks exist
- **TS-06: CSS styling for dashboards** -- multi-column layout via callout-based CSS
- **TS-07: Plugin auto-configuration** -- pre-generate `.obsidian/` config so plugins work on first open

**Should have (differentiators):**
- **DF-01: Kanban board** for phase management (visual drag-and-drop lifecycle)
- **DF-02: Shell Commands integration** for triggering GSD from Obsidian (optional, advanced)
- **DF-03: Requirements traceability matrix** (Dataview query over requirement frontmatter)
- **DF-04: Templater templates** for creating discussions, TODOs from within Obsidian
- **DF-05: Control panel note** with quick navigation and command references
- **DF-06: Color-coded status tags** via CSS snippets
- **DF-07: Auto-update hooks** after GSD commands (Kanban board regeneration)
- **DF-08: TODO aggregation dashboard** (surface all captured TODOs)

**Defer (v2+):**
- Hub vault / multi-project aggregation (symlink complexity, scope creep)
- Custom Obsidian plugin (high maintenance, premature optimization)
- Canvas auto-generation (complex layout algorithm; dashboards cover the same need)
- Mobile-optimized views (Shell Commands requires desktop)
- Daily note integration (scope creep into personal PKM)
- Real-time bidirectional sync (architectural anti-pattern; GSD writes, Obsidian reads)

### Architecture Approach

The architecture follows a **"File-Over-App, Additive-Only"** principle. GSD writes files that Obsidian reads, with zero runtime coupling. The integration is cleanly layered: new Obsidian-specific commands, agents, workflows, and templates sit alongside existing GSD files without modifying them. The `.planning/` directory IS the vault root, which prevents Obsidian from indexing source code. Obsidian-specific files use underscore prefix convention (`_Dashboard.md`, `_Kanban.md`) to sort to the top of the file explorer.

**Major components:**
1. **Obsidian Commands** (`commands/gsd/obsidian-*.md`) -- 4 new user-facing slash commands: setup, dashboard, sync, canvas
2. **Vault Config Generator** -- writes `.obsidian/` JSON configs, plugin settings, CSS snippets at setup time
3. **Dashboard Generator** -- creates `_Dashboard.md` with Dataview DQL queries against GSD frontmatter
4. **Kanban Generator** -- creates `_Kanban.md` from ROADMAP.md phase data
5. **Canvas Generator** -- creates `roadmap.canvas` (JSON Canvas) with phase nodes and dependency edges
6. **Hub Vault** (optional) -- multi-project overview at `~/Obsidian/GSD-Hub/`, populated by explicit sync command

**Data flow is unidirectional:** GSD CLI writes files -> filesystem -> Obsidian renders. Obsidian's file watcher auto-detects changes. Dataview re-queries on its 2.5s refresh interval. No push/sync/IPC mechanism needed.

### Critical Pitfalls

1. **Restricted Mode trust gate (Pitfall #1)** -- First-open security dialog silently disables all plugins if user clicks wrong button. **Avoid by:** generating a prominent `_Getting-Started.md` with explicit instructions and screenshots. This is the #1 support issue to prevent.

2. **Symlinks break on Windows and Obsidian warns against them (Pitfalls #2, #3)** -- Windows requires admin/Developer Mode for symlinks; Obsidian officially warns against symlinks in vaults (data corruption risk). **Avoid by:** using file copying exclusively. Never symlink anything under `.obsidian/`.

3. **Kanban board format fragility (Pitfall #5)** -- External modification of Kanban markdown can break the plugin's strict parser. Plugin is seeking new maintainers. **Avoid by:** treating Kanban as a GSD-generated read-only artifact; consider Dataview tables as fallback.

4. **Race conditions on concurrent file writes (Pitfall #4)** -- CLI writing while Obsidian is open can cause stale cache or data loss. **Avoid by:** writing to new files rather than modifying open ones; atomic writes via rename; documenting 1-2s refresh delay.

5. **YAML frontmatter parsing fragility (Pitfall #7)** -- Unquoted colons, `#` in tags, nested structures all cause silent failures. **Avoid by:** strict frontmatter schema with quoted strings, flat structure, ISO dates, no `#` prefix on tags.

## Implications for Roadmap

Based on combined research, the integration naturally divides into 5 phases ordered by dependency chain and risk mitigation.

### Phase 1: Vault Foundation and Configuration
**Rationale:** Everything depends on having a correctly configured `.obsidian/` directory. Frontmatter schema and wikilink conventions must be defined before any content is generated. This phase eliminates the highest-risk pitfalls (symlinks, trust gate, YAML parsing) immediately.
**Delivers:** `/gsd:obsidian-setup` command that scaffolds a working Obsidian vault from any `.planning/` directory, with plugin configs, CSS snippets, `.gitignore`, and a getting-started guide.
**Addresses:** TS-01 (frontmatter schema), TS-07 (plugin auto-config), TS-06 (CSS snippets)
**Avoids:** Pitfall #1 (trust gate -- via getting-started guide), Pitfall #2/#3 (symlinks -- use file copy), Pitfall #7 (YAML -- strict schema), Pitfall #10 (external .obsidian/ modification -- setup before first open), Pitfall #11 (gitignore), Pitfall #12 (Templater relative paths), Pitfall #14 (core Templates plugin conflict)

### Phase 2: Dashboards and Wikilinks
**Rationale:** Dashboards are the primary value proposition. They depend on Phase 1's vault config and frontmatter schema. Wikilinks must be added to enable graph view and backlinks. This phase validates the entire integration concept -- if dashboards work, the integration is viable.
**Delivers:** `_Dashboard.md` with live Dataview queries, `_Control-Panel.md` with navigation, wikilinks across all GSD documents, TODO aggregation view.
**Addresses:** TS-02 (wikilinks), TS-03 (dashboard), TS-04 (phase status table), TS-05 (graph/backlinks), DF-05 (control panel), DF-08 (TODO aggregation)
**Avoids:** Pitfall #6 (naming collisions -- use full phase-prefixed filenames in wikilinks), Pitfall #8 (performance -- limit to 3-5 queries per page, scope with FROM clauses)

### Phase 3: Kanban Board and Visual Roadmap
**Rationale:** Kanban and Canvas are visual differentiators that depend on Phase 1's vault config and Phase 2's frontmatter data. They can be built in parallel. Kanban carries maintenance risk (plugin seeking maintainers) so it should be loosely coupled and swappable.
**Delivers:** `_Kanban.md` phase lifecycle board, `roadmap.canvas` visual dependency graph, status color mapping.
**Addresses:** DF-01 (Kanban board), DF-06 (color-coded status tags)
**Avoids:** Pitfall #5 (Kanban fragility -- GSD generates board as read-only; document as "do not edit"), Pitfall #15 (unmaintained plugin -- keep loosely coupled, have Dataview table fallback)

### Phase 4: Templates and CLI Integration
**Rationale:** Templater templates and Shell Commands are "working in Obsidian" features that depend on everything prior working correctly. Shell Commands is optional and the riskiest plugin integration (cross-platform gaps, security concerns), so it belongs in a later phase.
**Delivers:** Templater templates for new discussions/TODOs, optional Shell Commands for triggering GSD from Obsidian, auto-update hooks for post-command dashboard refresh.
**Addresses:** DF-02 (Shell Commands), DF-04 (Templater templates), DF-07 (auto-update hooks), DF-03 (requirements traceability matrix)
**Avoids:** Pitfall #9 (Shell Commands security -- make optional, document-only approach for v1), Pitfall #4 (race conditions -- atomic writes in hooks)

### Phase 5: Hub Vault and Polish
**Rationale:** Hub vault is the most complex and least essential component. It depends on per-project vaults working correctly. Existing command integration (post-execution hooks) modifies existing GSD files, so it should only happen after the Obsidian layer is proven stable.
**Delivers:** Multi-project Hub vault at `~/Obsidian/GSD-Hub/`, `/gsd:obsidian-sync` command, cross-project timeline, installer `--obsidian` flag, existing command integration hooks.
**Addresses:** Hub vault aggregation, installer extension, post-execution refresh
**Avoids:** Pitfall #18 (upstream merge conflicts -- minimal existing file modifications, additive only)

### Phase Ordering Rationale

- **Dependency chain:** Vault config (P1) -> Dashboards (P2) -> Visual artifacts (P3) -> Workflow features (P4) -> Multi-project (P5)
- **Risk front-loading:** Phase 1 eliminates all critical pitfalls (symlinks, trust gate, YAML, gitignore). Phase 2 validates the core value proposition. If P1+P2 work, the integration is viable.
- **Feature grouping by architecture layer:** P1 = filesystem config, P2 = Dataview content, P3 = visual artifacts, P4 = workflow tooling, P5 = multi-project orchestration
- **Kanban isolation:** Kanban is in Phase 3 (not Phase 2) because of maintenance risk. If the plugin dies, Phase 3 is the only phase affected; dashboards (Phase 2) continue working via Dataview tables.
- **Hub vault deferral:** Hub vault is the only component that touches external directories (`~/Obsidian/`). It adds complexity with minimal initial value. Most users start with a single project.

### Research Flags

**Phases likely needing deeper research during planning:**
- **Phase 3 (Kanban/Canvas):** Kanban plugin's exact markdown parser expectations need hands-on testing. Canvas layout algorithm for phase dependency graphs needs prototyping. Evaluate Kanban Plus fork as potential alternative.
- **Phase 4 (Shell Commands):** Shell Commands `data.json` schema is version-dependent and poorly documented. Cross-platform command syntax needs per-OS testing. Claude CLI `--command` flag needs verification.
- **Phase 5 (Hub Vault):** Cross-project aggregation patterns need design work. Hub Dataview queries across project stubs need prototyping.

**Phases with standard patterns (skip research-phase):**
- **Phase 1 (Vault Foundation):** Obsidian `.obsidian/` configuration is exhaustively documented. JSON formats are stable and well-known. File copying is trivial.
- **Phase 2 (Dashboards):** Dataview DQL query syntax is mature and well-documented. Wikilink conventions are straightforward. Multiple community examples exist.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Zero new dependencies; Node.js fs + JSON/Markdown only. Plugin versions verified against GitHub releases. |
| Features | MEDIUM-HIGH | Feature set clear; some plugin config formats (Shell Commands, Kanban data.json) need validation at implementation time. |
| Architecture | HIGH | File-over-app pattern is proven. Additive-only approach preserves upstream mergeability. Data flow is inherently unidirectional. |
| Pitfalls | HIGH | 18 pitfalls identified with verified sources. All critical pitfalls have documented prevention strategies. |

**Overall confidence:** HIGH

### Gaps to Address

- **Shell Commands `data.json` exact schema:** Version-dependent, needs testing against installed plugin version at implementation time. LOW confidence in pre-configuration working correctly.
- **Kanban plugin long-term viability:** Seeking new maintainers with 532 open issues. Must have fallback strategy (Dataview tables or Kanban Plus fork). Monitor before Phase 3.
- **Claude CLI non-interactive invocation:** Shell Commands integration assumes Claude Code supports a `--command` flag or similar. Needs verification. Fallback: copy command to clipboard.
- **Workspace.json format stability:** Undocumented officially, observed from real vaults. May vary between Obsidian versions. GSD should generate it but expect it may need adjustment.
- **Obsidian Bases trajectory:** May eventually replace Dataview for simpler queries. Not ready for v1 (no TASK view) but worth monitoring for v2.
- **Windows-specific path testing:** User is on Windows. All path handling, Shell Commands, and file operations need explicit Windows testing.

## Sources

### Primary (HIGH confidence)
- [Obsidian Help: Configuration Folder](https://help.obsidian.md/configuration-folder)
- [Obsidian Help: Symbolic links and junctions](https://help.obsidian.md/Symbolic+links+and+junctions)
- [Obsidian Help: Community Plugins](https://help.obsidian.md/community-plugins)
- [Obsidian Help: URI Scheme](https://help.obsidian.md/Extending+Obsidian/Obsidian+URI)
- [JSON Canvas Spec 1.0](https://jsoncanvas.org/spec/1.0/)
- [Dataview Documentation](https://blacksmithgu.github.io/obsidian-dataview/)
- [Dataview GitHub Releases](https://github.com/blacksmithgu/obsidian-dataview/releases) -- v0.5.70
- [Templater GitHub Releases](https://github.com/SilentVoid13/Templater/releases) -- v2.18.0
- [Kanban GitHub](https://github.com/mgmeyers/obsidian-kanban) -- v2.0.51
- [Shell Commands GitHub](https://github.com/Taitava/obsidian-shellcommands) -- v0.23.0
- [Obsidian Developer Docs: Plugin API](https://docs.obsidian.md/Plugins/Getting+started/Build+a+plugin)

### Secondary (MEDIUM confidence)
- [Obsidian Forum: Dataview performance](https://forum.obsidian.md/t/dataview-very-slow-performance/52592)
- [Obsidian Forum: YAML frontmatter status](https://forum.obsidian.md/t/current-status-for-parsing-working-with-yaml-frontmatter/70290)
- [Obsidian Forum: gitignore best practices](https://forum.obsidian.md/t/what-should-i-gitignore-for-my-vaults-github-repository/101077)
- [Obsidian Forum: File watcher scope](https://forum.obsidian.md/t/expand-the-file-watcher-capability-to-the-whole-vault-instead-of-just-the-root/174)
- [efemkay Modular CSS Layout](https://github.com/efemkay/obsidian-modular-css-layout)
- [Obsidian Rocks: Dataview vs Datacore vs Bases](https://obsidian.rocks/dataview-vs-datacore-vs-obsidian-bases/)
- [Shell Commands Documentation](https://publish.obsidian.md/shellcommands/Index)
- [Kanban Frontmatter Limitations](https://publish.obsidian.md/kanban/FAQs/Frontmatter+limitations+&+gotchas)

### Tertiary (LOW confidence -- needs validation)
- Shell Commands `data.json` exact pre-configuration format (version-dependent)
- Kanban `data.json` exact settings format
- `workspace.json` internal structure (undocumented, observed)
- Templater folder templates behavior with `.planning/` directory structure
- Claude CLI `--command` flag for non-interactive invocation

---
*Research completed: 2026-01-28*
*Ready for roadmap: yes*
