# Configuration & Utilities

## Overview

The Configuration & Utilities area provides the foundational infrastructure for the wiki bot, managing environment-based configuration, LLM provider abstraction, prompt loading, and debug logging. This layer ensures flexible deployment across different environments and LLM backends while maintaining a consistent developer experience.

**Core Responsibilities:**
- Load and validate configuration from environment variables
- Abstract LLM provider selection (Agent SDK, Claude CLI, Codex CLI)
- Load and interpolate prompt templates
- Provide structured debug logging

## Key Components

### `src/config.ts`
Central configuration management that loads settings from environment variables and validates required credentials based on the selected LLM provider.

### `src/query-factory.ts`
Provider abstraction layer that creates the appropriate query function based on configuration, supporting multiple LLM backends with a unified interface.

### `src/prompt-loader.ts`
Template system for loading and interpolating prompt files from the `src/prompts` directory.

### `src/logging.ts`
Lightweight debug logger that conditionally outputs diagnostic information when debug mode is enabled.

## How It Works

### Configuration Loading Flow

1. **Environment Detection**: `loadConfig()` reads environment variables at startup
2. **Provider Resolution**: Normalizes `LLM_PROVIDER` values to one of three supported backends
3. **Credential Validation**: Enforces Anthropic API key requirement for Agent SDK provider
4. **Mode Parsing**: Converts string values to typed enums for repository modes
5. **Defaults**: Provides fallback values for optional settings

### LLM Provider Abstraction

The query factory pattern enables swapping LLM backends without changing consumer code:

```typescript
const queryFn = createQueryFunction(config, repoPath, logger);
const result = queryFn({ prompt: 'Generate documentation...' });
```

**Supported Providers:**
- **agent-sdk**: Direct Anthropic Agent SDK integration
- **claude-cli**: Shell out to Claude CLI with directory context
- **codex-cli**: Execute prompts via Codex CLI with JSON output parsing

Each provider returns a `Query` iterator that yields assistant messages, maintaining interface consistency.

### Prompt Template System

Prompts are stored as Markdown files in `src/prompts/` and loaded dynamically:

```typescript
const prompt = await loadPrompt('wiki-home', {
  repoStructure: '...',
  repoName: 'my-project'
});
```

Variables use `{{variableName}}` syntax and are replaced with global regex replacement, supporting multiple occurrences.

## Important Functions/Classes

### `loadConfig(): Config`
**Location:** `src/config.ts:40`

Loads all configuration from environment variables with intelligent defaults and validation.

**Key Logic:**
- Accepts multiple environment variable names for the same setting (e.g., `GITHUB_TOKEN` or `GH_TOKEN`)
- Validates Anthropic credentials only when using Agent SDK provider
- Provides `test-mode-key` fallback when `TEST_MODE=true`
- Normalizes provider names (e.g., `claude` → `claude-cli`)

**Throws:** Error if Anthropic API key is missing and not in test mode with Agent SDK provider

### `createQueryFunction(config, repoPath, logger?): QueryFunction`
**Location:** `src/query-factory.ts:15`

Factory function that returns the appropriate query implementation based on configuration.

**Parameters:**
- `config`: Application configuration containing provider selection
- `repoPath`: Local repository path (used for Claude CLI context)
- `logger`: Optional debug logger instance

**Returns:** `QueryFunction` - A function accepting `{ prompt, options }` that returns a `Query` iterator

**Provider-Specific Behavior:**
- **Claude CLI**: Injects system prompt and adds repository directory context via `--add-dir`
- **Codex CLI**: Parses JSON output stream and extracts `agent_message` types
- **Agent SDK**: Direct passthrough to SDK's `query` function
- **Test Mode**: Returns mock implementation that yields canned responses

### `loadPrompt(promptName, variables?): Promise<string>`
**Location:** `src/prompt-loader.ts:10`

Loads a prompt template and interpolates variables.

**Parameters:**
- `promptName`: Filename without extension (e.g., `'wiki-home'` → `prompts/wiki-home.md`)
- `variables`: Key-value pairs for template interpolation

**Returns:** Fully interpolated prompt string

**Implementation Notes:**
- Uses `__dirname` workaround for ES modules to resolve prompt directory
- Replaces all occurrences of each variable placeholder
- Does not validate that all placeholders are provided

### `DebugLogger`
**Location:** `src/logging.ts:1`

Conditional logger that only outputs when debug mode is enabled.

```typescript
const logger = new DebugLogger(config.debug);
logger.debug('Processing file', { path, size });
```

**Method:** `debug(message, ...details)`
- Prefixes all output with `⚙️` emoji for visual distinction
- Accepts additional arguments passed directly to `console.log()`
- No-op when `enabled=false`

## Developer Notes

### Environment Variable Configuration

**Required (Agent SDK only):**
- `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`

**Optional:**
- `LLM_PROVIDER`: `agent-sdk` (default), `claude-cli`, or `codex-cli`
- `DEBUG`: Set to `'true'` to enable verbose logging
- `TEST_MODE`: Set to `'true'` to use mock responses
- `WIKI_REPO_MODE`: `fresh`, `incremental`, or `reuse-or-clone`
- `WIKI_REPO_SHALLOW`: Set to `'true'` for shallow clones
- `INCREMENTAL_DOCS`: Set to `'true'` to reuse existing wiki content

### Provider Selection Best Practices

1. **Agent SDK**: Best for production use with direct API access
2. **Claude CLI**: Useful when you want CLI-based rate limiting or have complex directory context needs
3. **Codex CLI**: Alternative CLI provider with JSON-based output
4. **Test Mode**: Always use for CI/CD or when developing without API access

### Command Execution Error Handling

The `runCommand()` helper in `src/query-factory.ts:76` provides robust error handling:

- **ENOENT**: Detects missing CLI tools and provides actionable error messages
- **Non-zero exits**: Surfaces stderr and stdout in error messages
- **Usage limits**: Logs special debug output when CLI reports rate limiting

### Gotchas

⚠️ **Prompt Directory Build Step**: The build script (`package.json:8`) must copy `src/prompts/*.md` to `dist/prompts/` since TypeScript doesn't copy non-TS files. Forgetting this breaks production builds.

⚠️ **ES Module Path Resolution**: `prompt-loader.ts` uses `fileURLToPath` workaround to get `__dirname` in ES modules. This is necessary because ES modules don't have `__dirname` by default.

⚠️ **Variable Interpolation**: `loadPrompt()` uses global regex replace without escaping, so avoid special regex characters in variable names.

⚠️ **Claude CLI System Prompt**: The hardcoded system prompt in `src/query-factory.ts:11` ensures consistent wiki output format. Modify with caution.

## Usage Examples

### Basic Configuration

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Using provider: ${config.llmProvider}`);
```

### Query Function with Debug Logging

```typescript
import { createQueryFunction } from './query-factory.js';
import { DebugLogger } from './logging.js';

const logger = new DebugLogger(config.debug);
const query = createQueryFunction(config, '/path/to/repo', logger);

const result = query({ 
  prompt: 'Analyze this codebase structure' 
});

for await (const message of result) {
  console.log(message.content);
}
```

### Loading Prompts with Variables

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('wiki-home', {
  repoName: 'wiki-bot',
  repoStructure: fileTree,
  existingWiki: wikiContent
});
```

### Test Mode Configuration

```bash
# .env file
TEST_MODE=true
DEBUG=true
LLM_PROVIDER=agent-sdk
REPO_PATH=/path/to/repo
```

This enables mock responses and verbose logging without requiring API credentials.
