# CLAUDE.MD

> Comprehensive guide for AI assistants working on the Oracle codebase

## Project Overview

**Oracle** is a CLI tool that bundles prompts and files to send to multiple LLM providers (OpenAI GPT-5.x, Anthropic Claude, Google Gemini, xAI Grok) via API or browser automation. It enables multi-model runs, session management, and provides an MCP (Model Context Protocol) server interface.

**Key capabilities:**
- Multi-provider API support (OpenAI, Anthropic, Gemini, xAI, OpenRouter)
- Browser automation for ChatGPT (experimental, stable on macOS)
- Multi-model parallel execution with aggregated results
- Session persistence and replay
- MCP server for integration with AI assistants
- Remote browser service for delegated execution

**Tech stack:**
- TypeScript (ES2022, ESM modules)
- Node.js ≥20, pnpm ≥8
- Vitest for testing
- Biome for linting
- Chrome DevTools Protocol for browser automation

## Repository Structure

```
oracle/
├── bin/                      # Entry points
│   ├── oracle-cli.ts         # Main CLI (1299 lines) - Commander.js orchestration
│   └── oracle-mcp.ts         # MCP server entry point
├── src/
│   ├── oracle/               # Core API execution engine
│   │   ├── run.ts            # Main execution orchestrator
│   │   ├── files.ts          # File reading, glob expansion, validation
│   │   ├── request.ts        # Request body assembly
│   │   ├── client.ts         # OpenAI SDK wrapper
│   │   ├── modelResolver.ts  # Model configuration and provider routing
│   │   ├── multiModelRunner.ts # Parallel model execution
│   │   ├── errors.ts         # Typed error hierarchy
│   │   └── ...               # Token estimation, formatting, markdown
│   ├── browser/              # Browser automation engine
│   │   ├── sessionRunner.ts  # Browser session execution
│   │   ├── chromeCookies.ts  # Platform-specific cookie extraction
│   │   ├── pageActions.ts    # DOM interaction primitives
│   │   └── actions/          # ChatGPT-specific actions
│   ├── cli/                  # CLI orchestration and UX
│   │   ├── sessionRunner.ts  # Session lifecycle management
│   │   ├── options.ts        # CLI option parsing and validation
│   │   ├── markdownBundle.ts # Markdown assembly for --render/--copy
│   │   └── tui/              # Interactive TUI
│   ├── mcp/                  # Model Context Protocol server
│   │   ├── server.ts         # MCP server initialization
│   │   └── tools/            # MCP tools (consult, sessions)
│   ├── remote/               # Remote browser service
│   │   ├── server.ts         # HTTP server for delegated browser runs
│   │   └── client.ts         # Client for remote delegation
│   ├── sessionManager.ts     # Session CRUD operations
│   ├── sessionStore.ts       # Session store interface
│   ├── config.ts             # User configuration loading
│   └── oracle.ts             # Public API exports
├── tests/                    # Test suite
│   ├── live/                 # Live API tests (gated by ORACLE_LIVE_TEST=1)
│   ├── mcp/                  # MCP unit tests
│   ├── cli/                  # CLI integration tests
│   └── fixtures/             # Test fixtures
├── docs/                     # Documentation
│   ├── testing.md            # Testing quickstart
│   ├── configuration.md      # Config file schema
│   ├── browser-mode.md       # Browser automation details
│   └── ...                   # Provider-specific docs
├── scripts/                  # Development and test scripts
├── vendor/                   # Third-party code (oracle-notifier)
├── AGENTS.md                 # Agent-specific notes (READ FIRST)
└── package.json              # Dependencies and scripts
```

## Core Architecture

### Data Flow: CLI → API/Browser Execution

1. **CLI Parsing** (`bin/oracle-cli.ts`)
   - Commander.js parses args into `CliOptions`
   - Load user config from `~/.oracle/config.json` (JSON5 format)
   - Merge options: defaults → config → env vars → CLI flags

2. **Engine Resolution** (`cli/engine.ts`)
   - Check API key availability (OPENAI_API_KEY, ANTHROPIC_API_KEY, etc.)
   - Validate model compatibility (Gemini → API only, browser → GPT only)
   - Auto-detect or use `--engine` flag

3. **Session Creation** (`sessionStore.ts`)
   - Generate session ID: `<slug>-YYYYMMDD-HHMMSS-<random>`
   - Create directory: `~/.oracle/sessions/<id>/`
   - Write metadata: `meta.json` with options, status, timestamps
   - Initialize log writer: `session.log` (or `models/<model>.log` for multi-model)

4. **File Assembly** (`oracle/files.ts` → `oracle/request.ts`)
   - Expand globs via `fast-glob`
   - Read files (enforce 1MB size limit per file)
   - Build prompt with file sections in XML-like format
   - Assemble OpenAI-compatible request body

5. **Execution** (`oracle/run.ts` or `browser/sessionRunner.ts`)
   - **API mode**: Stream response via OpenAI SDK, handle background runs
   - **Browser mode**: Launch Chrome, paste prompt, extract response
   - **Multi-model**: Parallel execution via `Promise.allSettled`

6. **Session Finalization** (`sessionStore.ts`)
   - Update metadata: status, usage, elapsed time
   - Write output to log file
   - Optional: write answer to `--write-output` path
   - Send desktop notification if enabled

### Module Responsibilities

**`oracle/` - Core API Execution**
- Request assembly, API calls, streaming, token estimation
- Provider support: OpenAI, Anthropic, Gemini, xAI, OpenRouter
- Heartbeat, timeout, OSC progress indicators
- Multi-model parallel execution

**`browser/` - Web Automation**
- Chrome lifecycle management (launch, cookies, cleanup)
- ChatGPT interaction (model selection, prompt submission, response extraction)
- Platform-specific cookie handling (macOS keytar, Linux/Windows DPAPI)

**`cli/` - CLI Orchestration**
- Session lifecycle, option parsing, validation
- Markdown bundle rendering and clipboard copy
- TUI (interactive mode when no args)
- Desktop notifications

**`mcp/` - MCP Server**
- Expose Oracle functionality via Model Context Protocol
- Tools: `consult` (run queries), `sessions` (list/manage)
- Resources: Session logs and metadata as MCP resources

**`remote/` - Remote Browser Service**
- HTTP server for delegated browser runs (`oracle serve`)
- Single-flight guard (one run at a time)
- Bearer token authentication

### Session Management

**Session Storage:** `~/.oracle/sessions/<session-id>/`

```
~/.oracle/sessions/
  review-api-schema-20250423-abc123/
    meta.json          # SessionMetadata (options, status, usage, timestamps)
    session.log        # Full session log (CLI output)
    models/            # Per-model outputs (multi-model runs)
      gpt-5.1-pro.log
      gpt-5.1-pro.json
```

**Session Lifecycle:**
- Create: `sessionStore.createSession()` - initialize directory + metadata
- Update: `sessionStore.updateSession()` - merge partial updates
- Log: `sessionStore.createLogWriter()` - streaming log writer
- Read: `sessionStore.readSession()` - deserialize latest state
- List: `sessionStore.listSessions()` - scan sessions by time window
- Prune: `sessionStore.deleteSessionsOlderThan()` - cleanup old sessions

**Session ID Format:** `<slug>-YYYYMMDD-HHMMSS-<random>`
- Slug: Derived from prompt or custom `--slug` (3-5 words, kebab-case)
- Timestamp: YYYYMMDDHHmmss
- Random suffix: 6 hex chars

## Development Setup

### Prerequisites

```bash
# Node.js ≥20
node --version  # v20.x or later

# pnpm ≥8
pnpm --version  # 10.23.0 (specified in package.json)
```

### Installation

```bash
# Clone and install dependencies
git clone https://github.com/steipete/oracle.git
cd oracle
pnpm install --frozen-lockfile

# Build
pnpm build

# Run locally
pnpm start --help
```

### Development Commands

```bash
# Build and run
pnpm start                    # Build + run CLI
pnpm oracle                   # Alias for start
tsx scripts/run-cli.ts        # Direct execution without build

# Type checking and linting
pnpm check                    # Typecheck only (alias: pnpm typecheck)
pnpm lint                     # Biome lint
biome check --apply .         # Auto-fix linting issues

# Testing
pnpm test                     # Unit tests (Vitest)
pnpm test:mcp                 # MCP unit + integration tests
pnpm test:browser             # Browser smoke tests (requires signed-in Chrome)
pnpm test:live                # Live API tests (requires API keys, excludes pro)
pnpm test:pro                 # OpenAI pro live tests (gpt-5-pro, gpt-5.1-pro)
pnpm test:coverage            # Coverage report

# MCP server
pnpm mcp                      # Start MCP server (stdio mode)

# Build
pnpm build                    # TypeScript compilation + vendor copy
pnpm build:vendor             # Copy vendor files to dist/

# Documentation
pnpm docs:list                # Generate docs list
```

### Configuration

**User config:** `~/.oracle/config.json` (JSON5 format)

```json5
{
  engine: "api",              // or "browser"
  model: "gpt-5.1-pro",
  filesReport: true,
  browser: {
    chatgptUrl: "https://chatgpt.com/g/g-p-691edc9fec088191b553a35093da1ea8-oracle/project"
  }
}
```

**Environment variables:**
- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`
- `ORACLE_HOME_DIR` - Override session storage location (default: `~/.oracle`)
- `ORACLE_LIVE_TEST=1` - Enable live API tests
- `ORACLE_BROWSER_PORT` / `ORACLE_BROWSER_DEBUG_PORT` - Fixed Chrome DevTools port

See `docs/configuration.md` for full schema and precedence.

## Testing Conventions

### Unit Tests

**Framework:** Vitest (`vitest.config.ts`)

**Structure:**
- Test files: `tests/**/*.test.ts`
- Fixtures: `tests/fixtures/`
- Setup: `tests/setup-env.ts` (sets fake API keys)

**Key Patterns:**

1. **Dependency Injection for Mocking**
```typescript
const runOracleImpl = vi.fn(async ({ model }: RunOracleOptions) => {
  return { output: 'mock response', usage: { total: 100 } };
});

await runMultiModelApiSession(params, {
  store: mockStore,
  runOracleImpl,
});
```

2. **Filesystem Mocking**
```typescript
beforeEach(async () => {
  tmpRoot = await mkdtemp(path.join(os.tmpdir(), 'oracle-test-'));
});

afterEach(async () => {
  await rm(tmpRoot, { recursive: true });
});
```

3. **Fake Timers for Timeouts**
```typescript
vi.useFakeTimers();
const promise = longRunningOperation();
await vi.runAllTimersAsync();
await promise;
vi.useRealTimers();
```

### Live Tests

**Location:** `tests/live/*.test.ts`

**Gating:** `ORACLE_LIVE_TEST=1` environment variable

**Requirements:**
- Real API keys (e.g., `OPENAI_API_KEY`)
- Actual network calls (incur costs)
- Test against live services: OpenAI, Gemini, Claude, Grok, OpenRouter

**Running:**
```bash
ORACLE_LIVE_TEST=1 OPENAI_API_KEY=sk-... pnpm test:live
ORACLE_LIVE_TEST=1 OPENAI_API_KEY=sk-... pnpm test:pro  # GPT-5.1-pro specific
```

### Browser Tests

**Script:** `scripts/test-browser.ts`

**Requirements:**
- Signed-in Chrome profile (for ChatGPT cookies)
- Chrome DevTools port 45871 (configurable)
- macOS: Full support
- Linux: Requires `--browser-chrome-path` and `--browser-cookie-path`
- Windows: Experimental

**Running:**
```bash
pnpm test:browser  # Headful browser tests (window hidden by default)
```

### MCP Tests

**Unit Tests:** `tests/mcp/*.test.ts`
- Mock MCP server, test tool schemas and handlers

**Integration Test:** `tests/mcp.integration.test.ts`
- Spawns MCP server via stdio
- Sends tool invocations, validates responses

**mcporter Tests:** `pnpm test:mcp`
- Uses `mcporter` CLI to validate MCP server externally

## Key Patterns and Conventions

### TypeScript Conventions

**Strict Mode Enabled:**
```typescript
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler"
  }
}
```

**Type-Only Imports:**
```typescript
import type { RunOracleOptions, ModelName } from './types.js';
```

**Interface over Type for Extensibility:**
```typescript
export interface RunOracleOptions { ... }
export interface SessionMetadata { ... }
```

**Union Types for Strict Values:**
```typescript
export type SessionMode = 'api' | 'browser';
export type SessionStatus = 'pending' | 'running' | 'completed' | 'error';
```

**Branded Types for Model Names:**
```typescript
export type KnownModelName = 'gpt-5.1-pro' | 'gpt-5.1' | ...;
export type ModelName = KnownModelName | (string & {});  // Allow custom models
```

### Import Path Conventions

**Path Aliases:**
```typescript
import { runOracle } from '@src/oracle.js';
import { mockSessionStore } from '@tests/util/sessionStoreMock.js';
```

**Explicit `.js` Extensions:**
- Required for ESM compatibility
- All relative imports use `.js` even for `.ts` files
- Example: `import { foo } from './bar.js';`

**Barrel Exports:**
- `src/oracle.ts` - Main public API
- Avoid deep imports in tests: `import { runOracle } from '@src/oracle.js';`

### Naming Conventions

**Files:**
- `kebab-case.ts` for all source files
- `*.test.ts` for test files
- `*.pty.test.ts` for PTY tests

**Functions:**
- `camelCase` for regular functions
- `PascalCase` for constructors/classes
- Prefix with verb: `runOracle`, `buildPrompt`, `readFiles`, `formatElapsed`

**Types/Interfaces:**
- `PascalCase` for types and interfaces
- Suffix for specific concepts: `Options`, `Result`, `Config`, `Metadata`
- Deps interfaces: `RunOracleDeps`, `BrowserSessionRunnerDeps`

**Constants:**
- `SCREAMING_SNAKE_CASE` for file-level constants
- `PascalCase` for exported enums/configs
- Example: `DEFAULT_MODEL`, `MODEL_CONFIGS`, `SESSIONS_DIR`

### Error Handling

**Typed Error Hierarchy:**
```typescript
// src/oracle/errors.ts
OracleUserError (base)
├── FileValidationError      // File size, missing files, bad globs
├── BrowserAutomationError   // Chrome launch, cookie, DOM errors
└── PromptValidationError    // Short prompts, missing API keys

OracleTransportError         // Network, timeout, API errors
  reason: TransportFailureReason

OracleResponseError          // API returned error response
  metadata: OracleResponseMetadata
```

**Error Flow:**
```typescript
try {
  await runOracle(options);
} catch (error) {
  const userError = asOracleUserError(error);
  if (userError) {
    // User-actionable (file, prompt, browser issues)
    console.error(userError.message);
  } else if (error instanceof OracleTransportError) {
    // Network/timeout - include reason
    console.error(describeTransportError(error));
  } else if (error instanceof OracleResponseError) {
    // API returned error response
    const metadata = extractResponseMetadata(error);
  }
}
```

**Session Error Recording:**
```typescript
await sessionStore.updateSession(sessionId, {
  status: 'error',
  error: {
    category: userError.category,
    message: userError.message,
    details: userError.details
  }
});
```

### File Bundling Pattern

**Markdown Assembly:**
```typescript
// src/oracle/markdown.ts, src/cli/markdownBundle.ts

// Format:
[SYSTEM]
<system prompt>

[USER]
<user prompt>

<File 1: path/to/file.ts>
...file content...
</File>

<File 2: another/file.ts>
...file content...
</File>
```

**Usage Contexts:**
1. API runs: Passed as `messages[{role: 'user', content: prompt}]`
2. Browser runs: Pasted into ChatGPT composer
3. `--render`: Rendered to ANSI-formatted markdown
4. `--copy`: Copied to clipboard

### Multi-Model Execution

**Pattern: Parallel Execution with Per-Model Isolation**

```typescript
// src/oracle/multiModelRunner.ts

// Flow:
1. Create per-model execution promises
2. Each model gets session ID: ${baseId}:${model}
3. Each model writes to: models/<model>.log
4. Promise.allSettled(executions) - run in parallel
5. Per-model status updates via store.updateModelRun()
6. Aggregate fulfilled/rejected results

// Error handling:
const { fulfilled, rejected } = await runMultiModelApiSession(...);
// fulfilled: successful runs
// rejected: { model, reason } - don't fail entire session
```

## Common Tasks

### Adding a New Model Provider

1. **Add provider client** (`src/oracle/client.ts`)
   - Implement client factory for new provider
   - Handle API key validation

2. **Add model configuration** (`src/oracle/config.ts`)
   - Add to `MODEL_CONFIGS` with tokenizer and limits
   - Add to `KnownModelName` union type

3. **Update model resolver** (`src/oracle/modelResolver.ts`)
   - Add routing logic for new provider
   - Handle fallback to OpenRouter if needed

4. **Add tests** (`tests/`)
   - Unit test for client factory
   - Live test (gated by `ORACLE_LIVE_TEST=1`)

5. **Update docs** (`docs/`)
   - Add provider-specific documentation
   - Update README with new model examples

### Adding a New CLI Option

1. **Define option** (`bin/oracle-cli.ts`)
   - Add Commander.js option: `.option('--new-flag', 'description')`
   - Add to `CliOptions` type

2. **Add to config schema** (`src/config.ts`)
   - Add to `ConfigSchema` if persistent config needed
   - Handle precedence: CLI → config → env → default

3. **Pass through layers**
   - `cli/options.ts`: Parse and validate
   - `cli/sessionRunner.ts`: Pass to execution layer
   - `oracle/run.ts` or `browser/sessionRunner.ts`: Implement logic

4. **Add tests**
   - Unit test for option parsing
   - Integration test for full flow

5. **Update docs**
   - Add to README flags table
   - Update `docs/configuration.md` if config-persistent

### Adding a Browser Automation Action

1. **Create action file** (`src/browser/actions/<action>.ts`)
   - Use `pageActions.ts` primitives (waitFor, click, type, extractText)
   - Export async function with CDP client parameter

2. **Integrate into session runner** (`src/browser/sessionRunner.ts`)
   - Call action at appropriate point in flow
   - Handle errors with `BrowserAutomationError`

3. **Add browser test** (`scripts/test-browser.ts`)
   - Test action in live ChatGPT environment
   - Validate DOM interaction and response

4. **Update browser docs** (`docs/browser-mode.md`)

### Working with Sessions

**Always use absolute paths:**
```typescript
const sessionMeta = await sessionStore.createSession(
  { ...options, mode: 'api' },
  process.cwd(),  // Stored in metadata.cwd
  notifications
);
```

**Session lifecycle hooks:**
```typescript
// 1. Create
const session = await sessionStore.createSession(...);

// 2. Update
await sessionStore.updateSession(sessionId, {
  status: 'running',
  startedAt: new Date().toISOString()
});

// 3. Log
const logWriter = await sessionStore.createLogWriter(sessionId);
logWriter.write('Progress message\n');

// 4. Finalize
await sessionStore.updateSession(sessionId, {
  status: 'completed',
  usage: { prompt: 100, completion: 200, total: 300 },
  completedAt: new Date().toISOString()
});
```

**Multi-model sessions:**
```typescript
// Each model gets isolation
const modelRun = {
  model: 'gpt-5.1-pro',
  status: 'pending',
  queuedAt: new Date().toISOString()
};

await sessionStore.updateSessionMetadata(sessionId, {
  models: [...existingModels, modelRun]
});

// Update specific model run
await sessionStore.updateModelRun(sessionId, 'gpt-5.1-pro', {
  status: 'completed',
  usage: { ... },
  completedAt: new Date().toISOString()
});
```

## Important Gotchas

### Platform-Specific Considerations

**Browser Mode:**
- **macOS**: Full support (cookie sync via keytar)
- **Linux**: Requires `--browser-cookie-path` or `--browser-chrome-path`
- **Windows**: Experimental (DPAPI for cookies)

**Model Restrictions:**
- Browser mode only supports GPT models
- Gemini/Claude/Grok/OpenRouter require API mode

**File Limits:**
- 1MB per file (enforced in `src/oracle/files.ts`)
- Default ignored directories: `node_modules`, `dist`, `coverage`, `.git`, etc.

### Live Test Notes

From `AGENTS.md`:
- OpenAI live tests are opt-in: `ORACLE_LIVE_TEST=1 pnpm test:live`
- GPT-5-pro can take ~10 minutes (background runs)
- gpt-5.1-pro and grok-4.1 may not be available on all API keys (skip logic in tests)
- Before a release, skim `docs/manual-tests.md` and rerun relevant smokes

### Browser Automation Debugging

From `AGENTS.md`:
- If browser smokes echo the prompt (Instant response), rerun with:
  ```bash
  oracle --browser-keep-browser --verbose -p "test prompt" --file "src/**/*.ts"
  ```
- Use `pnpm tsx scripts/browser-tools.ts eval` to inspect DOM:
  ```bash
  pnpm tsx scripts/browser-tools.ts eval --port <port> "({ href: window.location.href, ready: document.readyState })"
  ```
- Active Chrome port/pid in session metadata: `~/.oracle/sessions/<id>/meta.json`
- Cloudflare blocks may require manual clearance or inline cookies

### CLI Output Conventions

From `AGENTS.md`:
- First line of any top-level CLI start banner should use oracle emoji: `🧿 oracle (<version>)`
- Keep emoji only for initial command headline (exception: TUI exit message)

### Changelog Maintenance

From `AGENTS.md`:
- After finishing a feature, ask whether it matters to end users
- If yes, update `CHANGELOG.md`
- Read top ~100 lines first and group related edits into one entry

### Beta Publishing

From `AGENTS.md`:
- Bump version with beta suffix: `0.4.4-beta.1`
- npm will not let you overwrite an existing beta tag without a new version

## Release Process

### Pre-release Checklist

1. **Run manual smokes** (`docs/manual-tests.md`)
   - Cover changed surface areas (API, browser, MCP)
   - Validate on macOS/Linux/Windows if platform-specific changes

2. **Update version** (`package.json`, `src/version.ts`)
   - Semantic versioning: MAJOR.MINOR.PATCH
   - Beta suffix if needed: `0.5.0-beta.1`

3. **Update CHANGELOG.md**
   - Group changes: Added, Changed, Fixed, Security
   - Link to relevant issues/PRs

4. **Run full test suite**
   ```bash
   pnpm lint
   pnpm test
   pnpm test:mcp
   # Optional: pnpm test:live (requires API keys)
   ```

5. **Build and verify**
   ```bash
   pnpm build
   node dist/bin/oracle-cli.js --version
   ```

### Publishing

```bash
# Build
pnpm build

# Publish to npm (runs prepare hook automatically)
pnpm publish --access public

# Tag release in git
git tag v0.5.0
git push origin v0.5.0
```

## Additional Resources

**Documentation:**
- `docs/testing.md` - Testing quickstart
- `docs/configuration.md` - Config file schema
- `docs/browser-mode.md` - Browser automation details
- `docs/openai-endpoints.md` - Azure/LiteLLM/OpenRouter setup
- `docs/mcp.md` - MCP server usage
- `docs/manual-tests.md` - Manual smoke tests
- `docs/RELEASING.md` - Release process

**Related Projects:**
- [MCPorter](https://github.com/steipete/mcporter) - MCP server toolkit
- [Trimmy](https://trimmy.app) - Multi-line shell snippet formatter
- [CodexBar](https://codexbar.app) - Codex token window monitor

## AI Assistant Best Practices

### When Working on This Codebase

1. **Read `AGENTS.md` first** - Contains project-specific notes and gotchas

2. **Use dependency injection** - Always inject dependencies for testability:
   ```typescript
   async function readFiles(patterns: string[], deps?: { fsModule?: typeof fs }) {
     const fsModule = deps?.fsModule ?? fs;
     // Use fsModule instead of fs
   }
   ```

3. **Follow the error hierarchy** - Use typed errors (`OracleUserError`, `OracleTransportError`, etc.)

4. **Update session metadata** - Always update status at state transitions

5. **Use path aliases** - Import from `@src/` and `@tests/` instead of relative paths

6. **Explicit .js extensions** - Required for ESM: `import { foo } from './bar.js';`

7. **Test multi-model scenarios** - If touching multi-model code, test isolation and error handling

8. **Platform-aware changes** - Consider macOS/Linux/Windows differences for browser/cookie code

9. **Update docs** - If adding user-facing features, update README and relevant docs

10. **Maintain changelog** - Ask if changes matter to end users, update `CHANGELOG.md`

### Testing Strategy

- **Unit tests first** - Mock dependencies, test pure logic
- **Live tests sparingly** - Only for critical provider integration
- **Browser tests carefully** - Require signed-in Chrome, platform-specific
- **MCP tests via mcporter** - Validates schema compliance externally

### Code Style

- **Prefer simplicity** - Don't over-engineer, follow existing patterns
- **Type safety** - Use strict TypeScript, branded types, union types
- **Explicit over implicit** - Named parameters, clear function names
- **Error context** - Include actionable context in error messages

---

**Last updated:** 2025-11-23 (based on codebase at commit 3f91ec2)

For Oracle-specific agent notes, see `AGENTS.md`.
For general agent scripts guidance, see `~/Projects/agent-scripts/AGENTS.MD` (if available).
