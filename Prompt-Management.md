# Prompt Management

## `createQueryFunction(config): QueryFunction`
**Location:** `src/query-factory.ts:15`

Factory function that returns provider-specific query implementations. Handles test mode, claude-cli, codex-cli, and agent-sdk providers.

### `WikiGenerator.collectResponseText(query)`
**Location:** `src/wiki-generator.ts:26`

Private method that normalizes responses across all provider types. Implements a priority system: stream text → assistant text → mock text.

### `WikiGenerator.stripFenceWrappers(content)`
**Location:** `src/wiki-generator.ts:53`

Removes markdown code fences that LLMs often wrap their output in. Handles language identifiers and validates fence structure before stripping.

### `runCommand(command, args, input)`
**Location:** `src/query-factory.ts:58`

Spawns child processes for CLI-based LLM providers. Handles stdin/stdout/stderr piping and provides detailed error messages for common failures (e.g., command not found).

### `extractCodexResponse(output)`
**Location:** `src/query-factory.ts:102`

Parses newline-delimited JSON from codex-cli output. Filters for `agent_message` events and concatenates message text.

## Developer Notes

### Variable Injection Gotchas

- Variable placeholders use double curly braces: `{{variableName}}`
- Global replacement means all instances are replaced
- No escaping mechanism exists for literal `{{` in prompts
- Variables are case-sensitive

### Provider-Specific Behavior

**claude-cli:**
- Appends a custom system prompt to ensure wiki-focused output
- Uses `-p` flag for plain text output
- Requires `claude` command in PATH

**codex-cli:**
- Uses `exec --json` mode for structured output
- Requires parsing NDJSON stream for message extraction
- More complex error handling due to JSON parsing

**agent-sdk:**
- Native support, no subprocess overhead
- Handles streaming responses natively
- Preferred provider for production use

### Response Cleaning Pipeline

The cleaning pipeline runs in this order:
1. `collectResponseText()` - Gather all text from query response
2. `stripFenceWrappers()` - Remove code fence wrappers
3. `stripLeadingCommentary()` - Remove preamble text
4. `ensureHeading()` - Normalize heading structure

Each step is defensive—if content doesn't match expected patterns, original content is preserved.

### System Prompt for CLI

The `CLAUDE_CLI_SYSTEM_PROMPT` constant (`src/query-factory.ts:9`) enforces wiki-style output for CLI-based providers. This ensures consistency across providers that don't use the agent SDK's preset system prompts.

## Usage Examples

### Loading and Using a Prompt

```typescript
import { loadPrompt } from './prompt-loader.js';
import { createQueryFunction } from './query-factory.js';

// Load prompt with variables
const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication',
  fileContentText: '--- src/auth.ts ---\n...',
  existingDoc: ''
});

// Create query function
const query = createQueryFunction(config);

// Execute query
const result = query({ prompt, options: { apiKey: 'sk-...' } });

// Collect response
for await (const message of result) {
  console.log(message);
}
```

### Creating a New Prompt Template

1. Create `src/prompts/my-new-prompt.md`
2. Use `{{variableName}}` for dynamic content
3. Load with `loadPrompt('my-new-prompt', { variableName: 'value' })`

### Testing with Mock Provider

```typescript
const config = { testMode: true };
const query = createQueryFunction(config);
// Returns mock responses without calling external LLMs
