# Domain Pitfalls

**Domain:** Obsidian Integration for CLI Tool (GSD meta-prompting framework)
**Researched:** 2026-01-28
**Overall Confidence:** HIGH (multiple sources verified across official docs, plugin repos, and community reports)

---

## Critical Pitfalls

Mistakes that cause rewrites, data loss, or broken user experiences.

---

### Pitfall 1: Community Plugin First-Open Trust Gate

**What goes wrong:** You pre-install plugin files into `.obsidian/plugins/` and list them in `.obsidian/community-plugins.json`, but when the user opens the vault for the first time, Obsidian shows a security dialog asking them to either "Trust author and enable plugins" or "Browse vault in restricted mode." If the user clicks the wrong button (restricted mode), all plugins silently fail. There is no obvious indication why dashboards and Kanban boards are broken -- the user just sees raw markdown instead of rendered views.

**Why it happens:** Obsidian defaults to Restricted Mode for new vaults. Even if plugin files exist on disk and `community-plugins.json` is populated, Obsidian will not execute any community plugin code until the user explicitly disables Restricted Mode. The naming has also changed from "Safe Mode" to "Restricted Mode," so older documentation references are confusing.

**Consequences:**
- User opens vault, sees raw Dataview queries as plaintext instead of tables
- Kanban boards show as bullet lists
- Templater syntax renders as literal `<% %>` text
- User assumes the setup is broken and files a bug

**Prevention:**
- The `/gsd:obsidian-setup` command MUST generate a `_Getting-Started.md` file that is the first thing the user sees, with explicit step-by-step instructions including screenshots of the trust dialog
- Include a clear callout block: "When you first open this vault, Obsidian will ask about community plugins. Click 'Trust author and enable plugins' to activate dashboards."
- Consider generating a `_SETUP-REQUIRED.md` at the vault root with a filename that sorts first alphabetically, drawing attention
- After setup, validate by checking if `.obsidian/community-plugins.json` exists and contains expected plugin IDs

**Detection:** User reports "Dataview queries showing as code blocks" or "Kanban board looks like a bullet list."

**Phase mapping:** Phase 1 (initial vault setup) -- this is the very first thing the user encounters.

**Confidence:** HIGH -- verified via [Obsidian Help: Community Plugins](https://help.obsidian.md/community-plugins) and [Obsidian Forum discussion on Restricted Mode](https://forum.obsidian.md/t/how-to-turn-on-safe-mode/92343).

---

### Pitfall 2: Symlinks on Windows -- The Admin Privilege Trap

**What goes wrong:** The design calls for symlinking global templates from `~/.claude/gsd/obsidian/templates/` into each project's `.planning/.obsidian/`. On Windows, creating symbolic links requires either Administrator privileges or Developer Mode enabled. Most users have neither. The `mklink` command and Node.js `fs.symlink()` will fail silently or throw `EPERM` errors.

**Why it happens:** Windows historically restricts symlink creation to administrators as a security measure. Windows 10+ added Developer Mode as an alternative, and Windows 11 relaxed restrictions further, but many users (especially corporate environments) do not have Developer Mode enabled.

**Consequences:**
- Installation fails on Windows with cryptic `EPERM: operation not permitted` error
- If error is silently caught, templates are missing and Templater commands fail
- Junction points (an alternative) only work for directories on the same volume
- Cross-drive junctions fail with `EXDEV: cross-device link not permitted`

**Prevention:**
- DO NOT use symlinks as the primary mechanism. Use file copying as the default on all platforms
- Implement a fallback chain: (1) try symlink, (2) try junction (Windows), (3) fall back to file copy
- Better yet: always copy files, and provide a `/gsd:obsidian-sync` command to update templates from global source when needed
- If symlinks are used, detect Windows + check for Developer Mode before attempting, and provide a clear error message with instructions to enable Developer Mode
- Node.js `fs.symlink()` on Windows requires the `'junction'` type for directories to avoid needing admin privileges -- junctions do NOT require admin/Developer Mode

**Detection:** `EPERM` or `ENOENT` errors during installation on Windows.

**Phase mapping:** Phase 1 (installer modifications) -- must be decided before any file linking code is written.

**Confidence:** HIGH -- verified via [Windows symlink documentation](https://www.howtogeek.com/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/), [Node.js fs.symlink docs](https://nodejs.org/api/fs.html), and [Obsidian Help: Symbolic links and junctions](https://help.obsidian.md/Symbolic+links+and+junctions).

---

### Pitfall 3: Obsidian Officially Warns Against Symlinks in Vaults

**What goes wrong:** Even if you successfully create symlinks, Obsidian's official documentation explicitly warns: "Using symlinks and junctions in your vault risks losing or corrupting data, or crashing Obsidian." Symlink targets must be fully disjoint from the vault root. Symlinks under `.obsidian/` specifically have "a high chance of corrupting your settings."

**Why it happens:** Obsidian's file watcher can enter infinite loops with symlink loops, cross-device file moves fail (`EXDEV` error), and Obsidian Sync does not follow symlinks (it syncs the link path, not the target).

**Consequences:**
- Potential vault corruption
- `.obsidian/` settings corruption if config files are symlinked
- Obsidian file explorer cannot move files across symlink boundaries
- Git does not follow symlinks by default -- `git add` stores the link path, not the target content

**Prevention:**
- Use file copying instead of symlinks for ALL `.obsidian/` contents
- If linking is desired for templates (outside `.obsidian/`), use junction points on Windows (less risky than symlinks) and document the limitations
- NEVER symlink anything under `.obsidian/` -- Obsidian explicitly warns against this
- For the "update templates globally" use case, implement a sync command that copies files rather than relying on filesystem links

**Detection:** Obsidian crashes on vault open, or settings mysteriously reset.

**Phase mapping:** Phase 1 (architecture decision) -- this fundamentally shapes the file management strategy.

**Confidence:** HIGH -- verified via [Obsidian Help: Symbolic links and junctions](https://help.obsidian.md/Symbolic+links+and+junctions).

---

### Pitfall 4: Race Conditions When CLI Writes Files While Obsidian Is Open

**What goes wrong:** GSD's CLI (running in Claude Code) writes/modifies markdown files in `.planning/` while Obsidian has the vault open. Obsidian's file watcher detects changes but has known limitations: changes in subdirectories may not be detected immediately (historically the watcher only covered the root directory), and if Obsidian has the same file open in the editor, the editor content may not refresh until the file is closed and reopened.

**Why it happens:** Obsidian's file watcher has platform-dependent behavior. Node.js `fs.writeFile()` is not safe for concurrent access. If both Obsidian and the CLI write to the same file simultaneously, data corruption occurs. Obsidian caches file metadata internally (`metadataCache`) and may serve stale data to plugins like Dataview.

**Consequences:**
- File content lost (last writer wins)
- Dataview queries show stale data until Obsidian's cache refreshes
- User edits in Obsidian overwritten by CLI output
- Kanban board state corrupted if modified externally while open

**Prevention:**
- GSD should write to NEW files rather than modifying files the user might have open (e.g., append timestamped entries rather than rewriting dashboard files)
- For files that must be regenerated (dashboards), use a clear naming convention and document that these are "generated files -- do not edit in Obsidian"
- Add a brief delay or use `fs.writeFileSync()` with proper error handling to serialize writes
- Consider writing a temporary file and atomically renaming it (`fs.rename`) to minimize the window for corruption
- For Dataview queries, they read from Obsidian's metadata cache -- after external file changes, there may be a delay of 1-2 seconds before queries reflect updates
- Document to users: "After running GSD commands, Obsidian dashboards may take a moment to refresh"

**Detection:** Dashboard shows old phase status after running `/gsd:execute-phase`, or file content appears garbled.

**Phase mapping:** Phase 2 (dashboard generation) and Phase 3 (hooks integration) -- any phase that writes files while the vault is potentially open.

**Confidence:** MEDIUM-HIGH -- verified via [Obsidian Forum: Monitoring for External Changes](https://forum.obsidian.md/t/monitoring-for-external-changes/51660), [Obsidian Forum: File Watcher scope](https://forum.obsidian.md/t/expand-the-file-watcher-capability-to-the-whole-vault-instead-of-just-the-root/174), and [Node.js fs documentation](https://nodejs.org/api/fs.html).

---

### Pitfall 5: Kanban Board Markdown Structure Is Fragile

**What goes wrong:** The Obsidian Kanban plugin uses a specific markdown structure: YAML frontmatter with `kanban-plugin: basic`, headers (`##`) for columns, and checkbox list items (`- [ ]`) for cards. If an external tool (GSD CLI) modifies this markdown in any way that deviates from the expected structure -- adds extra headers, changes indentation, inserts non-list content between cards -- the Kanban view breaks with "I don't know how to interpret this line" errors.

**Why it happens:** The Kanban plugin has a strict markdown parser that expects a specific format. Items added in markdown mode (even within Obsidian itself) sometimes do not appear in Kanban view. The plugin is also looking for new maintainers, meaning bugs are unlikely to be fixed quickly.

**Consequences:**
- Board renders as an error page instead of columns
- Cards added by CLI never appear in Kanban view
- Switching from Kanban to Markdown view is one-way (cannot switch back without closing and reopening)
- Nested tasks/subtasks not preserved correctly

**Prevention:**
- If GSD generates Kanban boards, it MUST match the exact format the plugin expects -- test thoroughly with sample boards
- GSD should ONLY create the initial Kanban board file; subsequent updates should modify specific card items without touching the overall structure
- Consider using Kanban boards as READ-ONLY visualizations that are fully regenerated by GSD, not edited by the user in Kanban view
- Alternatively, skip Kanban plugin entirely for v1 and use Dataview TABLE queries for task status instead (more robust to external modification)
- If using Kanban, document it as "view-only from Obsidian; GSD manages the board content"

**Detection:** Kanban board shows error overlay or cards are missing after CLI update.

**Phase mapping:** Phase 2 (Kanban integration decision) -- decide early whether Kanban is worth the fragility.

**Confidence:** HIGH -- verified via [Kanban plugin GitHub issues](https://github.com/mgmeyers/obsidian-kanban/issues/226), [Kanban frontmatter gotchas](https://publish.obsidian.md/kanban/FAQs/Frontmatter+limitations+&+gotchas), and [Obsidian Forum Kanban showcase thread](https://forum.obsidian.md/t/kanban-plugin/17082).

---

### Pitfall 6: Wikilink Filename Collisions in GSD's File Structure

**What goes wrong:** GSD creates files with common names across different phase directories: `PLAN.md`, `SUMMARY.md`, `VERIFICATION.md`, `CONTEXT.md` appear per-phase (e.g., `phase-1-PLAN.md`, `phase-2-PLAN.md`). If wikilinks use bare filenames like `[[PLAN]]`, Obsidian resolves to the FIRST match found (shortest path / root-level), not the contextually correct one. This means links between phase documents may point to the wrong phase's files.

**Why it happens:** Obsidian's wikilink resolution uses a "shortest unique path" algorithm. Given `[[SUMMARY]]` with files `phase-1-SUMMARY.md` and `phase-2-SUMMARY.md`, Obsidian cannot disambiguate and picks one (typically the first alphabetically or by creation date). The resolution is NOT relative to the linking file's location.

**Consequences:**
- Phase 2's context document links to Phase 1's plan
- Graph view shows incorrect connections between documents
- Backlinks panel shows misleading relationships
- User clicks a link and lands on the wrong document

**Prevention:**
- GSD already prefixes phase files with the phase identifier (e.g., `phase-1-PLAN.md`), which helps -- ensure ALL generated filenames are globally unique within the vault
- When generating wikilinks, always use the full filename: `[[phase-1-PLAN]]` not `[[PLAN]]`
- Avoid generic filenames like `README.md`, `TODO.md`, or `INDEX.md` that might collide with user-created files
- For the `_Dashboard.md` and `_GSD-Control-Panel.md` files, the underscore prefix helps uniqueness but verify no collisions exist
- Consider using Obsidian's "Shortest path when possible" link setting and document the expected configuration

**Detection:** Graph view shows unexpected connections, or clicking a wikilink navigates to the wrong file.

**Phase mapping:** Phase 1 (template design) -- naming conventions must be established before any templates are created.

**Confidence:** HIGH -- verified via [Obsidian Forum: Disambiguating files with same name](https://forum.obsidian.md/t/disambiguiting-mutiple-files-with-the-same-name/32110) and [Obsidian Wikilink resolution rules](https://gist.github.com/dhpwd/9bb86c53b69cb63e09ccca42e3bf924c).

---

## Moderate Pitfalls

Mistakes that cause delays, user confusion, or technical debt.

---

### Pitfall 7: YAML Frontmatter Parsing Fragility

**What goes wrong:** GSD generates markdown files with YAML frontmatter. Several YAML patterns cause Obsidian parsing failures: (1) colons in unquoted values (`title: Phase 1: Setup` breaks), (2) `#` characters in tag values, (3) nested YAML structures that Dataview can query but Kanban cannot, (4) date values that conflict with Obsidian's Properties UI.

**Why it happens:** Obsidian uses its own YAML parser that is stricter than the YAML spec in some areas and looser in others. The Properties UI (introduced in Obsidian 1.4) enforces type validation -- a field typed as "Date" rejects Templater syntax like `<% tp.date.now() %>`. External tools parsing the same frontmatter (Dataview, Kanban, Templater) each have different YAML interpretation behaviors.

**Consequences:**
- Frontmatter silently fails to parse; fields are missing from Dataview queries
- Properties UI shows "invalid" warnings
- Colons in titles cause preview rendering issues
- Tags with `#` prefix in YAML are doubled in display (`##tag`)

**Prevention:**
- Always double-quote YAML string values that contain special characters: `title: "Phase 1: Foundation"`
- Use bare tag names in YAML (without `#`): `tags: [gsd, phase-1]` not `tags: [#gsd, #phase-1]`
- Keep frontmatter flat (no nested objects) for maximum plugin compatibility
- Use ISO 8601 date format for date fields: `date: 2026-01-28`
- Test all generated frontmatter against Dataview queries AND Obsidian's Properties panel
- Define a strict frontmatter schema in GSD's template system and validate before writing

**Detection:** Dataview query returns empty results despite files having frontmatter, or Properties panel shows warnings.

**Phase mapping:** Phase 1 (template enhancement) -- frontmatter format must be defined before any templates are modified.

**Confidence:** HIGH -- verified via [Obsidian Forum: YAML frontmatter status](https://forum.obsidian.md/t/current-status-for-parsing-working-with-yaml-frontmatter/70290) and [Medium article on YAML in Obsidian](https://amyjuanli.medium.com/use-yaml-front-matter-correctly-in-obsidian-550e4fa46a4a).

---

### Pitfall 8: Dataview Performance with Dashboard-Heavy Vaults

**What goes wrong:** The project design calls for multiple Dataview-powered dashboards showing phase status, TODO lists, requirement traceability, and activity timelines. Each Dataview query on a page re-executes when the page loads. A dashboard with 5+ queries creates noticeable loading lag, and with large projects (many phases, many files), load times can reach 10-30 seconds.

**Why it happens:** Dataview maintains an in-memory cache of all vault metadata, but query rendering (DOM creation) is the bottleneck. Every Dataview code block on a page creates a separate render pass. DataviewJS scripts that run on every keystroke or file change compound the problem. The plugin has been described as "getting sluggish with large vaults" by its own community.

**Consequences:**
- Dashboard page takes multiple seconds to render
- Typing in a file with inline Dataview queries causes input lag
- Checking a task checkbox freezes Obsidian for several seconds
- Mobile Obsidian becomes unusable with multiple queries

**Prevention:**
- Limit each dashboard to 3-5 Dataview queries maximum
- Always scope queries with `FROM` clauses targeting specific folders: `FROM ".planning"` rather than scanning the entire vault
- Use Dataview TABLE over LIST for better rendering performance
- Avoid inline Dataview queries (`= this.field`) in frequently edited files
- Consider pre-generating static markdown tables via CLI and reserving Dataview for the main dashboard only
- Add a note to dashboards: "If this page loads slowly, close it and run `/gsd:obsidian-dashboard` to regenerate a static version"
- Monitor for Obsidian Bases (built-in, faster alternative) reaching stable status

**Detection:** Dashboard page loading takes > 2 seconds, or typing lag appears when dashboard is open.

**Phase mapping:** Phase 2 (dashboard creation) -- query design is central to the dashboard experience.

**Confidence:** HIGH -- verified via [Obsidian Forum: Dataview slow performance](https://forum.obsidian.md/t/dataview-very-slow-performance/52592), [GitHub: Dataview query too slow](https://github.com/blacksmithgu/obsidian-dataview/discussions/2151), and [Obsidian Forum: slow file loads with Dataview](https://forum.obsidian.md/t/slow-file-loads-need-help-with-more-efficient-dataview-queries/87264).

---

### Pitfall 9: Shell Commands Plugin Security and Cross-Platform Gaps

**What goes wrong:** The Shell Commands plugin is proposed for triggering GSD commands from within Obsidian. However: (1) the plugin warns users to "only use commands that you know and trust," and pre-configuring shell commands in a vault that users download feels like a security antipattern; (2) commands differ between Windows (`cmd.exe` / PowerShell) and Unix shells (`bash`/`zsh`); (3) variable escaping is "experimental" and may have security issues; (4) the plugin does not work in Flatpak-installed Obsidian on Linux.

**Why it happens:** The Shell Commands plugin inherits Obsidian's full system access. There is no sandboxing. Pre-configuring commands that run `npx` or `node` scripts expands the attack surface. Command chaining uses `&&` on Unix but `&` on Windows CMD. Path variables use different formats across platforms.

**Consequences:**
- Users alarmed by security warnings when running pre-configured commands
- Commands that work on Mac/Linux fail on Windows (different shell syntax)
- Flatpak Linux users get silent failures
- If a malicious actor modifies the command definitions in `.obsidian/plugins/obsidian-shellcommands/data.json`, arbitrary code execution is possible

**Prevention:**
- DO NOT pre-configure shell commands with arbitrary system calls in distributed vault configs
- Instead, provide a DOCUMENTED setup guide where users add their own shell commands with the exact paths for their system
- If pre-configuring, use platform-detection and provide separate command definitions for Windows/Mac/Linux
- For Windows, always use PowerShell (`pwsh`) syntax rather than CMD, as it is more consistent with Unix patterns
- Consider making Shell Commands integration optional and documenting it as an "advanced" feature
- The safer alternative: use Obsidian URI protocol (`obsidian://`) to trigger actions, avoiding shell execution entirely

**Detection:** User reports "command not found" or "permission denied" when triggering GSD from Obsidian.

**Phase mapping:** Phase 3 (command integration) -- this is a later-phase feature that should not block core functionality.

**Confidence:** HIGH -- verified via [Shell Commands GitHub repo](https://github.com/Taitava/obsidian-shellcommands), [Shell Commands documentation](https://publish.obsidian.md/shellcommands/Index), and [Obsidian security model discussion](https://blog.willchatham.com/2025/07/20/obsidian-md-and-plugin-security/).

---

### Pitfall 10: Modifying `.obsidian/` Directory Externally Corrupts Settings

**What goes wrong:** GSD's installer or setup command writes configuration files into `.obsidian/` (plugin configs, workspace settings, app settings). If Obsidian is running at the time, it may overwrite the external changes on next save. If the JSON format is slightly wrong, Obsidian ignores the file and uses defaults, losing all customization.

**Why it happens:** Obsidian writes to `.obsidian/*.json` files frequently -- `workspace.json` is updated on every tab change, window resize, or pane layout modification. The debounce for workspace writes is approximately 1 second. If GSD writes to any `.obsidian/` file while Obsidian is open, Obsidian's next save cycle can overwrite the changes.

**Consequences:**
- Plugin configurations silently reset to defaults
- Workspace layout reverts to Obsidian's default
- Custom hotkeys disappear
- Theme/appearance settings lost

**Prevention:**
- ALWAYS generate `.obsidian/` configuration BEFORE the user opens the vault in Obsidian for the first time
- The `/gsd:obsidian-setup` command should check if Obsidian has the vault open and warn the user to close it first
- Never modify `workspace.json` or `workspace-mobile.json` -- these are Obsidian's transient UI state and change constantly
- Use valid JSON (validate with `JSON.parse()` before writing) -- a single syntax error causes Obsidian to silently ignore the entire file
- For plugin `data.json` files, match the exact schema the plugin expects -- inspect a working vault's plugin config as a reference
- After writing configs, include a "Please restart Obsidian" instruction

**Detection:** Settings appear to revert after closing and reopening Obsidian, or plugins behave as if unconfigured.

**Phase mapping:** Phase 1 (vault setup) -- `.obsidian/` configuration is written during initial setup.

**Confidence:** HIGH -- verified via [Obsidian Forum: JSON conflicts in .obsidian](https://forum.obsidian.md/t/i-have-a-lot-of-json-conflict-files-on-my-obsidian-folder/66795), [Obsidian Forum: workspace.json purpose](https://forum.obsidian.md/t/what-does-workspace-json-do/68392), and [Obsidian Forum: workspace debounce bug](https://forum.obsidian.md/t/workspace-config-stops-being-saved-due-to-a-timing-issue-in-debounce/95407).

---

### Pitfall 11: Git + `.obsidian/` -- The Commit/Ignore Dilemma

**What goes wrong:** GSD uses git for atomic commits. The `.planning/.obsidian/` directory contains both "should commit" files (plugin configs, appearance) and "must not commit" files (`workspace.json`, cache). If `.obsidian/` is fully committed, every time the user opens Obsidian, `workspace.json` changes and creates noisy git diffs. If `.obsidian/` is fully ignored, plugin configurations and settings are lost between clones.

**Why it happens:** Obsidian stores transient UI state (open tabs, pane layout, scroll positions) in `workspace.json`, which changes on every interaction. Plugin settings (`data.json`) are stable but may contain local paths. Cache files are volatile. There is no built-in mechanism to separate "shareable" from "local" settings.

**Consequences:**
- Noisy git status with workspace.json changes on every commit
- Lost settings when cloning repo (if .obsidian is gitignored)
- Merge conflicts on workspace.json between team members
- Accidentally committing local file paths in plugin configs

**Prevention:**
- Generate a `.planning/.gitignore` that uses the selective approach:
  ```gitignore
  # Obsidian - ignore volatile files
  .obsidian/workspace.json
  .obsidian/workspace-mobile.json
  .obsidian/cache/
  .obsidian/.obsidian-git/

  # Track these (stable configuration)
  # .obsidian/app.json
  # .obsidian/appearance.json
  # .obsidian/community-plugins.json
  # .obsidian/core-plugins.json
  # .obsidian/graph.json
  # .obsidian/plugins/*/data.json
  ```
- Include this `.gitignore` as part of `/gsd:obsidian-setup` output
- Document what each `.obsidian/` file does so users can make informed decisions
- Review plugin `data.json` files for local paths before committing

**Detection:** `git status` always shows uncommitted changes in `.obsidian/workspace.json`.

**Phase mapping:** Phase 1 (vault setup) -- .gitignore must be in place from the first commit.

**Confidence:** HIGH -- verified via [Obsidian Forum: gitignore best practices](https://forum.obsidian.md/t/what-should-i-gitignore-for-my-vaults-github-repository/101077), [Obsidian Git Quick Setup Guide](https://rob.cogit8.org/posts/2025-03-25-obsidian-git-quick-setup-for-developers/), and [GitHub gitignore PR for Obsidian](https://github.com/github/gitignore/pull/4370).

---

### Pitfall 12: Templater Folder Path Must Be Relative, Not Absolute

**What goes wrong:** GSD may configure Templater's template folder setting to an absolute system path (e.g., `C:\Users\Dad\.claude\gsd\obsidian\templates\` or `~/.claude/gsd/obsidian/templates/`). Templater requires a path RELATIVE to the vault root. Using an absolute path causes "Failed to list templates. Directory not found" errors.

**Why it happens:** Templater's settings expect a vault-relative path (e.g., `templates/` meaning `<vault-root>/templates/`). This is not well-documented and is a common source of bug reports, especially on Windows where absolute paths look plausible in settings fields.

**Consequences:**
- "Failed to list templates, No Template Folder Configured" errors
- Templates cannot be inserted via Templater commands
- Folder templates feature completely broken

**Prevention:**
- Templates used by Templater MUST live inside the vault (`.planning/`) not in an external global directory
- Copy template files into `.planning/templates/` (or similar vault-internal path) during setup
- Set Templater's template folder path to the vault-relative path: `templates/`
- Never use absolute paths in any Obsidian plugin configuration
- If using the Templater "Folder Templates" feature, test that folder assignments survive vault close/reopen

**Detection:** Templater commands show "No template folder configured" error.

**Phase mapping:** Phase 1 (template system design) -- template storage location must be decided early.

**Confidence:** HIGH -- verified via [Templater GitHub Issue #1373](https://github.com/SilentVoid13/Templater/issues/1373) and [Obsidian Forum: Templater folder templates not working](https://forum.obsidian.md/t/templater-folder-templates-not-working/75411).

---

### Pitfall 13: Windows Path Separator and Spaces Issues

**What goes wrong:** Windows uses backslashes (`\`) in paths while Obsidian internally and most plugins expect forward slashes (`/`). Paths with spaces (e.g., `C:\Users\Dad\My Projects\`) cause failures in Shell Commands plugin, Templater system commands, and any plugin that shells out to external tools. Non-ASCII characters in paths (e.g., accented characters in usernames) cause encoding issues.

**Why it happens:** Obsidian runs on Electron (Node.js + Chromium). Node.js normalizes some paths but not all. Plugins that construct shell commands by concatenating path strings without proper quoting break on spaces. The Shell Commands plugin explicitly warns that variable escaping "is still experimental." Windows file paths have additional illegal characters (`* " \ / < > : | ?`) that restrict file naming.

**Consequences:**
- Shell commands fail with "file not found" errors
- Templater system commands fail on paths with spaces
- Image links with spaces in folder names break markdown rendering
- Non-ASCII usernames in home directory path cause vault loading failures

**Prevention:**
- Always use `path.join()` and `path.normalize()` in Node.js code (the installer already does this)
- In generated shell commands, always wrap path variables in double quotes: `"{{vault_path}}"`
- Recommend vault locations without spaces: `C:\Obsidian\` or `~/obsidian/` rather than `~/My Documents/Obsidian/`
- Test all generated paths on Windows specifically (the user is on Windows)
- For file names generated by GSD, never use characters from the Windows-illegal set
- Use `path.posix.join()` when generating vault-relative paths for Obsidian config files

**Detection:** "File not found" or "Cannot resolve path" errors that only occur on Windows.

**Phase mapping:** Phase 1 (cross-platform foundation) -- path handling is foundational to everything.

**Confidence:** HIGH -- verified via [Obsidian MCP plugin Windows path bug](https://github.com/StevenStavrakis/obsidian-mcp/issues/10), [Obsidian Forum: paths with spaces](https://forum.obsidian.md/t/paths-with-space-break-the-markdown-parser/51967), and [Obsidian Forum: illegal characters](https://forum.obsidian.md/t/handle-filename-casing-illegal-characters-consistently-across-os-es/22543).

---

## Minor Pitfalls

Mistakes that cause annoyance or minor confusion but are fixable.

---

### Pitfall 14: Templater Conflicts with Core Templates Plugin

**What goes wrong:** Obsidian has a built-in "Templates" core plugin AND the community "Templater" plugin. If both are enabled, they conflict -- hotkeys may trigger the wrong plugin, template insertion behaves unpredictably, and the core plugin's template folder setting can override Templater's.

**Prevention:**
- In `/gsd:obsidian-setup`, configure `.obsidian/core-plugins.json` to disable the core "templates" plugin
- Alternatively, in the Getting Started guide, instruct users to disable the core Templates plugin
- Use only Templater for all template functionality

**Phase mapping:** Phase 1 (plugin configuration).

**Confidence:** HIGH -- documented in [Templater usage guides](https://forum.obsidian.md/t/problems-getting-templater-plugin-working/22437).

---

### Pitfall 15: Kanban Plugin Looking for New Maintainer

**What goes wrong:** The original Kanban plugin developer (mgmeyers) is stepping back from active development. Bugs are accumulating. The plugin has known issues with Tasks plugin date format incompatibility and view-switching problems. Relying heavily on an unmaintained plugin is a risk.

**Prevention:**
- Evaluate the [Kanban Plus fork](https://github.com/ameernuri/obsidian-kanban-plus) which is actively maintained and backward-compatible
- Consider the [Bases Kanban plugin](https://forum.obsidian.md/t/bases-kanban-plugin/109179) as a forward-looking alternative (uses Obsidian's built-in Bases feature)
- Keep Kanban integration loosely coupled so it can be swapped out if the plugin dies
- For v1, Dataview tables may be a safer choice for task/phase visualization

**Phase mapping:** Phase 2 (plugin selection decision).

**Confidence:** HIGH -- stated on [Kanban plugin GitHub README](https://github.com/mgmeyers/obsidian-kanban).

---

### Pitfall 16: Plugin Version Compatibility Drift

**What goes wrong:** Pre-installed plugin files (main.js, manifest.json) become outdated as both Obsidian and plugins update. If GSD ships plugin files with a specific version, users on newer Obsidian versions may get compatibility warnings or broken functionality. The `minAppVersion` field in manifest.json controls this.

**Prevention:**
- DO NOT bundle plugin binary files (main.js) in GSD's distribution
- Instead, provide a plugin list and instructions/automation for users to install current versions from the Obsidian community registry
- If pre-installing, fetch the latest release from GitHub at install time rather than bundling static files
- Document minimum Obsidian version requirements for the integration
- Test against the latest stable Obsidian release before each GSD release

**Phase mapping:** Phase 1 (plugin installation strategy).

**Confidence:** HIGH -- verified via [Obsidian Developer Docs: Versions](https://docs.obsidian.md/Reference/Versions) and [Obsidian Developer Docs: Manifest](https://docs.obsidian.md/Reference/Manifest).

---

### Pitfall 17: Dataview Plugin Maintenance Uncertainty

**What goes wrong:** Dataview, while extremely popular, has also seen discussions about its future. The developer (blacksmithgu) has been working on Datacore (the successor), and Obsidian is building its own "Bases" feature. Betting the entire dashboard system on Dataview carries long-term risk.

**Prevention:**
- Use simple Dataview DQL queries (not DataviewJS) for maximum forward compatibility -- DQL syntax is more likely to be supported by successors
- Design dashboards so they degrade gracefully to readable markdown if Dataview is not installed
- Include static fallback content above or below Dataview blocks
- Monitor Obsidian Bases development -- it may replace Dataview for simpler queries

**Phase mapping:** Phase 2 (dashboard design) -- affects long-term architecture but not initial implementation.

**Confidence:** MEDIUM -- based on [Obsidian Rocks: Dataview vs Datacore vs Bases](https://obsidian.rocks/dataview-vs-datacore-vs-obsidian-bases/) community discussion; no official deprecation announced.

---

### Pitfall 18: Upstream Merge Conflicts from Template Modifications

**What goes wrong:** The project requires modifying GSD's existing 22+ templates to add YAML frontmatter, wikilinks, and tags. Since this is a fork intended for upstream contribution, every modified template creates a potential merge conflict when upstream updates those same templates.

**Prevention:**
- Prefer ADDING Obsidian-specific content rather than modifying existing template content
- Use a wrapper/overlay approach: keep original templates intact and have the Obsidian layer add frontmatter/wikilinks as a post-processing step
- If templates must be modified, make changes at the TOP (frontmatter) and BOTTOM (wikilinks section) of files, minimizing mid-file changes that conflict
- Keep a clear separation: new files in `obsidian/` directories, minimal changes to existing files
- Consider a build-time template transformation rather than maintaining two copies

**Phase mapping:** Phase 1 (architecture) -- this is a core architectural decision about how Obsidian enhancements are layered onto GSD.

**Confidence:** HIGH -- this is a git workflow best practice, not an Obsidian-specific finding.

---

## Phase-Specific Warning Summary

| Phase Topic | Likely Pitfall(s) | Severity | Mitigation |
|---|---|---|---|
| Installer (`--obsidian` flag) | #2 (symlinks), #13 (Windows paths), #16 (plugin versions) | Critical | Use file copying, not symlinks; test on Windows; fetch plugins at install time |
| Vault setup (`/gsd:obsidian-setup`) | #1 (trust gate), #10 (external .obsidian/ modification), #11 (gitignore), #14 (core plugin conflict) | Critical | Generate getting-started guide; setup before first open; include .gitignore |
| Template system | #6 (naming collisions), #7 (YAML), #12 (Templater paths), #18 (upstream merges) | Moderate | Unique filenames; strict YAML schema; vault-relative paths; additive-only changes |
| Dashboards (Dataview) | #4 (race conditions), #8 (performance), #17 (Dataview future) | Moderate | Scope queries; limit per page; include static fallbacks |
| Kanban integration | #5 (fragile format), #15 (unmaintained plugin) | Moderate | Consider Dataview tables instead; if Kanban, treat as read-only |
| Shell Commands | #9 (security/cross-platform) | Moderate | Document-only approach; user configures own commands; defer to later phase |
| Hooks integration | #4 (race conditions), #10 (concurrent modification) | Moderate | Atomic writes; write new files not modify open ones |

---

## Sources

### Official Documentation
- [Obsidian Help: Symbolic links and junctions](https://help.obsidian.md/Symbolic+links+and+junctions)
- [Obsidian Help: Community Plugins](https://help.obsidian.md/community-plugins)
- [Obsidian Help: Plugin Security](https://help.obsidian.md/plugin-security)
- [Obsidian Developer Docs: Manifest](https://docs.obsidian.md/Reference/Manifest)
- [Obsidian Developer Docs: Versions](https://docs.obsidian.md/Reference/Versions)
- [Node.js fs API Documentation](https://nodejs.org/api/fs.html)

### Plugin Repositories and Documentation
- [Shell Commands Plugin (Taitava)](https://github.com/Taitava/obsidian-shellcommands)
- [Shell Commands Documentation](https://publish.obsidian.md/shellcommands/Index)
- [Kanban Plugin (mgmeyers)](https://github.com/mgmeyers/obsidian-kanban)
- [Kanban Frontmatter Limitations](https://publish.obsidian.md/kanban/FAQs/Frontmatter+limitations+&+gotchas)
- [Templater Plugin (SilentVoid13)](https://github.com/SilentVoid13/Templater)
- [Dataview Plugin (blacksmithgu)](https://github.com/blacksmithgu/obsidian-dataview)

### Community Discussions
- [Obsidian Forum: gitignore for vaults](https://forum.obsidian.md/t/what-should-i-gitignore-for-my-vaults-github-repository/101077)
- [Obsidian Forum: Dataview slow performance](https://forum.obsidian.md/t/dataview-very-slow-performance/52592)
- [Obsidian Forum: Disambiguating same-name files](https://forum.obsidian.md/t/disambiguiting-mutiple-files-with-the-same-name/32110)
- [Obsidian Forum: YAML frontmatter status](https://forum.obsidian.md/t/current-status-for-parsing-working-with-yaml-frontmatter/70290)
- [Obsidian Forum: Monitoring external changes](https://forum.obsidian.md/t/monitoring-for-external-changes/51660)
- [Obsidian Forum: File watcher scope](https://forum.obsidian.md/t/expand-the-file-watcher-capability-to-the-whole-vault-instead-of-just-the-root/174)
- [Obsidian Forum: JSON conflicts in .obsidian](https://forum.obsidian.md/t/i-have-a-lot-of-json-conflict-files-on-my-obsidian-folder/66795)
- [Obsidian Git Quick Setup Guide](https://rob.cogit8.org/posts/2025-03-25-obsidian-git-quick-setup-for-developers/)
- [Obsidian Security Blog Post (Will Chatham)](https://blog.willchatham.com/2025/07/20/obsidian-md-and-plugin-security/)
- [Dataview vs Datacore vs Bases comparison](https://obsidian.rocks/dataview-vs-datacore-vs-obsidian-bases/)
- [Windows Symlinks Guide (How-To Geek)](https://www.howtogeek.com/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/)
- [Windows Hardlinks/Symlinks/Junctions Guide (hy2k.dev)](https://hy2k.dev/en/blog/2025/11-23-windows-hardlink-symlink-junction/)
