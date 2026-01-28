# Codebase Structure

**Analysis Date:** 2026-01-28

## Directory Layout

```
get-shit-done/
├── agents/                         # Subagent definitions (gsd-*.md)
│   ├── gsd-codebase-mapper.md      # Codebase analysis agent
│   ├── gsd-debugger.md             # Debugging agent
│   ├── gsd-executor.md             # Plan execution agent
│   ├── gsd-integration-checker.md  # Integration verification agent
│   ├── gsd-phase-researcher.md     # Phase-specific research agent
│   ├── gsd-plan-checker.md         # Plan verification agent
│   ├── gsd-planner.md              # Plan creation agent
│   ├── gsd-project-researcher.md   # Project-level research agent
│   ├── gsd-research-synthesizer.md # Research synthesis agent
│   ├── gsd-roadmapper.md           # Roadmap creation agent
│   └── gsd-verifier.md             # Phase goal verification agent
├── assets/                         # Static assets (logos, terminal SVG)
│   ├── gsd-logo-2000.png
│   ├── gsd-logo-2000.svg
│   └── terminal.svg
├── bin/                            # npm bin entry point
│   └── install.js                  # Interactive installer (main executable)
├── commands/                       # Slash commands for Claude Code
│   └── gsd/                        # All /gsd:* commands (29 files)
│       ├── add-phase.md
│       ├── add-todo.md
│       ├── audit-milestone.md
│       ├── check-todos.md
│       ├── complete-milestone.md
│       ├── debug.md
│       ├── discuss-phase.md
│       ├── execute-phase.md
│       ├── help.md
│       ├── insert-phase.md
│       ├── join-discord.md
│       ├── list-phase-assumptions.md
│       ├── map-codebase.md
│       ├── new-milestone.md
│       ├── new-project.md
│       ├── pause-work.md
│       ├── plan-milestone-gaps.md
│       ├── plan-phase.md
│       ├── progress.md
│       ├── quick.md
│       ├── remove-phase.md
│       ├── research-phase.md
│       ├── resume-work.md
│       ├── set-profile.md
│       ├── settings.md
│       ├── update.md
│       └── verify-work.md
├── get-shit-done/                  # Core system (skill library)
│   ├── references/                 # Deep-dive concept docs (9 files)
│   │   ├── checkpoints.md          # Checkpoint protocol specification
│   │   ├── continuation-format.md  # Session continuation format
│   │   ├── git-integration.md      # Git commit conventions
│   │   ├── model-profiles.md       # Agent model selection profiles
│   │   ├── planning-config.md      # Config schema and behavior
│   │   ├── questioning.md          # Deep questioning techniques
│   │   ├── tdd.md                  # TDD plan pattern
│   │   ├── ui-brand.md             # Visual output patterns (banners, boxes)
│   │   └── verification-patterns.md # Verification methodology
│   ├── templates/                  # Output templates (22 files)
│   │   ├── codebase/               # Codebase mapping templates (7 files)
│   │   │   ├── architecture.md
│   │   │   ├── concerns.md
│   │   │   ├── conventions.md
│   │   │   ├── integrations.md
│   │   │   ├── stack.md
│   │   │   ├── structure.md
│   │   │   └── testing.md
│   │   ├── research-project/       # Project research templates (5 files)
│   │   │   ├── ARCHITECTURE.md
│   │   │   ├── FEATURES.md
│   │   │   ├── PITFALLS.md
│   │   │   ├── STACK.md
│   │   │   └── SUMMARY.md
│   │   ├── config.json             # Default config template
│   │   ├── context.md              # Phase context template
│   │   ├── continue-here.md        # Session handoff template
│   │   ├── DEBUG.md                # Debug session template
│   │   ├── debug-subagent-prompt.md # Debug agent prompt template
│   │   ├── discovery.md            # Discovery output template
│   │   ├── milestone.md            # Milestone entry template
│   │   ├── milestone-archive.md    # Milestone archive template
│   │   ├── phase-prompt.md         # Phase prompt/plan template
│   │   ├── planner-subagent-prompt.md # Planner prompt template
│   │   ├── project.md              # PROJECT.md template
│   │   ├── requirements.md         # REQUIREMENTS.md template
│   │   ├── research.md             # Phase research template
│   │   ├── roadmap.md              # ROADMAP.md template
│   │   ├── state.md                # STATE.md template
│   │   ├── summary.md              # SUMMARY.md template
│   │   ├── UAT.md                  # User acceptance test template
│   │   ├── user-setup.md           # User setup template
│   │   └── verification-report.md  # Verification report template
│   └── workflows/                  # Multi-step process logic (13 files)
│       ├── complete-milestone.md   # Milestone completion workflow
│       ├── diagnose-issues.md      # Issue diagnosis workflow
│       ├── discovery-phase.md      # Discovery execution workflow
│       ├── discuss-phase.md        # Phase discussion workflow
│       ├── execute-phase.md        # Phase execution orchestration
│       ├── execute-plan.md         # Single plan execution (57KB, largest file)
│       ├── list-phase-assumptions.md # Phase assumptions listing
│       ├── map-codebase.md         # Codebase mapping orchestration
│       ├── resume-project.md       # Project resumption workflow
│       ├── transition.md           # Phase transition workflow
│       ├── verify-phase.md         # Phase verification workflow
│       └── verify-work.md          # User acceptance testing workflow
├── hooks/                          # Claude Code session hooks
│   ├── gsd-check-update.js         # Background npm version check
│   ├── gsd-statusline.js           # Statusline: model/task/context usage
│   └── dist/                       # Built hooks (gitignored, npm-published)
├── scripts/                        # Build scripts
│   └── build-hooks.js              # Copy hooks to dist/
├── .github/                        # GitHub configuration
│   ├── FUNDING.yml
│   └── pull_request_template.md
├── .gitignore
├── CHANGELOG.md                    # Release changelog (47KB)
├── CONTRIBUTING.md                 # Contribution guidelines
├── GSD-STYLE.md                    # Internal style guide for GSD development
├── LICENSE                         # MIT License
├── MAINTAINERS.md                  # Maintainer guidelines
├── package.json                    # npm package manifest
├── package-lock.json
└── README.md                       # User-facing documentation
```

## Directory Purposes

**`agents/`:**
- Purpose: Subagent role definitions — each file defines a specialized Claude agent
- Contains: Markdown files with YAML frontmatter (name, description, tools, color) + XML-structured role/process definitions
- Key files: `gsd-executor.md` (plan execution), `gsd-planner.md` (plan creation), `gsd-verifier.md` (goal verification)
- Naming: `gsd-{role}.md` — all prefixed with `gsd-` to distinguish from user agents

**`commands/gsd/`:**
- Purpose: User-invokable slash commands — thin wrappers that delegate to workflows
- Contains: Markdown files with YAML frontmatter (name, description, argument-hint, allowed-tools) + process steps
- Key files: `new-project.md` (30KB, full init flow), `execute-phase.md` (13KB, wave execution), `plan-phase.md` (15KB, planning orchestration)
- Naming: `{verb}-{noun}.md` in kebab-case, invoked as `/gsd:{verb}-{noun}`

**`get-shit-done/`:**
- Purpose: Core system library — the "skill" that commands and agents reference
- Contains: Three subdirectories: references, templates, workflows
- This is the shared knowledge base; commands are thin, this is where the logic lives

**`get-shit-done/references/`:**
- Purpose: Deep-dive documentation on specific concepts and patterns
- Contains: Detailed specifications wrapped in semantic XML tags
- Key files: `checkpoints.md` (40KB, full checkpoint protocol), `verification-patterns.md` (17KB), `git-integration.md` (7KB)
- Naming: `{concept}.md` in kebab-case

**`get-shit-done/templates/`:**
- Purpose: Structural blueprints for all generated artifacts
- Contains: Templates with placeholder conventions (`[Placeholder]`, `{variable}`)
- Key files: `phase-prompt.md` (17KB, PLAN.md template), `state.md` (5KB, STATE.md template), `summary.md` (8KB)
- Subdirs: `codebase/` (7 mapping templates), `research-project/` (5 research templates)

**`get-shit-done/workflows/`:**
- Purpose: Detailed multi-step execution processes — the "how" behind each command
- Contains: Step-by-step processes with bash snippets, agent spawning patterns, routing logic
- Key files: `execute-plan.md` (58KB, comprehensive plan execution), `execute-phase.md` (17KB), `verify-work.md` (16KB)
- Naming: `{action-noun}.md` in kebab-case

**`hooks/`:**
- Purpose: Node.js scripts that integrate with Claude Code's hook system
- Contains: Pure Node.js scripts (no external dependencies) that read stdin JSON from Claude Code
- Key files: `gsd-statusline.js` (context usage bar), `gsd-check-update.js` (npm version checker)
- Build: `scripts/build-hooks.js` copies to `hooks/dist/` for npm distribution

**`bin/`:**
- Purpose: npm binary entry point
- Contains: `install.js` — the interactive installer (1293 lines)
- Key features: Runtime detection (Claude/OpenCode), path replacement, frontmatter conversion, settings.json configuration

**`assets/`:**
- Purpose: Static visual assets for README and branding
- Contains: Logo PNG/SVG, terminal animation SVG
- Not used by runtime system

## Key File Locations

**Entry Points:**
- `bin/install.js`: npm/npx entry point — the installer
- `commands/gsd/new-project.md`: Project initialization (the starting command)
- `commands/gsd/progress.md`: Status check and routing

**Configuration:**
- `get-shit-done/templates/config.json`: Default configuration template
- `get-shit-done/references/model-profiles.md`: Agent model selection table
- `get-shit-done/references/planning-config.md`: Config schema documentation
- `package.json`: npm package manifest (version, bin, files)

**Core Logic (largest/most important files):**
- `get-shit-done/workflows/execute-plan.md`: Complete plan execution flow (57KB — largest file in codebase)
- `commands/gsd/new-project.md`: Full project initialization flow (30KB)
- `commands/gsd/new-milestone.md`: Milestone creation flow (22KB)
- `get-shit-done/references/checkpoints.md`: Checkpoint protocol specification (40KB)
- `get-shit-done/workflows/complete-milestone.md`: Milestone completion and archival (19KB)
- `agents/gsd-planner.md`: Plan creation agent definition
- `agents/gsd-executor.md`: Plan execution agent definition

**Generated Artifacts (written to user's project `.planning/`):**
- `.planning/PROJECT.md`: Project context and vision
- `.planning/REQUIREMENTS.md`: Scoped requirements with REQ-IDs
- `.planning/ROADMAP.md`: Phase structure with status
- `.planning/STATE.md`: Living memory (current position, decisions, blockers)
- `.planning/config.json`: User workflow preferences
- `.planning/research/`: Domain research outputs (STACK, FEATURES, ARCHITECTURE, PITFALLS, SUMMARY)
- `.planning/phases/{NN}-{name}/`: Per-phase artifacts (CONTEXT, RESEARCH, PLANs, SUMMARYs, VERIFICATION, UAT)
- `.planning/codebase/`: Codebase analysis documents (7 files)
- `.planning/quick/{NNN}-{slug}/`: Quick task artifacts (PLAN, SUMMARY)
- `.planning/debug/`: Debug session state files
- `.planning/todos/`: Captured todo items

## Naming Conventions

**Files:**
- Commands: `{verb}-{noun}.md` in kebab-case (e.g., `execute-phase.md`, `new-project.md`)
- Agents: `gsd-{role}.md` in kebab-case (e.g., `gsd-executor.md`, `gsd-planner.md`)
- Workflows: `{action-noun}.md` in kebab-case (e.g., `execute-plan.md`, `verify-work.md`)
- References: `{concept}.md` in kebab-case (e.g., `model-profiles.md`, `git-integration.md`)
- Templates: `{artifact-type}.md` in kebab-case (e.g., `phase-prompt.md`, `state.md`)
- Generated artifacts: UPPERCASE.md (e.g., `PROJECT.md`, `ROADMAP.md`, `STATE.md`)
- Generated plans: `{phase}-{plan}-PLAN.md` (e.g., `01-01-PLAN.md`)
- Hooks: `gsd-{function}.js` (e.g., `gsd-statusline.js`)

**Directories:**
- Phase directories: `{NN}-{phase-name}` zero-padded (e.g., `01-setup`, `08-auth`)
- Quick task directories: `{NNN}-{slug}` three-digit (e.g., `001-add-dark-mode`)
- System directories: kebab-case (e.g., `get-shit-done`, `research-project`)

**Internal Conventions (within files):**
- XML tag names: kebab-case (e.g., `<execution_context>`, `<how-to-verify>`)
- Step `name` attributes: snake_case (e.g., `name="load_project_state"`)
- Bash variables: SCREAMING_SNAKE_CASE (e.g., `PHASE_ARG`, `MODEL_PROFILE`)
- Slash command names: `gsd:{kebab-case}` (e.g., `gsd:execute-phase`)
- Requirement IDs: `{CATEGORY}-{NN}` (e.g., `AUTH-01`, `CONTENT-02`)

## Where to Add New Code

**New Slash Command:**
- Create: `commands/gsd/{verb}-{noun}.md`
- Include YAML frontmatter: `name`, `description`, `argument-hint`, `allowed-tools`
- Delegate heavy logic to a workflow file
- Add to help command: update `commands/gsd/help.md` command table
- Register in installer: `bin/install.js` copies `commands/gsd/` automatically

**New Agent:**
- Create: `agents/gsd-{role}.md`
- Include YAML frontmatter: `name`, `description`, `tools`, `color`
- Define `<role>`, `<execution_flow>` or process steps
- Add model profile entry: update `get-shit-done/references/model-profiles.md` table
- Spawned via `Task(subagent_type="gsd-{role}")` from orchestrator commands/workflows

**New Workflow:**
- Create: `get-shit-done/workflows/{action-noun}.md`
- No YAML frontmatter — use XML semantic containers (`<purpose>`, `<process>`, `<step>`)
- Reference from command via `@~/.claude/get-shit-done/workflows/{name}.md`

**New Template:**
- Create: `get-shit-done/templates/{artifact-type}.md`
- Use placeholder conventions: `[Placeholder]` for user-filled, `{variable}` for system-filled
- Reference from agents/workflows that generate the artifact

**New Reference:**
- Create: `get-shit-done/references/{concept}.md`
- Use semantic XML wrapper matching the filename
- Reference via `@~/.claude/get-shit-done/references/{concept}.md`

**New Hook:**
- Create: `hooks/gsd-{function}.js`
- Pure Node.js only (no external dependencies)
- Add to `scripts/build-hooks.js` HOOKS_TO_COPY array
- Register in `bin/install.js` settings.json hook configuration

**New Generated Artifact Template:**
- Template goes in: `get-shit-done/templates/{artifact}.md`
- Generated output goes to user's `.planning/` directory
- Follow UPPERCASE.md naming for top-level artifacts

## Special Directories

**`hooks/dist/`:**
- Purpose: Built hooks for npm distribution
- Generated: Yes (by `scripts/build-hooks.js`)
- Committed: No (gitignored, built during `prepublishOnly`)

**`.planning/` (in user's project):**
- Purpose: All GSD project state and artifacts
- Generated: Yes (by GSD commands)
- Committed: Configurable via `config.json` `commit_docs` setting

**`.claude/` (in repo root):**
- Purpose: Local test install directory
- Generated: Yes (by running installer with `--local`)
- Committed: No (gitignored)

**`get-shit-done/templates/codebase/`:**
- Purpose: Templates for codebase mapping documents
- Generated: No (source templates)
- Committed: Yes

**`get-shit-done/templates/research-project/`:**
- Purpose: Templates for project research outputs
- Generated: No (source templates)
- Committed: Yes

---

*Structure analysis: 2026-01-28*
