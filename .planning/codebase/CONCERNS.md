# Codebase Concerns

**Analysis Date:** 2026-01-28

## Tech Debt

**execute-plan.md is the Largest and Most Complex File (1,844 lines):**
- Issue: `get-shit-done/workflows/execute-plan.md` is a monolithic workflow containing execution logic, deviation rules, TDD execution, checkpoint protocol, authentication gates, commit protocol, summary generation, state updates, codebase map updates, and next-step routing -- all in a single file.
- Files: `get-shit-done/workflows/execute-plan.md`
- Impact: Subagents must load this entire 1,844-line file into context, consuming significant context window budget for every plan execution. Changes to any subsystem (e.g., deviation rules) risk breaking unrelated behavior (e.g., checkpoint handling). Difficult for contributors to understand the full execution flow.
- Fix approach: Extract self-contained subsections into separate reference files (e.g., `references/deviation-rules.md`, `references/task-commit.md`, `references/summary-generation.md`) and have execute-plan.md reference them via `@` includes. Each file becomes independently testable and maintainable.

**Duplicated Configuration Parsing Across Commands:**
- Issue: The same `grep`-based JSON parsing pattern for `config.json` is copy-pasted across at least 8 files. Example pattern: `cat .planning/config.json 2>/dev/null | grep -o '"model_profile"[[:space:]]*:[[:space:]]*"[^"]*"' | grep -o '"[^"]*"$' | tr -d '"' || echo "balanced"`. This fragile regex approach to JSON parsing appears in every command and workflow that reads config.
- Files: `commands/gsd/execute-phase.md`, `commands/gsd/quick.md`, `commands/gsd/debug.md`, `get-shit-done/workflows/execute-plan.md`, `get-shit-done/workflows/execute-phase.md`, `commands/gsd/add-todo.md`, `commands/gsd/check-todos.md`
- Impact: If the config.json schema changes (new fields, nested objects, different field ordering), every file must be updated independently. The regex approach does not handle edge cases like JSON with escaped quotes, multiline values, or comments. Inconsistencies between copies already exist (some check `commit_docs`, others check `model_profile`, with slightly different patterns).
- Fix approach: Create a small `references/config-parsing.md` with a single canonical parsing approach, or provide a helper script that commands can invoke. Alternatively, standardize on `jq` (available on most systems) or a Node.js one-liner for robust JSON parsing.

**Hardcoded `~/.claude` Path in Hook Scripts:**
- Issue: `hooks/gsd-check-update.js` and `hooks/gsd-statusline.js` hardcode `path.join(homeDir, '.claude', ...)` paths. The installer replaces `~/.claude/` in markdown files but hooks use runtime path construction.
- Files: `hooks/gsd-check-update.js` (lines 12-17), `hooks/gsd-statusline.js` (lines 46, 64)
- Impact: Hooks will fail for users who use `--config-dir` to install to a non-default location, or for OpenCode users. The statusline will show no todos and the update check will look in the wrong VERSION file path.
- Fix approach: Hooks should accept the config directory as an environment variable or CLI argument set during installation. The installer already knows the target directory; it should embed this path into the hook invocation command in `settings.json`.

**No Automated Test Suite:**
- Issue: The project has zero tests. No test framework, no test config, no test files. The `package.json` has no `test` script. For a system that manages complex multi-agent workflows, state machines, file parsing, and installation logic, there is no automated way to verify correctness.
- Files: `package.json` (no test script or test dependencies)
- Impact: Regressions are caught only through manual testing or user reports. The CHANGELOG shows a pattern of rapid fix releases (1.5.23, 1.5.24, 1.5.25 all on the same day fixing issues introduced by previous versions). Installation logic, frontmatter conversion, path replacement, and hook behavior are all untested.
- Fix approach: Add a test framework (e.g., `vitest` or `jest`). Priority test targets: (1) `bin/install.js` -- path resolution, frontmatter conversion, settings.json manipulation, orphan cleanup; (2) `hooks/gsd-statusline.js` -- JSON parsing edge cases; (3) `hooks/gsd-check-update.js` -- version comparison logic. Even 20 focused tests would catch the most common regression patterns.

**Version Skip in CHANGELOG (1.9.1 and 1.9.3 Missing):**
- Issue: Versions jump from 1.9.0 to 1.9.2 and from 1.9.2 to 1.9.4. Versions 1.9.1 and 1.9.3 are absent from the CHANGELOG.
- Files: `CHANGELOG.md` (lines 83-97)
- Impact: Minor -- confuses users tracking changes. May indicate versions were published and yanked from npm, or simply skipped.
- Fix approach: Add stub entries noting "Skipped" or retroactively document what was in those versions.

**CHANGELOG Date Inconsistencies:**
- Issue: Dates alternate between 2025 and 2026 throughout the CHANGELOG in a non-chronological pattern. For example: `[1.9.12] - 2025-01-23` followed by `[1.9.11] - 2026-01-23` followed by `[1.9.10] - 2026-01-23`. Some entries show 2025, others show 2026, with no clear pattern.
- Files: `CHANGELOG.md` (throughout -- lines 9, 17, 25, 30, 35, 43, 50, 62, 74, 83, 96, 107)
- Impact: Confusing for users and contributors. Makes it impossible to accurately reconstruct release timeline. Likely a recurring typo (2025 vs 2026).
- Fix approach: Audit all dates and correct to actual release dates. Add a pre-publish check (lint script or git hook) to validate CHANGELOG date format.

## Known Bugs

**Update Check Hook Hardcoded to `~/.claude/cache/`:**
- Symptoms: Users with custom `--config-dir` installations see no update notification or get stale cache
- Files: `hooks/gsd-check-update.js` (line 12: `const cacheDir = path.join(homeDir, '.claude', 'cache')`)
- Trigger: Install with `--config-dir /custom/path`, then start a session
- Workaround: None -- hook silently fails to find VERSION file or writes cache to wrong location

**`obsidian-integration-prompt.md` Is Untracked:**
- Symptoms: File appears in `git status` as untracked
- Files: `obsidian-integration-prompt.md` (root directory)
- Trigger: `git status` shows `?? obsidian-integration-prompt.md`
- Workaround: Either commit it, add to `.gitignore`, or delete if no longer needed

**Version Comparison in Update Check Is String Equality, Not Semver:**
- Symptoms: Update notification may show incorrectly when installed version differs from latest only in pre-release suffix or build metadata
- Files: `hooks/gsd-check-update.js` (line 49: `update_available: latest && installed !== latest`)
- Trigger: Install a pre-release version or have a VERSION file with trailing whitespace
- Workaround: None -- cosmetic issue, worst case shows a false "update available" notification

## Security Considerations

**Installer Writes to Settings.json Without Validation:**
- Risk: The installer reads, modifies, and writes `settings.json` without schema validation. Malformed JSON input is silently eaten (`catch (e) { return {}; }`). A corrupted settings.json could be overwritten with only GSD's config, losing all user settings.
- Files: `bin/install.js` (lines 206-221, `readSettings`/`writeSettings` functions)
- Current mitigation: The `try/catch` prevents crashes but loses existing settings on parse failure. The installer does show a warning for OpenCode's `opencode.json` but not for Claude Code's `settings.json`.
- Recommendations: (1) Back up `settings.json` before modification. (2) Validate JSON parse succeeded before merging. (3) Use atomic write (write to temp file, then rename) to prevent corruption on crash.

**Spawned Child Process Receives Inline JavaScript:**
- Risk: `hooks/gsd-check-update.js` spawns a child Node.js process with inline JavaScript containing interpolated file paths via `JSON.stringify`. While currently safe, this pattern is fragile and could become an injection vector if paths contain unexpected characters.
- Files: `hooks/gsd-check-update.js` (lines 25-56)
- Current mitigation: `JSON.stringify` handles escaping. Paths come from `os.homedir()` and `process.cwd()`, not user input.
- Recommendations: Move the background check logic to a separate `.js` file and `require` it instead of inlining JavaScript as a string. This eliminates the injection surface entirely and makes the code more maintainable.

**No Integrity Verification on `npx` Updates:**
- Risk: `/gsd:update` runs `npx get-shit-done-cc@latest --global` which downloads and executes arbitrary code from npm. There is no checksum verification, no signature validation, and no review of what changed before executing the installer.
- Files: `commands/gsd/update.md`
- Current mitigation: npm's built-in package integrity checks. The update command shows the CHANGELOG before proceeding.
- Recommendations: Document the trust model explicitly. Consider adding a `--dry-run` flag that shows what would change without executing.

## Performance Bottlenecks

**Context Window Consumption from Monolithic Workflow Files:**
- Problem: When executing a plan, the subagent loads `execute-plan.md` (1,844 lines), `checkpoints.md` (1,078 lines), `summary.md` template, `tdd.md` reference, and the plan itself. This consumes 15-25% of the 200K context window before any actual work begins.
- Files: `get-shit-done/workflows/execute-plan.md`, `get-shit-done/references/checkpoints.md`
- Cause: execute-plan.md contains every possible execution scenario (TDD, checkpoints, auth gates, deviation handling) even though most plans use only the basic execution path. The checkpoints reference is loaded even for fully autonomous plans that have no checkpoints.
- Improvement path: Conditional loading -- only load TDD reference if plan has `type: tdd` in frontmatter. Only load checkpoints reference if plan has `autonomous: false`. Split execute-plan.md into a core execution flow (~500 lines) and optional extension modules.

**Install Script Performs Synchronous File I/O:**
- Problem: `bin/install.js` reads and writes files synchronously (`fs.readFileSync`, `fs.writeFileSync`, `fs.readdirSync`), performing dozens of synchronous I/O operations during installation.
- Files: `bin/install.js` (throughout, ~50 sync I/O calls)
- Cause: Simpler code structure with synchronous operations.
- Improvement path: Low priority -- installation runs once and completes in <2 seconds. Async I/O would add complexity for negligible gain.

**Statusline Hook Reads Files on Every Render:**
- Problem: `gsd-statusline.js` reads the todos directory, stats files, reads JSON, and reads the update cache file on every statusline render. Claude Code invokes this hook frequently.
- Files: `hooks/gsd-statusline.js` (lines 47-71)
- Cause: No caching layer between renders. Every call does fresh filesystem reads.
- Improvement path: Cache results with a TTL (e.g., 5 seconds). The statusline data changes infrequently; stale data for a few seconds is acceptable.

## Fragile Areas

**execute-phase.md Wave Execution and Checkpoint Handling:**
- Files: `get-shit-done/workflows/execute-phase.md` (steps `execute_waves` and `checkpoint_handling`), `commands/gsd/execute-phase.md`
- Why fragile: The checkpoint flow involves spawning a subagent, having it return structured state at a checkpoint, parsing that state in the orchestrator, presenting to user, collecting response, and spawning a fresh continuation agent with the parsed state. This multi-hop information transfer relies on the subagent producing exactly the right structured format (Completed Tasks table, checkpoint details) and the orchestrator correctly parsing free-text markdown to extract fields. Any deviation in format breaks the continuation chain.
- Safe modification: When modifying checkpoint flow, test with a plan that has at least 2 checkpoints of different types (human-verify and human-action). Verify the continuation agent receives correct prior task state.
- Test coverage: None -- this is entirely untested and validated only through end-user execution.

**Frontmatter Conversion for OpenCode (`convertClaudeToOpencodeFrontmatter`):**
- Files: `bin/install.js` (lines 274-372)
- Why fragile: The YAML frontmatter parser is a hand-written line-by-line state machine that tracks `inAllowedTools` state. It does not handle YAML edge cases: quoted strings with colons, multiline values, comments, nested objects, or lists with inline items. The tool name conversion uses hard-coded global regex replacements (`content.replace(/\bAskUserQuestion\b/g, 'question')`) that will match these strings anywhere in the file body, not just in frontmatter or tool references.
- Safe modification: Add test cases for each YAML edge case before modifying. Consider using a proper YAML parser (`js-yaml` is zero-dependency and 20KB).
- Test coverage: None.

**STATE.md Parsing and Updates:**
- Files: `get-shit-done/templates/state.md`, multiple commands that read/write STATE.md
- Why fragile: STATE.md is a structured markdown file that every command reads and many commands update. There is no schema validation -- commands grep for section headers like `## Current Position` and `### Quick Tasks Completed` and manipulate text around them. If a command fails mid-update (e.g., context window expires during STATE.md write), the file may be left in an inconsistent state that subsequent commands cannot parse.
- Safe modification: Always read and fully validate STATE.md structure before writing. Consider adding a version/checksum header.
- Test coverage: None.

**Config.json Grep-Based Parsing:**
- Files: Every command that reads `.planning/config.json` (see "Duplicated Configuration Parsing" above)
- Why fragile: The regex pattern `grep -o '"model_profile"[[:space:]]*:[[:space:]]*"[^"]*"'` will fail if: (1) the JSON is minified (no spaces), (2) the field uses single quotes, (3) the field value contains escaped quotes, (4) there are multiple `model_profile` keys (nested objects), or (5) the field is last in the object and has no trailing comma.
- Safe modification: Never change config.json to minified format. Keep fields at top level with standard formatting.
- Test coverage: None.

## Scaling Limits

**Number of Phases per Milestone:**
- Current capacity: The system works well with 3-8 phases per milestone. ROADMAP.md and STATE.md grow linearly with phase count.
- Limit: Beyond ~15 phases, STATE.md exceeds the 150-line target, ROADMAP.md becomes unwieldy, and the progress command slows down as it reads all SUMMARY.md files.
- Scaling path: The milestone system naturally handles this -- complete a milestone, archive it, start fresh. No code changes needed.

**Plan File Accumulation:**
- Current capacity: Phase directories accumulate PLAN.md, SUMMARY.md, VERIFICATION.md, CONTEXT.md, UAT.md, and potentially USER-SETUP.md files.
- Limit: A phase with 10+ plans produces 20+ files. The `execute-phase` orchestrator reads all of them to discover what is complete.
- Scaling path: The planner already targets 2-4 plans per phase. Enforcement is soft (documentation only). Could add a hard limit or warning.

## Dependencies at Risk

**No Runtime Dependencies (Good):**
- The npm package has zero runtime dependencies (`"dependencies": {}` in package.json). Hooks use only Node.js built-ins (`fs`, `path`, `os`, `child_process`). This eliminates supply chain risk.
- Risk: None for runtime. The project is dependency-free by design.

**Dependency on Claude Code / OpenCode Tool APIs:**
- Risk: GSD relies on undocumented Claude Code tool APIs (`Task`, `AskUserQuestion`, `SlashCommand`, `TodoWrite`). These APIs can change without notice. The CHANGELOG already documents a workaround for Claude Code bug #13898 (subagents not accessing MCP tools).
- Impact: A Claude Code update that changes the Task tool's behavior (how subagents are spawned, how context is passed, how `subagent_type` works) could break the entire execution pipeline.
- Migration plan: No alternative exists. GSD is architecturally coupled to Claude Code's tool system. Monitor Claude Code releases and test immediately after updates.

**Dependency on npm Registry for Update Checks:**
- Risk: `gsd-check-update.js` runs `npm view get-shit-done-cc version` via `execSync` with a 10-second timeout. If npm registry is slow or unreachable, the background process hangs for 10 seconds.
- Impact: Minor -- the check runs in a detached background process and does not block the session.
- Migration plan: None needed. Current approach is acceptable.

## Missing Critical Features

**No Rollback or Undo Mechanism:**
- Problem: If a phase execution produces incorrect results, there is no `/gsd:undo` or `/gsd:rollback` command. Users must manually `git revert` individual task commits, update STATE.md, update ROADMAP.md, and remove SUMMARY.md files.
- Blocks: Safe experimentation -- users cannot easily try a phase execution and revert if results are poor.

**No Validation of @ File References:**
- Problem: Commands and agents reference files with `@~/.claude/get-shit-done/workflows/execute-plan.md` syntax. If a file is renamed, moved, or deleted during an update, these references break silently -- the agent simply does not load the context, leading to degraded behavior without any error message.
- Blocks: Confident refactoring of the file structure. Any rename requires auditing all `@` references across all files.

**No Inter-Agent Communication During Parallel Execution:**
- Problem: When multiple executors run in parallel (same wave), they operate in complete isolation. If agent A discovers that a shared file needs modification, agent B may overwrite those changes. Git merge conflicts are the only safety net.
- Blocks: Truly parallel execution of plans that touch overlapping files. The planner tries to avoid this by assigning different waves, but it is not enforced.

## Test Coverage Gaps

**Installation Logic:**
- What's not tested: Path resolution (global vs local, custom config dir, OpenCode XDG paths), frontmatter conversion, settings.json merge/cleanup, orphaned file removal, uninstall logic
- Files: `bin/install.js` (1,293 lines with zero tests)
- Risk: Installer breaks for specific platforms or configurations. The CHANGELOG shows 6+ installer-related bugfixes across versions 1.5.29, 1.6.4, 1.7.0, 1.9.5, 1.9.7.
- Priority: High

**Hook Scripts:**
- What's not tested: Statusline JSON parsing, context window percentage calculation, update version comparison, cache file reading/writing, Windows `windowsHide` behavior
- Files: `hooks/gsd-statusline.js` (85 lines), `hooks/gsd-check-update.js` (62 lines)
- Risk: Statusline crashes silently or shows incorrect data. Update check misreports version status.
- Priority: Medium

**Frontmatter Conversion:**
- What's not tested: YAML parsing edge cases, tool name mapping, color conversion, path replacement, the interaction between body-level regex replacements and frontmatter conversion
- Files: `bin/install.js` (functions `convertClaudeToOpencodeFrontmatter`, `convertToolName`, lines 224-372)
- Risk: OpenCode users get malformed commands. The regex replacements could corrupt file content if tool names appear in unexpected contexts (e.g., a code example mentioning `AskUserQuestion`).
- Priority: High

**Markdown Prompt Correctness:**
- What's not tested: Whether the XML-in-markdown prompt format parsed by Claude agents actually produces the intended behavior. Whether the `<step>`, `<task>`, `<if mode>` constructs are interpreted correctly.
- Files: All 27 command files, all 10 agent files, all 14 workflow files
- Risk: Subtle behavioral differences when Claude's model is updated. Prompts that worked with one model version may produce different behavior with another.
- Priority: Low (inherent to prompt engineering -- no practical way to unit test LLM behavior)

---

*Concerns audit: 2026-01-28*
