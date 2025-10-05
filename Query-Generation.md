# Query Generation

## Important Functions/Classes

### `createQueryFunction(config: Config): QueryFunction`
**src/query-factory.ts:15**

Main factory function. Returns a `QueryFunction` that matches the signature:
```typescript
(params: { prompt: string; options?: any }) => Query
```

Supports `testMode` for mock responses and switches between three provider implementations.

### `createClaudeCliQuery(): QueryFunction`
**src/query-factory.ts:29**

Creates subprocess-based query function for Claude CLI. Key details:
- Appends `CLAUDE_CLI_SYSTEM_PROMPT` to ensure markdown output format
- Awaits complete process output before yielding (not truly streaming)
- Trims trailing whitespace from stdout

### `createCodexCliQuery(): QueryFunction`
**src/query-factory.ts:45**

Creates subprocess-based query function for Codex CLI. Key details:
- Expects NDJSON format with `msg.type === 'agent_message'`
- Filters and joins multiple messages
- Throws error if no valid messages found

### `runCommand(command: string, args: string[], input: string)`
**src/query-factory.ts:59**

Low-level subprocess executor. Features:
- Pipes input string to stdin
- Accumulates stdout/stderr streams
- Special handling for `ENOENT` (command not found)
- Rejects on non-zero exit codes with stderr context

### `extractCodexResponse(output: string): string`
**src/query-factory.ts:100**

Parser for Codex NDJSON output. Algorithm:
1. Split output into non-empty lines
2. Parse each line as JSON
3. Extract `msg.type === 'agent_message'` entries
4. Collect `msg.message` text values
5. Join with double newlines

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`
**src/prompt-loader.ts:11**

Template loader with variable substitution:
- Reads from `src/prompts/${promptName}.md` relative to module location
- Replaces all `{{key}}` placeholders using global regex
- Returns interpolated string

## Developer Notes

### Adding New Providers

To add a new LLM provider:
1. Add case to switch statement in `createQueryFunction()`
2. Implement function returning `QueryFunction` signature
3. Return async generator yielding `{ type: 'assistant', content: string }` messages
4. Handle errors with descriptive messages

### Prompt Template Guidelines

- Use `{{variableName}}` for all dynamic content
- Include explicit output format requirements (e.g., "Return only JSON array")
- Specify what NOT to include (commentary, tool usage, etc.)
- Keep prompts focused on single responsibility

### Error Handling

**Command not found**: `runCommand()` detects `ENOENT` and provides helpful installation message

**Malformed responses**: `extractCodexResponse()` silently skips invalid JSON lines and only throws if zero messages found

**Missing variables**: `loadPrompt()` performs simple replacement - unreplaced placeholders remain in output

### System Prompt Strategy

The `CLAUDE_CLI_SYSTEM_PROMPT` constant defines output expectations:
```
"Always respond with complete Markdown documents that include headings, 
overviews, summaries, and contextually rich prose. Never return raw 
directory listings or commentary about your process."
```

This is appended to Claude CLI queries but NOT used for Agent SDK queries (which use `systemPrompt: { type: 'preset', preset: 'claude_code' }` in WikiGenerator).

## Usage Examples

### Creating a Query Function

```typescript
import { createQueryFunction } from './query-factory.js';
import type { Config } from './config.js';

const config: Config = {
  llmProvider: 'claude-cli',
  testMode: false,
  // ... other config
};

const query = createQueryFunction(config);

const result = query({ 
  prompt: 'Explain this code...', 
  options: {} 
});

for await (const message of result) {
  if (message.type === 'assistant') {
    console.log(message.content);
  }
}
```

### Loading and Using Prompts

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-home-page', {
  structureText: 'src/\n  index.ts\n  config.ts',
});

// prompt now contains fully interpolated template
const query = queryFunction({ prompt, options: {} });
```

### Extending with New Prompt Templates

Create `src/prompts/my-new-task.md`:
```markdown
Analyze the following {{entityType}}:

{{entityContent}}

Provide insights about its purpose and implementation.
```

Use in code:
```typescript
const prompt = await loadPrompt('my-new-task', {
  entityType: 'function',
  entityContent: 'function foo() { ... }',
});
