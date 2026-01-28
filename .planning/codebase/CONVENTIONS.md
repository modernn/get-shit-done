# Coding Conventions

**Analysis Date:** 2026-01-28

## Dual-Language Codebase

GSD is a **meta-prompting system** with two distinct languages:

1. **Markdown** (primary) -- Commands, agents, workflows, templates, references. These are "code" in GSD -- they define behavior, control flow, and output.
2. **JavaScript (Node.js, CommonJS)** -- Installer, hooks, build scripts. Small runtime surface area (~1600 lines total).

Conventions differ by language. Both are documented below.

---

## Naming Patterns

**Markdown Files:**
- kebab-case for all files: `execute-phase.md`, `map-codebase.md`, `ui-brand.md`
- UPPERCASE for generated analysis docs: `STACK.md`, `ARCHITECTURE.md`, `CONVENTIONS.md`
- UPPERCASE for project planning artifacts: `PLAN.md`, `SUMMARY.md`, `ROADMAP.md`, `STATE.md`
- Agent files prefixed with `gsd-`: `gsd-executor.md`, `gsd-planner.md`, `gsd-verifier.md`

**JavaScript Files:**
- kebab-case for hook/script files: `gsd-check-update.js`, `gsd-statusline.js`, `build-hooks.js`
- Single entry point: `install.js`

**Functions (JavaScript):**
- camelCase: `copyWithPathReplacement()`, `readSettings()`, `buildHookCommand()`
- Verb-first: `getGlobalDir()`, `parseConfigDirArg()`, `verifyInstalled()`
- No special async prefix (standard `async function` when needed)

**Variables (JavaScript):**
- camelCase for locals: `settingsPath`, `targetDir`, `configPath`
- UPPER_SNAKE_CASE for constants: `HOOKS_DIR`, `DIST_DIR`, `HOOKS_TO_COPY`
- ANSI color constants as simple `const`: `const cyan = '\x1b[36m'`

**XML Tags (Markdown):**
- Semantic kebab-case: `<execution_context>`, `<success_criteria>`, `<checkpoint_handling>`
- Step name attributes in snake_case: `name="load_project_state"`, `name="execute_tasks"`
- Type attributes with colon separator: `type="checkpoint:human-verify"`, `type="checkpoint:decision"`

**Command Names:**
- `gsd:kebab-case` format: `gsd:execute-phase`, `gsd:new-project`, `gsd:map-codebase`

**Bash Variables (in Markdown):**
- CAPS_UNDERSCORES: `PHASE_ARG`, `PLAN_START_TIME`, `MODEL_PROFILE`, `COMMIT_PLANNING_DOCS`

## Code Style

### JavaScript

**Formatting:**
- No Prettier or ESLint configured (no `.prettierrc`, `.eslintrc`, `biome.json`)
- 2-space indentation (observed consistently in `bin/install.js`, hooks, scripts)
- Single quotes for strings
- Semicolons required
- ~80-100 character line length (informal)

**Module System:**
- CommonJS (`require`/`module.exports`), not ES modules
- Node.js built-ins imported at top: `const fs = require('fs')`, `const path = require('path')`

**Linting:**
- None configured. No `lint` script in `package.json`.

### Markdown

**Formatting:**
- YAML frontmatter delimited by `---`
- XML tags for semantic structure, Markdown headers for hierarchy within tags
- Consistent use of code blocks with language hints (```bash, ```yaml, ```xml, ```markdown)
- Tables use standard Markdown pipe syntax

**Banned patterns (from `GSD-STYLE.md`):**
- Generic XML tags (`<section>`, `<item>`, `<content>`) -- use semantic tags
- Temporal language in implementation docs ("previously", "we changed", "no longer")
- Enterprise patterns (story points, sprint ceremonies, RACI)
- Sycophantic language ("Great!", "Awesome!", "I'd love to help")
- Filler words ("Let me", "Just", "Simply", "Basically")

## Import Organization

**JavaScript (CommonJS):**
1. Node.js built-ins first: `fs`, `path`, `os`, `readline`, `child_process`
2. Local/relative imports: `require('../package.json')`
3. No third-party runtime dependencies (zero `dependencies` in `package.json`)

**Example from `bin/install.js`:**
```javascript
const fs = require('fs');
const path = require('path');
const os = require('os');
const readline = require('readline');
```

**Markdown (@-references):**
- Static refs (always load): `@~/.claude/get-shit-done/workflows/execute-phase.md`
- Conditional refs: `@.planning/DISCOVERY.md (if exists)`
- @-references are lazy loading signals, not pre-loaded content

## Error Handling

### JavaScript

**Pattern: Silent failure for non-critical paths.**

- Hooks and statusline use empty `catch` blocks to avoid breaking UI:
  ```javascript
  try {
    return JSON.parse(fs.readFileSync(settingsPath, 'utf8'));
  } catch (e) {
    return {};
  }
  ```
  See: `bin/install.js` line 208-213, `hooks/gsd-statusline.js` line 81-83

- Installer uses `process.exit(1)` for validation failures with user-facing error messages:
  ```javascript
  console.error(`  ${yellow}--config-dir requires a path argument${reset}`);
  process.exit(1);
  ```
  See: `bin/install.js` line 112

- `fs.existsSync()` guards before file operations (no uncaught ENOENT):
  ```javascript
  if (fs.existsSync(settingsPath)) { ... }
  ```

**Pattern: Track and report installation failures.**
- Failures array collects issues: `const failures = [];`
- Report all failures at end instead of failing fast:
  ```javascript
  if (failures.length > 0) {
    console.error(`\n  ${yellow}Installation incomplete!${reset} Failed: ${failures.join(', ')}`);
    process.exit(1);
  }
  ```
  See: `bin/install.js` lines 859, 985-989

### Markdown (Agent/Workflow Error Handling)

**Deviation rules for execution errors:**
1. Auto-fix bugs (Rule 1) -- fix immediately, document
2. Auto-add critical missing functionality (Rule 2) -- security/correctness gaps
3. Auto-fix blockers (Rule 3) -- unblock execution
4. Ask about architectural changes (Rule 4) -- stop, return checkpoint

**Authentication gates:** Treated as normal flow (checkpoint), not errors.

## Logging

**JavaScript:**
- `console.log()` with ANSI color codes for user-facing output
- Checkmark pattern: `console.log(\`  ${green}✓${reset} Installed commands/gsd\`)`
- Warning pattern: `console.log(\`  ${yellow}⚠${reset} Skipping statusline\`)`
- No structured logging framework (appropriate for CLI tool)

**Markdown (Agents):**
- Stage banners for major transitions: `GSD ► STAGE NAME` in box lines
- Status symbols: `✓` complete, `✗` failed, `◆` in progress, `○` pending, `⚠` warning
- Spawning indicators: `◆ Spawning researcher...`
- No random emoji (only approved set from `get-shit-done/references/ui-brand.md`)

## Comments

### JavaScript

**JSDoc for exported/complex functions:**
```javascript
/**
 * Build a hook command path using forward slashes for cross-platform compatibility.
 * On Windows, $HOME is not expanded by cmd.exe/PowerShell, so we use the actual path.
 */
function buildHookCommand(claudeDir, hookName) { ... }
```
See: `bin/install.js` lines 195-200

**Inline comments for non-obvious behavior:**
```javascript
child.unref(); // Allow parent to exit without waiting
```
See: `hooks/gsd-check-update.js` line 61

**Shebang line on all executable scripts:** `#!/usr/bin/env node`

### Markdown

**When to comment:**
- Explain why a pattern exists (not what it does)
- Document anti-patterns with "DON'T" examples alongside "DO" examples
- Use `<!-- ... -->` for template instructions (HTML comments in Markdown)

## Function Design

### JavaScript

**Size:** Functions range 10-80 lines. Larger functions are procedural install flows.

**Parameters:**
- Use JSDoc `@param` for documentation
- Options objects not used (functions have 2-5 positional params)
- Default parameter values: `function install(isGlobal, runtime = 'claude')`

**Return Values:**
- Functions either return void (side effects) or a result object
- `install()` returns `{ settingsPath, settings, statuslineCommand, runtime }`
- Guard clauses with early return: `if (!fs.existsSync(srcDir)) { return; }`

### Markdown (Structured Returns)

**Agent return formats are standardized:**
- `## PLAN COMPLETE` / `## PLANNING COMPLETE` / `## CHECKPOINT REACHED`
- Always include structured tables (tasks, commits, files)
- Must include "Next Steps" section

## Module Design

**JavaScript:**
- No exports -- all files are standalone scripts (`bin/install.js`, `hooks/*.js`, `scripts/*.js`)
- Self-contained entry points executed via `node`
- Helper functions defined in same file, not shared across files

**Markdown:**
- Commands delegate to workflows (thin wrappers)
- Workflows reference templates and references
- Progressive disclosure: Command -> Workflow -> Template -> Reference
- Each layer answers a different question (Should I? -> How? -> What format? -> Why this design?)

## Commit Conventions

**Format:** `{type}({scope}): {description}`

**Types:**

| Type | Use |
|------|-----|
| `feat` | New feature |
| `fix` | Bug fix |
| `test` | Tests only (TDD RED phase) |
| `refactor` | Code cleanup, no behavior change |
| `docs` | Documentation/metadata |
| `chore` | Config, dependencies |
| `revert` | Undo previous commit |

**Rules:**
- One commit per task during execution
- Stage files individually -- NEVER `git add .` or `git add -A`
- Capture commit hash for SUMMARY.md
- Include `Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>`

**Branch naming:**
- `feat/description`, `fix/description`, `docs/description`, `refactor/description`
- `hotfix/version-description` for emergency fixes

## Cross-Platform Considerations

- Use `path.join()` for all file paths (not string concatenation)
- Replace backslashes with forward slashes for hook commands: `.replace(/\\/g, '/')`
- Use `os.homedir()` instead of hardcoding `~`
- Handle `windowsHide: true` for `spawn()` to prevent console flash on Windows
- Test with both forward and backslash paths

---

*Convention analysis: 2026-01-28*
