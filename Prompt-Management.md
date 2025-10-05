# Prompt Management

## Overview

The Prompt Management area provides a structured system for loading, templating, and executing LLM prompts that generate wiki documentation. It handles prompt file resolution, variable interpolation, and integration with multiple LLM providers (Anthropic Agent SDK, Claude CLI, and Codex CLI).

This area is responsible for:
- Loading prompt templates from markdown files
- Injecting runtime variables into prompts
- Abstracting LLM provider implementations
- Managing provider-specific query execution
- Parsing provider-specific response formats

## Key Components

### `src/prompt-loader.ts`
Core prompt template system. Loads markdown-based prompts and performs variable substitution using a `{{variableName}}` syntax.

### `src/query-factory.ts`
Factory for creating LLM query functions. Provides a unified interface across different providers and handles command execution for CLI-based providers.

### `src/config.ts`
Configuration schema and environment variable loading for the entire application, including LLM provider selection and API credentials.

### `src/prompts/*.md`
Template library containing specialized prompts for different documentation generation tasks:
- `generate-home-page.md` - Repository overview and getting started guide
- `generate-architectural-overview.md` - Architecture patterns and component diagram
- `update-home-page.md` / `update-architectural-overview.md` - Incremental documentation updates
- `generate-area-documentation.md` / `update-area-documentation.md` - Feature area deep dives
- `identify-relevant-files.md` - File filtering for area documentation
- `extract-architectural-areas.md` - Area extraction from architecture overview

## How It Works

### Prompt Loading Flow

1. `loadPrompt()` receives a prompt name and variable dictionary
2. Constructs path to `src/prompts/{promptName}.md`
3. Reads file content asynchronously
4. Performs global regex replacement for each `{{key}}` placeholder with corresponding value
5. Returns fully interpolated prompt string

### Query Execution Flow

1. `createQueryFunction()` selects provider based on configuration
2. Provider-specific wrapper function is returned
3. When invoked with a prompt:
   - **agent-sdk**: Returns Anthropic SDK query iterator directly
   - **claude-cli**: Spawns `claude` process with system prompt, repo context, and user prompt
   - **codex-cli**: Spawns `codex exec --json` and parses JSON-line output
4. Response is yielded as async iterator with `{type: 'assistant', content: string}` format

### Configuration Loading

Environment variables are parsed into a typed `Config` object:
- `LLM_PROVIDER` determines query function implementation
- `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_API_KEY` for Agent SDK authentication
- `TEST_MODE=true` enables mock responses without API calls
- Provider-specific requirements are validated (e.g., API key only required for Agent SDK)

## Important Functions/Classes

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`

Loads and interpolates a prompt template.

**Parameters:**
- `promptName` - Filename without extension (e.g., `"generate-home-page"`)
- `variables` - Key-value pairs for template substitution

**Returns:** Fully interpolated prompt string ready for LLM execution

**Implementation notes:**
- Uses `__dirname` resolution via ESM compatibility helpers
- Performs global replacement to handle repeated variable usage
- Throws if prompt file doesn't exist

### `createQueryFunction(config: Config, repoPath: string, logger?: DebugLogger): QueryFunction`

Factory that returns a provider-appropriate query function.

**Parameters:**
- `config` - Application configuration including `llmProvider` and credentials
- `repoPath` - Repository root for CLI providers to access codebase
- `logger` - Optional debug logger instance

**Returns:** Query function matching the signature `({ prompt: string, options?: any }) => Query`

**Provider behaviors:**
- **test mode**: Returns mock implementation with canned responses
- **claude-cli**: Injects system prompt and repo directory context
- **codex-cli**: Parses JSON-line protocol for agent messages
- **agent-sdk**: Direct passthrough to SDK `query` function

### `runCommand(command: string, args: string[], input: string, logger?: DebugLogger): Promise<{stdout: string, stderr: string}>`

Spawns external CLI process and captures output.

**Error handling:**
- `ENOENT` errors provide helpful "command not found" messages
- Non-zero exit codes include stderr in error message
- stdin/stdout/stderr are properly encoded as UTF-8

### `extractCodexResponse(output: string): string`

Parses Codex CLI JSON-line output format.

**Protocol:**
- Each line is a JSON object
- Agent messages have `msg.type === 'agent_message'`
- Message content is in `msg.message` field
- Multiple messages are concatenated with double newlines

**Error handling:** Throws if no valid agent messages found in output

### `loadConfig(): Config`

Parses environment variables into typed configuration object.

**Environment variables:**
- `LLM_PROVIDER`: `agent-sdk` | `claude-cli` | `codex-cli` (aliases supported)
- `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`: Required unless test mode
- `TEST_MODE`: Skip actual LLM calls (boolean)
- `INCREMENTAL_DOCS`: Enable update-based prompts (boolean)
- `DEBUG`: Enable verbose logging (boolean)
- `WIKI_REPO_MODE`: `fresh` | `incremental` | `reuse-or-clone`

**Validation:** Throws if API key missing when required by provider

## Developer Notes

### Prompt Template Conventions

- All prompts use `{{variableName}}` syntax for interpolation
- Variable names are case-sensitive
- Common variables across prompts:
  - `{{repoRoot}}` - Absolute path to repository
  - `{{structureText}}` - Tree-formatted directory listing
  - `{{area}}` - Architectural area name
  - `{{fileContentText}}` - Concatenated source file contents

### Provider Selection Strategy

**Use agent-sdk when:**
- Maximum reliability is required
- API costs are acceptable
- Anthropic API access is available

**Use claude-cli when:**
- Repository context is critical (auto-includes file access)
- Interactive development/debugging is needed
- Claude desktop app is installed

**Use codex-cli when:**
- Organization uses Codex infrastructure
- Custom model deployments are required

### Response Format Requirements

All prompts include strict output requirements:
- Return **only** the final Markdown document
- No meta-commentary, analysis notes, or process descriptions
- No permission requests or tool usage explanations

This is enforced via:
- Explicit prompt instructions
- `CLAUDE_CLI_SYSTEM_PROMPT` constant for CLI providers
- Prompts designed with "Output requirements:" sections

### Testing Considerations

- Set `TEST_MODE=true` to use mock query implementation
- Mock responses avoid API costs during development
- Test mode still validates prompt loading and variable substitution
- Mock implementation location: `src/mock-agent-sdk.ts`

### Error Scenarios

**Prompt loading failures:**
- Missing prompt file → ENOENT error with path
- Invalid variable reference → No error, placeholder remains in output

**CLI provider failures:**
- Command not found → Clear error message suggesting installation
- Non-zero exit → Includes stderr in error message
- Malformed JSON (codex) → Skips invalid lines, throws if no valid messages

**Configuration errors:**
- Missing API key → Immediate error on startup
- Invalid provider name → Falls back to `agent-sdk`

## Usage Examples

### Loading and Executing a Prompt

```typescript
import { loadPrompt } from './prompt-loader.js';
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const query = createQueryFunction(config, '/path/to/repo');

const prompt = await loadPrompt('generate-home-page', {
  structureText: directoryTree,
  repoRoot: '/path/to/repo',
});

const response = query({ prompt });
for await (const message of response) {
  if (message.type === 'assistant') {
    console.log(message.content);
  }
}
```

### Creating a New Prompt Template

1. Create `src/prompts/my-feature.md`
2. Add placeholders: `{{myVariable}}`
3. Include output requirements section
4. Load with: `loadPrompt('my-feature', { myVariable: 'value' })`

### Switching Providers

```bash
# Use Agent SDK (default)
export LLM_PROVIDER=agent-sdk
export ANTHROPIC_API_KEY=sk-ant-...

# Use Claude CLI
export LLM_PROVIDER=claude-cli
# No API key needed if Claude desktop installed

# Use Codex CLI
export LLM_PROVIDER=codex-cli
# Codex must be on PATH
```

### Debug Logging

```typescript
import { DebugLogger } from './logging.js';

const logger = new DebugLogger(true); // Enable debug
const query = createQueryFunction(config, repoPath, logger);
// Logs command execution, stdout previews, and timing
```
