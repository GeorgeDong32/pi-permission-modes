# AGENTS.md — permission-modes

Guide for coding agents working in this repository. Product context (goals, users,
features, success metrics): see [docs/PRD.md](docs/PRD.md).

## Summary
A pi extension that implements Claude-Code-style permission modes (ask / plan / auto / bypass) for the pi coding agent, published on npm as `@georgedong32/permission-modes@2.1.0`. It intercepts tool calls, gates approvals per mode, supports CC-compatible **allow/deny/ask** permission rules (global + per-project), injects minimal mode context via a system-prompt anchor, provides an adaptive live footer, guards reads outside cwd in ask mode, supports an optional built-in auto classifier (`completeSimple` via `@earendil-works/pi-ai/compat` + `ctx.modelRegistry` auth), auto-switches the model per mode when the user has defined profiles in `~/.pi/agent/model-profiles.json`, tracks outside-cwd writes for undo (bypass mode), and supports per-mode skill filtering.

## Tech Stack
- **Language:** TypeScript (ESM — `"type": "module"`)
- **Framework:** Pi coding agent extension API (`@earendil-works/pi-coding-agent`, `@earendil-works/pi-ai`, `@earendil-works/pi-tui`)
- **Package Manager:** npm (no lock file committed)
- **Peer Dependencies:** `@earendil-works/pi-coding-agent`, `@earendil-works/pi-ai`, `@earendil-works/pi-tui`, `typebox`
- **Third-party deps:** None

## Project Structure
```
permission-modes/             # @georgedong32/permission-modes
├── package.json              # pi manifest + npm package metadata
├── index.ts                  # main extension — default-exported factory function
├── classifier-client.ts      # built-in auto classifier (pi-ai completeSimple + modelRegistry auth)
├── config.ts                 # ~/.pi/agent/permission-modes.json loader
├── permissions.ts            # rule evaluation (deny → ask → allow)
├── permissions-loader.ts     # global + project permissions.json merge/persist
├── permission-rule-parser.ts # CC Tool(specifier) parse/serialize
├── shell-rule-matching.ts    # bash exact/prefix/wildcard matching
├── bash-permission-match.ts  # bash compound-command rule matching
├── path-permission-match.ts  # Read/Edit/Write path glob matching
├── profiles.ts               # model-profile config helpers (load, resolve, parse)
├── profiles.test.ts          # unit tests for profiles.ts (vitest)
├── utils.ts                  # pure helpers: bash allowlist, Plan: extraction, [DONE:n] tracking
├── index.test.ts             # integration tests (vitest)
├── utils.test.ts             # unit tests for utils (vitest)
├── vitest.config.ts          # vitest configuration
├── CHANGELOG.md              # release history
├── LICENSE                   # MIT
├── .gitignore                # excludes node_modules, package-lock.json, .pi/ artifacts
├── docs/
│   ├── PRD.md                # product requirements (human audience)
│   ├── prompts/              # mode-specific prompt context
│   │   ├── ask-mode-prompts.md
│   │   ├── plan-mode-prompts.md
│   │   └── auto-mode-prompts.md
│   └── suggestions.md        # feature ideas for future versions
├── AGENTS.md                 # this file
├── CLAUDE.md                 # thin pointer → AGENTS.md
└── .pi/
    └── permission-modes-45ea0551.md  # pi project marker (auto-generated)
```

## Commands

### Pi runtime (inside pi after extension loaded)

| Action | Command |
|---|---|
| Switch mode | `/ask`, `/plan`, `/auto`, `/bypass`, or `/mode` (`/default` works as alias) |
| Permission rules | `~/.pi/agent/permission-modes.json` + `<cwd>/.pi/projects/<id>/permissions.json` |
| List permission rules | `/permissions` |
| Classifier config | `~/.pi/agent/permission-modes.json` (`classifier.enabled`, `classifier.model`, `classifier.timeoutMs`) |
| Switch model profile | `/model-profile` (selector) or `/model-profile <name>`; `/model-profile list` to print all |
| Undo outside-cwd writes | `/undo-outside-writes` (selector, `all`, or `--list`) |
| List outside-cwd writes | `/outside-writes` |
| Shortcut | `Shift+Tab` to cycle modes |
| Shortcut | `Alt+T` to cycle thinking level |
| Shortcut | `Alt+I` to cycle through model profiles |
| Start flag | `pi --permission-mode <name>` |
| Start flag | `pi --model-profile <name>` (activates a named profile) |
| Load in dev | `pi -e ./extensions/permission-modes/index.ts` |
| Hot-reload | `/reload` (after edits) |
| Verify loaded | `pi list` |

### Standalone (npm scripts)

| Action | Command |
|---|---|
| Run tests | `npm test` |
| Watch tests | `npm run test:watch` |
| Dry-run package | `npm run pack:dry` |
| Publish | `npm publish` |

## Conventions
- **Style:** TypeScript, ESM (`import`/`export`), no semicolons (standard pi extension style)
- **Naming:** `camelCase` for variables/functions, `PascalCase` for types, `SCREAMING_SNAKE` for constants
- **Extension pattern:** Default-export a function receiving `pi: ExtensionAPI`, register hooks on `pi.on(...)` events
- **State management:** Plain module-scoped variables; persist via `pi.appendEntry("modes", ...)` with restore in `session_start` / `session_tree`
- **UI:** Use `ctx.hasUI` gating — never assume a UI exists
- **Types:** Use `type` from the pi-core packages; no external type deps

## Boundaries (technical)
- **Do NOT** add third-party runtime dependencies — peer deps only (pi-core + typebox)
- **Do NOT** change pi's core behavior — only intercept tool calls via `pi.on("tool_call", ...)` and return `{ block: true, reason }` or `undefined`
- **Do NOT** modify the model outside an explicit user-defined profile — `pi.setModel()` is only called when the user has opted in via `~/.pi/agent/model-profiles.json` (i.e. `activeProfile !== undefined`). When no profile is active, the extension works exactly as v1.1.0.
- **Classifier** uses `@earendil-works/pi-ai/compat` `completeSimple` with credentials from `ctx.modelRegistry.getApiKeyAndHeaders()` — do not reimplement provider HTTP adapters
- **Do NOT** block bypass-mode writes outside cwd — bypass auto-approves and tracks snapshots for undo
- **Do NOT** filter skills via skill discovery or resource events — use `filterSkillsFromPrompt()` in `before_agent_start` to strip disallowed skill XML blocks from the system prompt string
- **Do NOT** inject per-turn `modes-context` messages — mode hints go in the `<!-- permission-modes:context -->` system prompt anchor via `injectModePrompt()`
- **Do NOT** ship partial tool filtering — `resolveToolFilter()` is currently a stub that only ensures `read` is mandatory. Full configurable tool filtering (wired into `tool_call`) is planned for a future release.
- **Do NOT** duplicate content between AGENTS.md and CLAUDE.md — keep AGENTS.md as the single source of truth
- **Safe to delete:** `.pi/permission-modes-45ea0551.md` (recreated automatically)
- **Invariants:** The four-mode cycle (ask → plan → auto → bypass) is hard-coded in `MODE_CYCLE`. Configured permission rules evaluate **before** mode gate (bypass exempt): deny → ask → allow. Auto uses tiered gating + optional classifier + `AUTO_RISK_PATTERNS` blacklist. Plan mode only allows writes to `plan.md`. Classifier + global permissions path: `~/.pi/agent/permission-modes.json`. Project permissions: `<cwd>/.pi/projects/<id>/permissions.json` (+ `permissions.local.json`). Model-profile path: `~/.pi/agent/model-profiles.json` (NOT `models.json`).

## Known Issues & Gotchas
- **Test infrastructure exists** — 275 tests across `index.test.ts`, `profiles.test.ts`, `utils.test.ts`, `classifier-client.test.ts`, and permission rule modules. Always run `npm test` before committing non-trivial changes.
- **Snapshot cap at 100:** Long-running sessions in bypass mode that touch >100 outside-cwd paths will LRU-evict oldest snapshots.
- The `--permission-mode` flag uses a distinct name because pi has a built-in `--mode` flag for output format (text/json/rpc). Do not rename it to `--mode`.
- Auto mode **does not** send per-turn Continue follow-ups (removed in v2.0.0).
- `typebox` supplies `Type` for the tool schemas (`index.ts`, `classifier-tool.ts`). `@earendil-works/pi-ai` no longer re-exports it; pi's extension loader still maps the old import, so it loads on real pi but fails `npm run typecheck` and `npm test`.
- **Model profile config path is `~/.pi/agent/model-profiles.json`**, NOT `models.json`. Pi uses the latter for custom provider definitions; using a different name avoids format conflict.
- The `modelsPath` export is mutable via `setModelsPath(p)` to allow tests to redirect to a tmpdir fixture. Don't rely on assignment to the exported binding directly (ESM forbids it).
- No `.env` / `.env.example` — this extension has no environment secrets.
- No `tsconfig.json` — pi bundles its own TypeScript configuration.
- **Registry indexing lag:** `npm view` can return stale data for a few minutes after publish. Verify via direct GET to `https://registry.npmjs.org/@georgedong32/permission-modes/<version>`.
- **Git tags:** Releases are tagged `v<version>` (e.g. `v1.1.6`). Tag and push with `git tag v<version> && git push origin v<version>`.

## Companion Extensions
- **minion (@aprimediet/minion):** Active (project `permission-modes-45ea0551`, 0 open tasks). Check the kanban board at `~/.pi/projects/permission-modes-45ea0551/tasks/` before starting work to see if any delegated tasks are pending.
- **memory (@aprimediet/memory):** Active (8+ entries). Durable facts are stored at `~/.pi/projects/permission-modes-45ea0551/memory/`. Use `memory_write` to save decisions/gotchas and `memory_search` to recall context.

## Current Focus
- **v2.1.0** released — CC-style allow/deny/ask rules, `/permissions`, allow-always persistence, 275 tests
- **Next** — tool filtering (`resolveToolFilter` + `tool_call`), `/permissions add|remove` selectors
- See [CHANGELOG.md](CHANGELOG.md) for full release history
