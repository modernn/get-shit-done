# Testing Patterns

**Analysis Date:** 2026-01-28

## Test Framework

**Runner:**
- No test framework is configured
- No test runner, no test config files (`jest.config.*`, `vitest.config.*`, `mocha.*` -- none exist)
- `package.json` has no `test` script defined

**Assertion Library:**
- None installed

**Run Commands:**
```bash
# No test commands exist. CONTRIBUTING.md references:
npm test                     # Would fail -- no test script defined
npm link && npx get-shit-done-cc   # Manual integration testing via CLI
```

## Current State: No Automated Tests

The GSD codebase has **zero automated tests**. No `.test.*`, `.spec.*`, or `__tests__/` files exist anywhere in the repository.

**What is tested manually:**
- `bin/install.js` -- tested by running `npx get-shit-done-cc` (the primary entry point)
- `hooks/gsd-statusline.js` -- tested by launching Claude Code with GSD installed
- `hooks/gsd-check-update.js` -- tested by session startup hook invocation
- Markdown commands/agents -- tested by running `/gsd:*` commands in Claude Code

**Why no tests currently:**
- The codebase is primarily Markdown (meta-prompting system for Claude Code)
- Only ~1600 lines of JavaScript across 4 files
- The JavaScript is a CLI installer and two lightweight hooks
- Markdown files are "tested" by executing them in Claude Code sessions

## Test Infrastructure if Adding Tests

Based on `package.json` (Node.js >=16.7.0, zero runtime dependencies, esbuild as devDep):

**Recommended Framework:** Vitest or Jest

**If adding Vitest:**
```bash
npm install -D vitest
```

Add to `package.json`:
```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

**If adding Jest:**
```bash
npm install -D jest
```

Add to `package.json`:
```json
{
  "scripts": {
    "test": "jest"
  }
}
```

## What Should Be Tested

**High-value test targets in the JavaScript code:**

### `bin/install.js` (1293 lines)

Most complex file. Key functions to test:

| Function | Purpose | Test Approach |
|----------|---------|---------------|
| `parseConfigDirArg()` | Parse --config-dir flag | Unit test with various arg patterns |
| `expandTilde()` | Expand ~ to homedir | Unit test edge cases |
| `buildHookCommand()` | Build cross-platform hook path | Unit test Windows/Unix paths |
| `readSettings()` / `writeSettings()` | JSON file I/O | Mock fs, test parse/write |
| `convertToolName()` | Claude->OpenCode tool mapping | Unit test mapping table |
| `convertClaudeToOpencodeFrontmatter()` | YAML frontmatter conversion | Unit test various frontmatter inputs |
| `copyFlattenedCommands()` | Flatten command dir structure | Integration test with temp dirs |
| `copyWithPathReplacement()` | Copy with path rewriting | Integration test with temp dirs |
| `cleanupOrphanedFiles()` | Remove old version files | Mock fs, test removal logic |
| `cleanupOrphanedHooks()` | Remove old hook registrations | Unit test with settings objects |
| `install()` | Full install flow | Integration test (heavy mocking) |
| `uninstall()` | Full uninstall flow | Integration test (heavy mocking) |
| `verifyInstalled()` / `verifyFileInstalled()` | Post-install checks | Mock fs |

### `hooks/gsd-statusline.js` (85 lines)

| Function | Purpose | Test Approach |
|----------|---------|---------------|
| stdin JSON parsing | Parse Claude Code statusline data | Unit test with sample inputs |
| Context bar calculation | Calculate usage percentage | Unit test edge cases (0%, 50%, 100%) |
| Color thresholds | <50% green, <65% yellow, <80% orange, 80%+ red | Unit test boundaries |
| Update indicator | Show update available notification | Mock cache file |

### `hooks/gsd-check-update.js` (62 lines)

| Function | Purpose | Test Approach |
|----------|---------|---------------|
| Background spawn | Spawn update check process | Mock child_process.spawn |
| Version file reading | Read VERSION from project/global | Mock fs with version files |

### `scripts/build-hooks.js` (43 lines)

| Function | Purpose | Test Approach |
|----------|---------|---------------|
| `build()` | Copy hooks to dist/ | Mock fs, verify copy |

## Recommended Test File Organization

**Location:** Co-located with source files (matching GSD's TDD reference patterns)

**Naming:** `*.test.js` (CommonJS project, no TypeScript)

**Structure:**
```
bin/
  install.js
  install.test.js
hooks/
  gsd-check-update.js
  gsd-check-update.test.js
  gsd-statusline.js
  gsd-statusline.test.js
scripts/
  build-hooks.js
  build-hooks.test.js
```

## Recommended Test Structure

**Suite Organization (following GSD's own TDD reference docs):**
```javascript
const { describe, it, expect, beforeEach, afterEach } = require('vitest');
// OR with Jest: no import needed (globals)

describe('convertToolName', () => {
  it('should map AskUserQuestion to question', () => {
    expect(convertToolName('AskUserQuestion')).toBe('question');
  });

  it('should lowercase standard tools', () => {
    expect(convertToolName('Read')).toBe('read');
  });

  it('should preserve mcp__ prefixed tools', () => {
    expect(convertToolName('mcp__context7__query')).toBe('mcp__context7__query');
  });
});
```

## Mocking Approach

**What to Mock:**
- `fs` module (file system operations dominate the codebase)
- `os.homedir()` (platform-dependent)
- `process.argv` (CLI argument parsing)
- `process.stdin` / `process.stdout` (interactive prompts, statusline output)
- `child_process.spawn` (background update checks)
- `child_process.execSync` (npm version queries)
- `process.exit()` (prevent test runner from exiting)

**What NOT to Mock:**
- `path.join()`, `path.dirname()` (cross-platform path logic is what we're testing)
- String manipulation functions
- Pure logic (color mappings, tool name conversions)

**Example Mock Pattern:**
```javascript
const fs = require('fs');
const { vi } = require('vitest');

vi.mock('fs');

describe('readSettings', () => {
  afterEach(() => {
    vi.restoreAllMocks();
  });

  it('should return empty object when file does not exist', () => {
    vi.mocked(fs.existsSync).mockReturnValue(false);
    expect(readSettings('/path/to/settings.json')).toEqual({});
  });

  it('should return parsed JSON when file exists', () => {
    vi.mocked(fs.existsSync).mockReturnValue(true);
    vi.mocked(fs.readFileSync).mockReturnValue('{"hooks":{}}');
    expect(readSettings('/path/to/settings.json')).toEqual({ hooks: {} });
  });

  it('should return empty object on invalid JSON', () => {
    vi.mocked(fs.existsSync).mockReturnValue(true);
    vi.mocked(fs.readFileSync).mockReturnValue('not json');
    expect(readSettings('/path/to/settings.json')).toEqual({});
  });
});
```

## GSD's TDD Philosophy (for Target Projects)

GSD includes a comprehensive TDD reference system for the projects it manages (not for itself). Key patterns documented in `get-shit-done/references/tdd.md`:

**TDD Detection Heuristic:**
> Can you write `expect(fn(input)).toBe(output)` before writing `fn`?
> Yes -> Create TDD plan. No -> Standard plan.

**TDD Plan Commits (RED-GREEN-REFACTOR):**
```
test({phase}-{plan}): add failing test for [feature]
feat({phase}-{plan}): implement [feature]
refactor({phase}-{plan}): clean up [feature]    # optional
```

**Context Budget:**
- TDD plans: ~40% context (heavier back-and-forth)
- Standard plans: ~50% context

**Test Quality Rules (from `get-shit-done/references/tdd.md`):**
- Test behavior, not implementation (tests survive refactors)
- One concept per test
- Descriptive names: "should reject empty email" not "test1"
- No mocking of internals or private methods

**Framework Setup Protocol:**
- Detect project type from manifest file (package.json, requirements.txt, go.mod, Cargo.toml)
- Install minimal framework (Jest/Vitest for Node, pytest for Python, built-in for Go/Rust)
- Create config file if needed
- Verify setup with empty test suite run

## Verification Patterns (Non-Unit-Test)

GSD uses several verification mechanisms that are NOT automated tests but serve similar quality purposes:

**Phase Verification (`gsd-verifier` agent):**
- Goal-backward verification: checks codebase delivers what phase promised
- Does NOT trust SUMMARY.md claims -- verifies actual code
- Creates `VERIFICATION.md` with pass/fail/gaps report
- Three-level check: truths (observable behaviors) -> artifacts (files exist) -> wiring (connections work)

**Plan Checking (`gsd-plan-checker` agent):**
- Verifies plans achieve phase goals before execution
- Checks: requirement coverage, task completeness, dependency correctness, scope sanity
- Returns issues with severity (blocker/warning) and fix hints

**User Acceptance Testing (`/gsd:verify-work` command):**
- Extracts testable deliverables from SUMMARY.md
- Presents tests one at a time to user (yes/no)
- Auto-diagnoses failures and creates fix plans

**Milestone Auditing (`/gsd:audit-milestone` command):**
- Cross-phase integration checking
- Requirements coverage validation
- Tech debt identification

## Coverage

**Current Coverage:** 0% (no tests exist)

**If Coverage Added:**
```bash
npm run test:coverage           # Generate coverage report
# open coverage/index.html     # View HTML report
```

**Recommended Coverage Exclusions:**
- `commands/**/*.md` (Markdown, not executable by test runner)
- `agents/**/*.md`
- `get-shit-done/**/*.md`
- `*.md` (all Markdown)

**Recommended Coverage Focus:**
- `bin/install.js` -- highest complexity, most user-facing
- `hooks/gsd-statusline.js` -- runs on every Claude Code interaction
- `hooks/gsd-check-update.js` -- runs on every session start

## PR Testing Checklist

From `.github/pull_request_template.md`:
```markdown
## Testing

- [ ] Tested on macOS
- [ ] Tested on Windows
- [ ] Tested on Linux

## Checklist

- [ ] Works on Windows (backslash paths tested)
```

Cross-platform path handling is a primary testing concern. Windows compatibility is explicitly called out.

---

*Testing analysis: 2026-01-28*
