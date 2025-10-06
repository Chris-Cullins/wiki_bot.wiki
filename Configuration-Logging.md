# Configuration & Logging

## Overview

The Configuration & Logging system provides centralized environment-based configuration management and debugging capabilities for the wiki bot. This area handles:

- **Environment Configuration**: Loading and validating all runtime settings from environment variables
- **Debug Logging**: Conditional debug output and prompt/response transcript persistence
- **Type Safety**: Strongly-typed configuration contracts with validation

These systems enable flexible deployment configurations (test mode, incremental updates, various LLM providers) while maintaining audit trails for debugging and cost optimization.

## Key Components

### `src/config.ts`

Exports the `Config` interface and `loadConfig()` function that centralizes all application settings. Supports three LLM providers (`agent-sdk`, `claude-cli`, `codex-cli`), three documentation depths (`summary`, `standard`, `deep`), and three repository modes (`fresh`, `incremental`, `reuse-or-clone`).

**Key Exports:**
- `Config` interface: Complete configuration contract
- `DocumentationDepth` type: Controls verbosity of generated docs
- `LlmProvider` type: Determines which LLM backend to use
- `loadConfig()`: Environment variable parser with defaults

### `src/logging.ts`

Provides `DebugLogger` class for conditional console output and structured prompt/response logging. Automatically organizes transcripts by run timestamp with sequential numbering.

**Key Exports:**
- `DebugLogger` class: Main logging implementation
- `DebugLoggerOptions` interface: Logger configuration

## How It Works

### Configuration Loading Flow

1. **Environment Parsing**: `loadConfig()` reads `process.env` for all known variables
2. **Type Coercion**: Strings converted to appropriate types (booleans, enums)
3. **Default Resolution**: Missing values fall back to sensible defaults
4. **Validation**: Required fields checked (e.g., API key when not in test mode)
5. **Return**: Fully-typed `Config` object ready for consumption

**Provider Selection Logic** (src/config.ts:54-65):
```typescript
const rawProvider = process.env.LLM_PROVIDER?.toLowerCase();
// Accepts: 'claude-cli'|'claude' → 'claude-cli'
//          'codex-cli'|'codex'   → 'codex-cli'
//          'agent-sdk'|'anthropic'|unset → 'agent-sdk'
```

**Incremental Docs Auto-Detection** (src/config.ts:102-114):
If `INCREMENTAL_DOCS` is unset, it defaults to `true` when `WIKI_REPO_MODE` is `incremental` or `reuse-or-clone`.

### Debug Logger Architecture

**Initialization** (src/logging.ts:20-35):
- Accepts boolean (simple debug mode) or full options object
- When prompt logging enabled, creates timestamped run directory: `{promptLogDir}/{ISO-timestamp}/`
- Increments internal counter for sequential transcript numbering

**Transcript Persistence** (src/logging.ts:59-76):
- Sanitizes labels to filesystem-safe names
- Writes files as `{0000-index}-{label}-{prompt|response}.md`
- Errors logged as warnings without throwing (resilient to I/O failures)

## Important Functions/Classes

### `loadConfig(): Config`

**Location**: src/config.ts:53

Returns fully-resolved configuration object. Call once at application startup.

**Critical Validation**:
```typescript
if (!apiKey && !testMode && requiresAnthropicKey) {
  throw new Error('ANTHROPIC_AUTH_TOKEN or ANTHROPIC_API_KEY environment variable is required');
}
```

**Environment Variables**:
| Variable | Type | Default | Notes |
|----------|------|---------|-------|
| `ANTHROPIC_API_KEY` | string | - | Required unless test mode |
| `LLM_PROVIDER` | string | `'agent-sdk'` | Options: agent-sdk, claude-cli, codex-cli |
| `DOC_DEPTH` | string | `'standard'` | Options: summary, standard, deep |
| `TEST_MODE` | boolean | `false` | Skips Agent SDK calls |
| `DEBUG` | boolean | `false` | Enables debug output |
| `PROMPT_LOG_ENABLED` | boolean | `{DEBUG}` | Defaults to DEBUG value if unset |
| `PROMPT_LOG_DIR` | string | - | Required when prompt logging enabled |
| `WIKI_REPO_MODE` | string | - | Options: fresh, incremental, reuse-or-clone |
| `INCREMENTAL_DOCS` | boolean | auto | Auto-true for incremental/reuse-or-clone modes |
| `WIKI_FRESH_CLEAN` | boolean | `false` | Delete existing wiki files in fresh mode |

### `DebugLogger`

**Location**: src/logging.ts:13

**Constructor**: `new DebugLogger(options: boolean | DebugLoggerOptions)`

**Methods**:

#### `debug(message: string, ...details: unknown[]): void`

Conditionally logs to console when debug enabled. Prefixes all output with `⚙️` gear emoji.

```typescript
logger.debug('Processing file', { path: '/src/main.ts', lines: 150 });
// Output: ⚙️  Processing file { path: '/src/main.ts', lines: 150 }
```

#### `logPrompt(label: string, prompt: string): void`

Writes prompt to `{index}-{label}-prompt.md` when logging enabled.

#### `logResponse(label: string, response: string): void`

Writes response to `{index}-{label}-response.md` when logging enabled.

**Internal State**:
- `transcriptCounter`: Increments on each `writeTranscript()` call for sequential numbering
- `promptLogDir`: Resolved to `{base}/{ISO-timestamp}/` during construction

## Developer Notes

### Configuration Best Practices

1. **Boolean Parsing**: Accepts `true|1|yes` and `false|0|no` (case-insensitive) for all boolean environment variables
2. **API Key Priority**: Checks `ANTHROPIC_AUTH_TOKEN` before `ANTHROPIC_API_KEY` for backward compatibility
3. **GitHub Token Fallback**: Tries `GITHUB_TOKEN` before `GH_TOKEN`
4. **Test Mode Override**: Provides dummy API key `'test-mode-key'` when `TEST_MODE=true`

### Logging Gotchas

**Prompt Logging Dependency**:
```typescript
this.promptLoggingEnabled = Boolean(options.promptLoggingEnabled && options.promptLogDir);
```
Both settings must be truthy. If `promptLogDir` is missing, logging silently disables.

**Transcript Filename Sanitization** (src/logging.ts:63-65):
```typescript
const normalizedLabel = label
  .toLowerCase()
  .replace(/[^a-z0-9_-]+/g, '-')  // Replace non-alphanumeric with hyphens
  .replace(/^-+|-+$/g, '') || 'entry';  // Fallback for empty labels
```

**Write Failures Non-Fatal**: Transcript write errors emit warnings but don't throw, preventing logging infrastructure from crashing the main application.

### Common Patterns

**Lazy Transcript Writing**:
The `void` keyword discards the promise to avoid unhandled rejection warnings:
```typescript
void writeFile(filePath, content, 'utf-8').catch((error) => {
  console.warn('⚠️  Failed to write prompt transcript', { filePath, error });
});
```

**Incremental Docs Inference**:
When `WIKI_REPO_MODE` is set but `INCREMENTAL_DOCS` isn't, the system intelligently infers the correct behavior rather than requiring redundant configuration.

## Usage Examples

### Basic Configuration Loading

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Using provider: ${config.llmProvider}`);
console.log(`Documentation depth: ${config.documentationDepth}`);

if (config.testMode) {
  console.log('Running in test mode - no API calls will be made');
}
```

### Debug Logger Setup

```typescript
import { DebugLogger } from './logging.js';

// Simple debug mode
const logger = new DebugLogger(true);
logger.debug('Application started');

// Full-featured with prompt logging
const richLogger = new DebugLogger({
  enabled: true,
  promptLoggingEnabled: true,
  promptLogDir: './logs'
});

richLogger.debug('Generating documentation', { files: 12 });
richLogger.logPrompt('page-overview', 'Generate overview for config.ts...');
richLogger.logResponse('page-overview', '# Configuration\n\n...');
```

### Typical Initialization Pattern

```typescript
// index.ts
import { loadConfig } from './config.js';
import { DebugLogger } from './logging.js';

const config = loadConfig();
const logger = new DebugLogger({
  enabled: config.debug,
  promptLoggingEnabled: config.promptLoggingEnabled,
  promptLogDir: config.promptLogDir
});

logger.debug('Configuration loaded', {
  provider: config.llmProvider,
  mode: config.wikiRepoMode,
  depth: config.documentationDepth
});
```

### Environment Configuration Example

```bash
# .env file
ANTHROPIC_API_KEY=sk-ant-xxxxx
LLM_PROVIDER=agent-sdk
DOC_DEPTH=deep
WIKI_REPO_MODE=incremental
DEBUG=true
PROMPT_LOG_ENABLED=true
PROMPT_LOG_DIR=./prompt-logs
REPO_URL=https://github.com/user/repo
WIKI_REPO_URL=https://github.com/user/repo.wiki.git
```
