# External Integrations

**Analysis Date:** 2026-01-28

## APIs & External Services

**Claude Code CLI (Primary Host):**
- The entire GSD system runs inside Claude Code as slash commands and agents
- SDK/Client: Claude Code's built-in tool system (Read, Write, Edit, Bash, Glob, Grep, Task, AskUserQuestion, TodoWrite)
- Auth: Anthropic API key (managed by Claude Code, not GSD)
- Integration points:
  - `commands/gsd/*.md` - Slash commands loaded by Claude Code from `~/.claude/commands/gsd/`
  - `agents/gsd-*.md` - Subagent definitions loaded from `~/.claude/agents/`
  - `settings.json` - Claude Code settings for hooks and statusline
  - `Task()` API - Spawns subagents with `subagent_type`, `model`, `prompt` parameters
  - `AskUserQuestion()` - Interactive prompts with headers, options, multiSelect
  - `TodoWrite` - Task tracking integration

**OpenCode CLI (Alternative Host):**
- Open source alternative runtime for GSD commands
- SDK/Client: OpenCode's skill/command system (mirrors Claude Code tools with different names)
- Auth: Configured per-model in OpenCode (supports free models)
- Integration points:
  - `command/gsd-*.md` - Flat command structure (vs Claude Code's nested `commands/gsd/`)
  - Tool name mapping handled by installer: `AskUserQuestion` -> `question`, `SlashCommand` -> `skill`, `TodoWrite` -> `todowrite`
  - `opencode.json` - Permissions configuration for GSD doc access
  - Command invocation: `/gsd-help` (vs Claude Code's `/gsd:help`)

**npm Registry:**
- Used for: Package distribution, version checking
- SDK/Client: npm CLI (system dependency)
- Auth: npm auth token (for publishing only, not user-facing)
- Integration points:
  - `npm publish` - Distributes the package as `get-shit-done-cc`
  - `npm view get-shit-done-cc version` - Checks for updates in `hooks/gsd-check-update.js`
  - `npx get-shit-done-cc` - Installation entry point

**GitHub:**
- Used for: Source hosting, issue tracking, community, funding
- Repository: `https://github.com/glittercowboy/get-shit-done`
- Integration points:
  - `.github/FUNDING.yml` - GitHub Sponsors for `glittercowboy`
  - `.github/pull_request_template.md` - PR template
  - CHANGELOG.md referenced in update flow
  - Discord community link: `https://discord.gg/5JJgD5svVS`

## Data Storage

**Databases:**
- None - GSD stores all state as flat files in `.planning/` directory

**File Storage (Local Filesystem):**
- `.planning/` directory is the primary data store for all project state:
  - `PROJECT.md` - Project context and vision
  - `REQUIREMENTS.md` - Scoped requirements with REQ-IDs
  - `ROADMAP.md` - Phase structure with completion tracking
  - `STATE.md` - Current position, decisions, blockers, session continuity
  - `config.json` - Workflow preferences
  - `research/` - Domain research output (STACK.md, FEATURES.md, ARCHITECTURE.md, PITFALLS.md, SUMMARY.md)
  - `codebase/` - Codebase analysis (7 structured documents)
  - `phases/XX-name/` - Phase-specific plans, summaries, verifications
  - `quick/` - Quick task plans and summaries
  - `debug/` - Debug session state
  - `todos/` - Captured ideas for later work

**Caching:**
- `~/.claude/cache/gsd-update-check.json` - Update check result cache
  - Fields: `update_available`, `installed`, `latest`, `checked` (epoch timestamp)
  - Written by background process spawned from `gsd-check-update.js`

## Authentication & Identity

**Auth Provider:**
- Not applicable - GSD has no authentication system
- All authentication is delegated to the host runtime (Claude Code / OpenCode)
- Claude Code handles Anthropic API authentication
- OpenCode handles its own model authentication

## Monitoring & Observability

**Error Tracking:**
- None - No error tracking service
- Hooks use silent failure pattern (`try/catch` with empty catch blocks in `gsd-statusline.js`)

**Logs:**
- No logging framework
- Console output during installation (`bin/install.js`)
- Status line output via `gsd-statusline.js` (reads stdin JSON from Claude Code, writes formatted stdout)
- Git commit history serves as the primary audit trail for all GSD operations

**Status Line:**
- `hooks/gsd-statusline.js` - Custom Claude Code status bar
- Displays: model name, current task (from todos), directory, context window usage (color-coded progress bar)
- Shows update indicator when new version available
- Configured in `settings.json` as `statusLine.command`

## CI/CD & Deployment

**Hosting:**
- npm registry (`npmjs.com`) - Package distribution
- GitHub - Source code hosting

**CI Pipeline:**
- No CI pipeline configured (GitHub Actions workflow was removed in commit `339e911`)
- No automated testing in CI
- Manual release process: `npm version` -> `git tag` -> `npm publish`
- `CONTRIBUTING.md` references "Must pass CI" as a rule but no CI exists currently

**Release Process:**
- Manual: Maintainer runs `npm version [patch|minor|major]`
- `prepublishOnly` script runs `build:hooks` (copies hook files to `hooks/dist/`)
- `npm publish` distributes to npm registry
- Git tags for stable milestones (semver)
- Pre-release tags supported for experimental features (`v1.X.0-alpha.1`)

## Environment Configuration

**Required env vars:**
- None required for end users
- GSD operates entirely through file system and Claude Code/OpenCode tool APIs

**Optional env vars (installer):**
- `CLAUDE_CONFIG_DIR` - Custom Claude Code config directory path
- `OPENCODE_CONFIG_DIR` - Custom OpenCode config directory path
- `OPENCODE_CONFIG` - OpenCode config file path
- `XDG_CONFIG_HOME` - XDG base directory override

**Secrets location:**
- No secrets managed by GSD
- API keys for Claude/OpenCode managed by their respective CLIs
- npm token for publishing (maintainer-only, standard npm auth)

## Webhooks & Callbacks

**Incoming:**
- None - GSD has no server component

**Outgoing:**
- None - GSD makes no HTTP requests
- Update check uses npm CLI (`npm view`), not direct HTTP

## Claude Model Integration

**Model Selection System:**
- GSD uses Claude's multi-model architecture via the `Task()` API's `model` parameter
- Model profiles defined in `get-shit-done/references/model-profiles.md`
- Three profiles control which Claude model each agent uses:

| Agent | quality | balanced | budget |
|-------|---------|----------|--------|
| gsd-planner | opus | opus | sonnet |
| gsd-roadmapper | opus | sonnet | sonnet |
| gsd-executor | opus | sonnet | sonnet |
| gsd-phase-researcher | opus | sonnet | haiku |
| gsd-project-researcher | opus | sonnet | haiku |
| gsd-research-synthesizer | sonnet | sonnet | haiku |
| gsd-debugger | opus | sonnet | sonnet |
| gsd-codebase-mapper | sonnet | haiku | haiku |
| gsd-verifier | sonnet | sonnet | haiku |
| gsd-plan-checker | sonnet | sonnet | haiku |
| gsd-integration-checker | sonnet | sonnet | haiku |

- Profile set in `.planning/config.json` (`model_profile` field)
- Switchable via `/gsd:set-profile <profile>` or `/gsd:settings`

## Git Integration

**Git as State Backend:**
- Git is a first-class integration, not just version control
- Every GSD task produces atomic commits with conventional commit format
- Commit format: `{type}({phase}-{plan}): {description}`
- Git history serves as primary context source for future Claude sessions
- `git init` automatically run during `/gsd:new-project` if no repo exists
- Git operations guarded by `commit_docs` config setting

**Git Hook System:**
- `SessionStart` hook: Runs `gsd-check-update.js` at Claude Code session start
- Hook registration: Written to `~/.claude/settings.json` during installation
- Orphaned hook cleanup: Installer removes hooks from previous versions (`gsd-notify.sh`, `gsd-intel-*.js`)

## Potential Future Integrations (Detected in Codebase)

**Obsidian (Planned):**
- `obsidian-integration-prompt.md` exists at project root (untracked)
- Describes planned Obsidian vault integration for visualizing GSD project state
- Not yet implemented - exists as a planning document only

**Context7 (Referenced):**
- Referenced in research agent prompts for version verification
- "Verify with Context7/official docs, not training data"
- Used as a knowledge source during research phases, not a direct integration

---

*Integration audit: 2026-01-28*
