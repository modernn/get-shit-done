# Technology Stack

**Analysis Date:** 2026-01-28

## Languages

**Primary:**
- JavaScript (Node.js CommonJS) - All runtime code: installer, hooks, build scripts
- Markdown - All commands, agents, workflows, templates, and reference documentation (~95% of the codebase by file count)

**Secondary:**
- YAML - Frontmatter in Markdown files for command/agent metadata
- JSON - Configuration files (`package.json`, `config.json`, `settings.json`)
- XML - Embedded in Markdown for plan task structure (`<task>`, `<action>`, `<verify>`)
- Bash - Inline shell commands within Markdown process steps

## Runtime

**Environment:**
- Node.js >= 16.7.0 (specified in `package.json` engines field)
- Runs inside Claude Code or OpenCode as a slash command / skill system
- No standalone server process — this is a meta-prompting framework, not an application

**Package Manager:**
- npm
- Lockfile: `package-lock.json` present (488 lines, minimal dependency tree)

## Frameworks

**Core:**
- Claude Code Slash Command System - Commands defined as Markdown files in `commands/gsd/` with YAML frontmatter (`name`, `description`, `allowed-tools`)
- Claude Code Agent System - Subagents defined as Markdown files in `agents/` with frontmatter (`tools`, `color`)
- Claude Code Task API - `Task()` calls spawn subagents with `subagent_type`, `model`, and `prompt` parameters
- OpenCode Compatibility Layer - Installer converts Claude Code format to OpenCode format (flat command structure, tool name mapping, frontmatter conversion)

**Testing:**
- No test framework configured in the repository
- No test files exist
- `npm test` referenced in `CONTRIBUTING.md` but no test script defined in `package.json`

**Build/Dev:**
- esbuild ^0.24.0 (devDependency) - Listed but the build script (`scripts/build-hooks.js`) does simple file copying, not bundling
- `npm run build:hooks` - Copies hook files from `hooks/` to `hooks/dist/` for distribution
- `npm run prepublishOnly` - Runs `build:hooks` before `npm publish`

## Key Dependencies

**Critical:**
- None at runtime (`"dependencies": {}` in `package.json`)
- The entire system is zero-dependency at runtime — uses only Node.js built-in modules (`fs`, `path`, `os`, `readline`, `child_process`)

**Dev Dependencies:**
- esbuild ^0.24.0 - Available for bundling but currently unused (hooks are copied, not bundled)

**Implicit Dependencies (not in package.json):**
- Claude Code CLI (`claude`) - The host environment that loads and executes GSD commands
- OpenCode CLI - Alternative host environment
- Git - Required for all project operations (atomic commits, state tracking)
- npm CLI - Used for update checking (`npm view get-shit-done-cc version`)

## Configuration

**Environment Variables (optional, used by installer):**
- `CLAUDE_CONFIG_DIR` - Override Claude Code config directory (default: `~/.claude`)
- `OPENCODE_CONFIG_DIR` - Override OpenCode config directory
- `OPENCODE_CONFIG` - OpenCode config file path (directory derived from this)
- `XDG_CONFIG_HOME` - XDG base directory for OpenCode (default: `~/.config`)

**Per-Project Configuration:**
- `.planning/config.json` - GSD workflow settings created by `/gsd:new-project`
  - `mode`: `"yolo"` | `"interactive"` - Auto-approve vs confirm at each step
  - `depth`: `"quick"` | `"standard"` | `"comprehensive"` - Planning thoroughness
  - `parallelization`: `true` | `false` - Run independent plans simultaneously
  - `commit_docs`: `true` | `false` - Track `.planning/` in git
  - `model_profile`: `"quality"` | `"balanced"` | `"budget"` - Claude model selection per agent
  - `workflow.research`: `true` | `false` - Spawn researcher before planning
  - `workflow.plan_check`: `true` | `false` - Verify plans before execution
  - `workflow.verifier`: `true` | `false` - Verify work after execution

**Host Configuration (written by installer):**
- `~/.claude/settings.json` - Claude Code settings
  - `hooks.SessionStart` - Registers `gsd-check-update.js` hook
  - `statusLine` - Registers `gsd-statusline.js` for status bar display
- `~/.config/opencode/opencode.json` - OpenCode permissions for GSD doc access

**Build Configuration:**
- No `tsconfig.json` (pure JavaScript, no TypeScript)
- No `.eslintrc` or linting configuration
- No `.prettierrc` or formatting configuration

## Platform Requirements

**Development:**
- Node.js >= 16.7.0
- Git
- npm (for publishing)
- Cross-platform: Mac, Windows, Linux (installer handles path normalization)

**Production (User Installation):**
- Node.js >= 16.7.0 (for `npx`)
- Claude Code CLI or OpenCode CLI as the host runtime
- Git (required for GSD project operations)
- Installed via: `npx get-shit-done-cc` (interactive) or with flags (`--claude --global`)

## Distribution

**npm Package:**
- Package name: `get-shit-done-cc`
- Current version: 1.9.13
- Binary: `get-shit-done-cc` (maps to `bin/install.js`)
- Published files: `bin/`, `commands/`, `get-shit-done/`, `agents/`, `hooks/dist/`, `scripts/`
- License: MIT

**Installation Modes:**
- Global: Files copied to `~/.claude/` or `~/.config/opencode/`
- Local: Files copied to `./.claude/` or `./.opencode/` in current project
- Supports both Claude Code and OpenCode runtimes (or both simultaneously)

**Update Mechanism:**
- `gsd-check-update.js` hook runs at session start, spawns background process
- Checks `npm view get-shit-done-cc version` against installed `VERSION` file
- Caches result in `~/.claude/cache/gsd-update-check.json`
- Status line shows update indicator when new version available
- `/gsd:update` command handles the full update flow with changelog display

---

*Stack analysis: 2026-01-28*
