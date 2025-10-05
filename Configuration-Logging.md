# Configuration & Logging

## Overview

The Configuration & Logging area provides centralized configuration management and debug logging capabilities for the wiki bot application. This area is responsible for loading environment variables, validating required settings, providing type-safe configuration objects throughout the application, and offering structured debug output during execution.

**Key Responsibilities:**
- Loading and validating environment-based configuration
- Managing multiple LLM provider options (Agent SDK, Claude CLI, Codex CLI)
- Controlling repository management modes and operational flags
- Providing conditional debug logging to aid development and troubleshooting

## Key Components

### `src/config.ts`
Defines the `Config` interface and implements environment variable loading via `loadConfig()`. This is the single source of truth for all application settings.

### `src/logging.ts`
Implements the `DebugLogger` class, a simple conditional logger that respects the debug flag and provides consistent formatting for diagnostic output.

### `src/index.ts`
The main entry point that orchestrates configuration loading, logger initialization, and the overall wiki generation workflow. Demonstrates how configuration and logging integrate with the rest of the application.

## How It Works

### Configuration Loading Process

1. **Environment Variable Parsing**: The `loadConfig()` function reads all configuration from `process.env`, with support for multiple environment variable names (e.g., `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`).

2. **LLM Provider Resolution**: The `LLM_PROVIDER` environment variable is normalized to one of three supported providers:
   - `agent-sdk` (default): Uses Anthropic's Agent SDK
   - `claude-cli`: Integrates with Claude CLI tool
   - `codex-cli`: Integrates with Codex CLI tool

3. **Validation**: Required fields are validated based on the selected provider. For example, the Anthropic API key is required only when using the `agent-sdk` provider.

4. **Mode Parsing**: Repository management mode is parsed from `WIKI_REPO_MODE` and validated against allowed values: `fresh`, `incremental`, or `reuse-or-clone`.

5. **Test Mode Override**: When `TEST_MODE=true`, the application uses a placeholder API key and skips actual LLM calls to save costs during testing.

### Debug Logging Flow

The `DebugLogger` class wraps `console.log` with conditional execution:
- When `debug=true`, messages are prefixed with `⚙️` and output to stdout
- When `debug=false`, all debug calls are no-ops with minimal overhead
- The logger supports variadic arguments for detailed object inspection

The logger is instantiated in `src/index.ts:26` and passed to components that need diagnostic output.

### Configuration Propagation

After loading, the configuration object is:
1. Used to initialize the `DebugLogger` (line 27)
2. Passed to `createQueryFunction()` to configure the LLM provider (line 30)
3. Provided to `WikiGenerator` for operational settings (line 67)
4. Used to conditionally create `GitHubWikiWriter` based on wiki settings (lines 70-81)

For the Agent SDK provider, API credentials are also synchronized back to environment variables (lines 38-46) to ensure the SDK can access them.

## Important Functions/Classes

### `Config` Interface

```typescript
interface Config {
  apiKey: string;
  baseURL?: string;
  repoUrl?: string;
  repoPath?: string;
  githubToken?: string;
  wikiRepoUrl?: string;
  wikiRepoPath?: string;
  wikiRepoBranch?: string;
  wikiCommitMessage?: string;
  wikiRepoMode?: RepositoryMode;
  wikiRepoShallow?: boolean;
  testMode?: boolean;
  incrementalDocs?: boolean;
  llmProvider: LlmProvider;
  debug?: boolean;
}
```

The primary configuration contract used throughout the application. All fields except `apiKey` and `llmProvider` are optional to support different deployment scenarios.

### `loadConfig()` → `Config`

**Location**: `src/config.ts:28`

Loads and validates configuration from environment variables. This function:
- Normalizes provider names with fallback to `agent-sdk`
- Validates API key requirements based on selected provider
- Parses boolean flags from string environment variables
- Throws an error if required credentials are missing

**Error Conditions:**
- Missing API key when `llmProvider=agent-sdk` and `testMode=false`

### `DebugLogger` Class

**Location**: `src/logging.ts:1`

A lightweight logger that conditionally outputs debug messages.

**Constructor**: `new DebugLogger(enabled: boolean)`
- `enabled`: Controls whether debug messages are printed

**Method**: `debug(message: string, ...details: unknown[]): void`
- Outputs messages with `⚙️` prefix when enabled
- Supports additional detail arguments for object inspection
- No-op when disabled

**Usage Pattern**:
```typescript
const logger = new DebugLogger(config.debug);
logger.debug('Processing file', { path: '/src/config.ts', size: 1024 });
```

## Developer Notes

### Environment Variable Priority

Multiple environment variable names are supported for convenience:
- **API Key**: `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`
- **GitHub Token**: `GITHUB_TOKEN` or `GH_TOKEN`  
- **Wiki URL**: `GITHUB_WIKI_URL` or `WIKI_REPO_URL`
- **Wiki Path**: `GITHUB_WIKI_PATH` or `WIKI_REPO_PATH`

The first defined value is used. This flexibility supports different CI/CD environments and developer preferences.

### Test Mode Behavior

When `TEST_MODE=true`:
- API key validation is skipped
- A placeholder key `"test-mode-key"` is used
- The application should mock or skip actual LLM API calls
- A warning message is displayed: `⚠️  TEST MODE ENABLED`

This mode is useful for integration testing and local development without incurring API costs.

### Provider-Specific Requirements

| Provider | Requires API Key | Requires CLI Tool |
|----------|------------------|-------------------|
| `agent-sdk` | Yes | No |
| `claude-cli` | No | Yes (Claude CLI) |
| `codex-cli` | No | Yes (Codex CLI) |

When using CLI providers, ensure the respective CLI tool is installed and accessible in the system PATH.

### Repository Mode Values

- **`fresh`**: Clone a new copy of the wiki repository on each run
- **`incremental`**: Reuse existing clone and pull updates
- **`reuse-or-clone`**: Use existing clone if available, otherwise clone fresh

The mode affects performance and disk usage. Use `incremental` or `reuse-or-clone` for faster iterative development.

### Debug Logging Best Practices

- Use debug logging for internal state inspection, not user-facing messages
- Pass structured objects as detail arguments rather than stringifying them
- Keep debug messages concise; they're meant for troubleshooting, not auditing
- Always check the `enabled` flag is properly propagated from configuration

### Configuration Validation Gotchas

- Boolean environment variables must be the exact string `"true"` to be recognized (case-sensitive)
- The `WIKI_REPO_MODE` parser is case-insensitive but only accepts three specific values
- Missing optional fields result in `undefined`, not empty strings
- The `apiKey` field is always set (to placeholder if in test mode) to satisfy the type system

## Usage Examples

### Basic Configuration Loading

```typescript
import { loadConfig } from './config.js';

// Load configuration from environment
const config = loadConfig();

// Access settings
console.log(`Using provider: ${config.llmProvider}`);
console.log(`Repository path: ${config.repoPath || 'current directory'}`);
```

### Conditional Debug Logging

```typescript
import { DebugLogger } from './logging.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const logger = new DebugLogger(config.debug);

// This only prints if DEBUG=true in environment
logger.debug('Starting file processing', { fileCount: 42 });

// Complex object inspection
logger.debug('Configuration loaded', config);
```

### Environment Setup (.env file)

```bash
# Required for agent-sdk provider
ANTHROPIC_API_KEY=sk-ant-xxxxx

# Repository settings
REPO_PATH=./my-project
GITHUB_TOKEN=ghp_xxxxx

# Wiki settings
WIKI_REPO_URL=https://github.com/user/repo.wiki.git
WIKI_REPO_PATH=./.wiki
WIKI_REPO_MODE=incremental
WIKI_REPO_SHALLOW=true

# Operational flags
DEBUG=true
INCREMENTAL_DOCS=true
LLM_PROVIDER=agent-sdk
```

### Provider-Specific Setup

**Using Agent SDK (default)**:
```bash
LLM_PROVIDER=agent-sdk
ANTHROPIC_API_KEY=sk-ant-xxxxx
```

**Using Claude CLI**:
```bash
LLM_PROVIDER=claude-cli
# No API key needed; Claude CLI handles auth
```

**Using Codex CLI**:
```bash
LLM_PROVIDER=codex-cli
# No API key needed; Codex CLI handles auth
```

### Test Mode Execution

```bash
# Run without making API calls
TEST_MODE=true npm run dev
```

This skips API key validation and prevents actual LLM queries, useful for testing repository crawling and wiki structure logic without costs.
