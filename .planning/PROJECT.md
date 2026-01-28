# GSD Obsidian Integration

## What This Is

First-class Obsidian integration for the Get Shit Done (GSD) meta-prompting framework. Turns GSD's `.planning/` directory into a rich Obsidian vault with dashboards, wikilinked documents, and visual task management via Kanban boards. Users can visualize project structure, track progress, and trigger GSD workflows from within Obsidian using existing community plugins.

## Core Value

GSD creates densely interconnected project documents that are invisible to visual tools. Obsidian makes that structure visible — graph view shows dependencies, backlinks answer "what touches this requirement?", and dashboards surface progress without running commands.

## Requirements

### Validated

- ✓ Slash command system (29 commands) — existing
- ✓ Subagent system (11 agents) — existing
- ✓ Workflow orchestration (13 workflows) — existing
- ✓ Template system (22 templates) — existing
- ✓ Project lifecycle (new-project → plan → execute → verify → complete) — existing
- ✓ Per-project config (.planning/config.json) — existing
- ✓ Git integration (atomic commits) — existing
- ✓ Multi-runtime support (Claude Code + OpenCode) — existing
- ✓ npm distribution and update system — existing
- ✓ Session hooks (update check, statusline) — existing
- ✓ Cross-platform support (Mac, Windows, Linux) — existing

### Active

- [ ] Installer `--obsidian` flag for opt-in Obsidian setup
- [ ] `/gsd:obsidian-setup` command — enable Obsidian for current project's `.planning/` directory
- [ ] `/gsd:obsidian-dashboard` command — generate/update Dataview-powered project dashboards
- [ ] `/gsd:obsidian-sync` command — force-refresh dashboard data
- [ ] Enhanced GSD output — add `[[wikilinks]]`, YAML frontmatter, and tags to all GSD-generated markdown files
- [ ] Modified templates — update all 22+ templates to emit Obsidian-aware markdown (frontmatter, wikilinks between documents)
- [ ] Dataview dashboard templates — phase progress, requirement traceability, TODO tracking, recent activity
- [ ] Shell Commands plugin integration — pre-configured shell command definitions for common GSD workflows
- [ ] Kanban board setup — markdown-backed Kanban boards for phase/task management using obsidian-kanban plugin
- [ ] CLI-driven Obsidian plugin installation — automate setup of Dataview, Templater, Kanban, Shell Commands plugins via file system
- [ ] Per-project `.obsidian/` configuration — workspace settings, plugin configs, CSS snippets for GSD styling
- [ ] Control panel note — `_GSD-Control-Panel.md` with command shortcuts and current status
- [ ] Obsidian-aware hooks — update dashboards after GSD commands execute

### Out of Scope

- Hub vault (multi-project overview) — deferred to v2, per-project is the core value for v1
- Custom Obsidian plugin — deferred; using hybrid approach (Shell Commands + Kanban plugins) first, pivot to custom plugin if complexity threshold reached
- Mobile-friendly views — desktop-first, Obsidian mobile lacks Node.js for shell commands
- Canvas generation (`/gsd:obsidian-canvas`) — deferred to v2, dashboards cover v1 needs
- Mermaid diagram auto-generation — nice-to-have, not v1
- VS Code + Foam support — Obsidian-first, evaluate alternatives later
- Daily note integration — deferred to v2
- OAuth/authentication — not applicable
- Real-time sync — file-system-based, Obsidian watches files natively

## Context

- This is a fork of [glittercowboy/get-shit-done](https://github.com/glittercowboy/get-shit-done) — changes must be cleanly additive to avoid merge conflicts with upstream
- The upstream repo has zero runtime dependencies and uses pure JavaScript + Markdown
- GSD's architecture is "prompt-as-code" — markdown files are simultaneously docs and executable prompts for Claude
- New commands follow the pattern: `commands/gsd/command-name.md` with YAML frontmatter
- New agents follow the pattern: `agents/gsd-agent-name.md` with frontmatter
- Templates live in `get-shit-done/templates/` and are referenced by agents at generation time
- The installer (`bin/install.js`) handles file copying with path replacement at install time
- Obsidian community plugins can be pre-installed by placing files in `.obsidian/plugins/{plugin-name}/` — no API calls needed
- Wikilinks (`[[filename]]`) render as plain text in non-Obsidian viewers — always-on approach chosen over config-controlled
- User is new to Obsidian (has it installed but hasn't used it) — setup must be turnkey
- Shell Commands plugin ([Taitava/obsidian-shellcommands](https://github.com/Taitava/obsidian-shellcommands)) supports event triggers, URI links, and dynamic variables
- Kanban plugin ([mgmeyers/obsidian-kanban](https://github.com/mgmeyers/obsidian-kanban)) creates markdown-backed boards
- Obsidian desktop runs on Electron/Node.js — `child_process` is available for custom plugins

## Constraints

- **Upstream mergeability**: New files only where possible; minimal modifications to existing GSD files — must be able to pull upstream changes cleanly
- **Zero new runtime dependencies**: Follow GSD's zero-dependency philosophy for the npm package
- **Cross-platform**: Symlinks must work on Windows (or use alternatives like file copying); path handling must be OS-agnostic
- **Obsidian is optional**: Non-Obsidian users must be completely unaffected — all Obsidian features gated behind `--obsidian` flag and config
- **Community plugins only**: No proprietary or paid Obsidian plugins required
- **Desktop-only for shell commands**: Shell Commands plugin requires desktop Obsidian (Electron/Node.js)
- **Plugin licensing**: All referenced Obsidian plugins are open source (MIT/GPL)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Per-project vaults first, Hub vault later | Core value is making individual project structure visible; multi-project aggregation is secondary | — Pending |
| Hybrid execution (Shell Commands + Kanban) over custom plugin | Lower effort for v1; pivot to custom plugin when integration points are well-understood | — Pending |
| Always-on wikilinks (not config-controlled) | Wikilinks are harmless in non-Obsidian viewers; config-controlled adds complexity for no user value | — Pending |
| Cleanly additive changes to avoid merge conflicts | Fork intended for upstream contribution after testing | — Pending |
| CLI-driven plugin setup | User is new to Obsidian; manual plugin installation would be a friction point | — Pending |

---
*Last updated: 2026-01-28 after initialization*
