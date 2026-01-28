# Architecture

**Analysis Date:** 2026-01-28

## Pattern Overview

**Overall:** Meta-prompting orchestration system — a "prompt-as-code" architecture where Markdown files serve as both specification and executable prompt for Claude AI agents.

**Key Characteristics:**
- **Prompt-as-code:** Every `.md` file is simultaneously documentation AND an executable prompt consumed by Claude
- **Thin orchestrator / fat subagent:** Commands are thin entry points that spawn specialized subagents via `Task()` calls; orchestrators never do heavy lifting
- **Progressive disclosure:** Information flows through 4 layers: Command -> Workflow -> Template -> Reference
- **Context engineering:** System manages Claude's context window budget deliberately (15% orchestrator, 100% fresh per subagent)
- **File-based state:** All state persists as Markdown files in `.planning/` — no database, no runtime state
- **Multi-runtime:** Supports both Claude Code and OpenCode via install-time path replacement

## Layers

**Slash Commands (`commands/gsd/*.md`):**
- Purpose: User-facing entry points invoked as `/gsd:command-name`
- Location: `commands/gsd/`
- Contains: YAML frontmatter (name, description, allowed-tools) + thin process logic that delegates to workflows
- Depends on: Workflows, Templates, References (via `@` lazy-load references)
- Used by: Users directly in Claude Code / OpenCode interface
- File count: 29 command files

**Workflows (`get-shit-done/workflows/*.md`):**
- Purpose: Detailed multi-step process logic consumed by commands and agents
- Location: `get-shit-done/workflows/`
- Contains: Step-by-step execution processes with bash snippets, agent spawning patterns, routing logic
- Depends on: Templates, References
- Used by: Commands (via `@` references in `<execution_context>`)
- File count: 13 workflow files

**Agents (`agents/gsd-*.md`):**
- Purpose: Specialized subagent definitions spawned via `Task()` calls
- Location: `agents/`
- Contains: Role definitions, execution flows, quality gates, output specifications
- Depends on: Workflows, Templates, References (read at spawn time)
- Used by: Commands/workflows that spawn them via `Task(subagent_type="gsd-*")`
- File count: 11 agent definitions

**Templates (`get-shit-done/templates/*.md`):**
- Purpose: Structural blueprints for generated artifacts (PLAN.md, SUMMARY.md, STATE.md, etc.)
- Location: `get-shit-done/templates/`
- Contains: Placeholder-driven templates with `[Placeholder]` and `{variable}` conventions
- Depends on: Nothing
- Used by: Agents when generating output files
- File count: 22 template files (including `codebase/` and `research-project/` subdirectories)

**References (`get-shit-done/references/*.md`):**
- Purpose: Deep-dive documentation on specific concepts (git, TDD, checkpoints, model profiles, etc.)
- Location: `get-shit-done/references/`
- Contains: Detailed guidelines, patterns, and decision rationale
- Depends on: Nothing
- Used by: Commands, workflows, and agents via `@` references
- File count: 9 reference files

**Hooks (`hooks/*.js`):**
- Purpose: Claude Code session hooks for statusline and update checking
- Location: `hooks/`
- Contains: Node.js scripts that run at session start or as statusline commands
- Depends on: Claude Code session data (stdin JSON), npm registry
- Used by: Claude Code settings.json hook configuration

**Installer (`bin/install.js`):**
- Purpose: Entry point for `npx get-shit-done-cc` — installs GSD into Claude Code or OpenCode config directories
- Location: `bin/install.js`
- Contains: Interactive/non-interactive installer, path replacement, frontmatter conversion for OpenCode compatibility
- Depends on: All content directories (commands, agents, get-shit-done, hooks)
- Used by: npm/npx

**Build Scripts (`scripts/build-hooks.js`):**
- Purpose: Copy hooks to `hooks/dist/` for npm distribution
- Location: `scripts/build-hooks.js`
- Contains: Simple file copy logic
- Depends on: `hooks/*.js` source files
- Used by: `npm run build:hooks` / `prepublishOnly`

## Data Flow

**Project Lifecycle Flow:**

1. `/gsd:new-project` → Questions user → spawns `gsd-project-researcher` (4x parallel) → spawns `gsd-research-synthesizer` → spawns `gsd-roadmapper` → writes `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `config.json`
2. `/gsd:discuss-phase N` → Adaptive questioning → writes `{phase}-CONTEXT.md`
3. `/gsd:plan-phase N` → spawns `gsd-phase-researcher` → spawns `gsd-planner` → spawns `gsd-plan-checker` (verify loop, max 3 iterations) → writes `{phase}-RESEARCH.md`, `{phase}-{N}-PLAN.md` files
4. `/gsd:execute-phase N` → Groups plans into waves → spawns `gsd-executor` per plan (parallel per wave) → spawns `gsd-verifier` → writes `{phase}-{N}-SUMMARY.md`, `{phase}-VERIFICATION.md`
5. `/gsd:verify-work N` → Walks user through UAT → spawns `gsd-debugger` for failures → writes `{phase}-UAT.md`, fix plans if needed
6. `/gsd:complete-milestone` → Archives milestone → resets for next cycle

**Subagent Spawning Pattern:**

All orchestrators follow the same pattern:
1. Read context files into variables (content must be inlined, `@` does not work across `Task()` boundaries)
2. Build prompt string with inlined context
3. Spawn via `Task(prompt=..., subagent_type="gsd-*", model="{resolved_model}", description="...")`
4. Parse structured return value (`## PLANNING COMPLETE`, `## ISSUES FOUND`, etc.)
5. Route based on return status

**Model Resolution Flow:**

1. Read `model_profile` from `.planning/config.json` (default: `balanced`)
2. Look up agent name in profile table (defined in `get-shit-done/references/model-profiles.md`)
3. Pass resolved model name (`opus`, `sonnet`, `haiku`) to `Task()` call

**State Management:**
- `STATE.md` — Living memory: current position, decisions, blockers, session continuity (kept under 100 lines)
- `ROADMAP.md` — Phase structure with status tracking (Pending/In progress/Complete)
- `REQUIREMENTS.md` — Requirement traceability with REQ-IDs and completion status
- `PROJECT.md` — Full project context, key decisions table
- `config.json` — Workflow preferences (mode, depth, model profile, agent toggles)

**Install-Time Path Resolution:**

1. Installer reads source files from npm package
2. Replaces `~/.claude/` paths with actual target directory (`pathPrefix`)
3. For OpenCode: converts frontmatter (`allowed-tools` -> `tools`), flattens command structure, replaces tool names
4. Writes transformed files to target directory

## Key Abstractions

**Plan as Prompt:**
- Purpose: PLAN.md files are executable prompts, not specifications to be interpreted
- Examples: `{phase_dir}/{phase}-01-PLAN.md`, `{phase_dir}/{phase}-02-PLAN.md`
- Pattern: YAML frontmatter (wave, depends_on, autonomous) + XML task blocks (`<task type="auto">`)

**Wave-Based Execution:**
- Purpose: Enable parallel execution of independent plans within a phase
- Examples: Wave 1 runs plans 01+02 in parallel, Wave 2 runs plan 03 after wave 1 completes
- Pattern: Plans declare `wave: N` in frontmatter; orchestrator groups and spawns per wave

**Goal-Backward Verification:**
- Purpose: Verify phase GOALS were achieved, not just that tasks completed
- Examples: `gsd-verifier` agent, `{phase}-VERIFICATION.md`
- Pattern: Start from what must be TRUE -> what must EXIST -> what must be WIRED -> verify each level against codebase

**Checkpoint Protocol:**
- Purpose: Formalize human interaction points in otherwise autonomous execution
- Examples: `<task type="checkpoint:human-verify">`, `<task type="checkpoint:decision">`
- Pattern: Claude automates everything possible, checkpoints only for human judgment (visual checks, UX evaluation)

**Context Budget Management:**
- Purpose: Prevent quality degradation from context window overload
- Pattern: 0-30% peak quality, 30-50% good, 50-70% degrading, 70%+ poor; split plans at >3 tasks; use subagents for heavy work

## Entry Points

**User-Facing Entry (npm/npx):**
- Location: `bin/install.js`
- Triggers: `npx get-shit-done-cc`
- Responsibilities: Interactive installer — prompts for runtime (Claude/OpenCode), location (global/local), copies files with path replacement, configures hooks and statusline in `settings.json`

**Slash Commands (all in `commands/gsd/`):**
- Location: `commands/gsd/*.md` (29 files)
- Triggers: User types `/gsd:command-name` in Claude Code
- Responsibilities: Parse arguments, validate state, spawn subagents, route results, present output

**Session Hooks:**
- Location: `hooks/gsd-check-update.js`, `hooks/gsd-statusline.js`
- Triggers: Claude Code session start (update check), statusline refresh (statusline)
- Responsibilities: Background version check against npm registry; display model/task/context usage in statusline

## Error Handling

**Strategy:** Structured return values with explicit status routing

**Patterns:**
- Agents return structured headers: `## PLANNING COMPLETE`, `## ISSUES FOUND`, `## RESEARCH BLOCKED`, `## CHECKPOINT REACHED`
- Orchestrators parse return headers and route to appropriate handling (continue, present to user, retry, abort)
- Max iteration limits on verification loops (3 iterations for plan-checker)
- Deviation rules during execution: auto-fix bugs/blockers/security, ask user only for architectural changes
- Graceful degradation: if `STATE.md` missing, offer reconstruction; if config missing, use defaults

## Cross-Cutting Concerns

**Logging:** No structured logging framework. Agent output is conversational text returned through `Task()` calls. Git commit messages serve as the execution log.

**Validation:** Each command validates prerequisites (`.planning/` exists, ROADMAP.md exists, phase number valid). Validation is embedded in process steps, not abstracted into a shared module.

**Authentication:** Not applicable — system operates within Claude Code's execution context with user's local filesystem permissions.

**Configuration:** `.planning/config.json` stores all settings. Read via bash `grep` patterns (no JSON parser). Defaults embedded in each command/workflow that reads config.

**Git Integration:** Atomic commits per task during execution. Format: `{type}({phase}-{plan}): {description}`. Files staged individually (never `git add .`). Controlled by `commit_docs` config setting.

---

*Architecture analysis: 2026-01-28*
