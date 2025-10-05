# Query Factory & LLM Adapters

## Optional: ANTHROPIC_BASE_URL=https://api.anthropic.com
```

### Claude CLI
Invokes the `claude` command-line tool via `spawn`:
```typescript
claude -p < prompt
```

**Configuration:**
```bash
LLM_PROVIDER=claude-cli  # or "claude"
# No API key required (uses CLI's own authentication)
```

### Codex CLI
Invokes the `codex` command-line tool and parses JSON-streamed responses:
```typescript
codex exec --json - < prompt
```

**Configuration:**
```bash
LLM_PROVIDER=codex-cli  # or "codex"
# No Anthropic API key required
```

## Implementation Details

### Factory Function (`src/query-factory.ts:12`)

```typescript
export function createQueryFunction(config: Config): QueryFunction {
  if (config.testMode) {
    return createMockQuery();
  }

  switch (config.llmProvider) {
    case 'claude-cli':
      return createClaudeCliQuery();
    case 'codex-cli':
      return createCodexCliQuery();
    case 'agent-sdk':
    default:
      return agentQuery;
  }
}
```

### Query Function Type

```typescript
export type QueryFunction = (params: { prompt: string; options?: any }) => Query;
```

All adapters return async iterators compatible with the Agent SDK's `Query` type, yielding:
```typescript
{
  type: 'assistant',
  content: string
}
```

### CLI Adapters

Both CLI adapters use the `runCommand()` helper (`src/query-factory.ts:57`) which:
- Spawns child processes with piped stdio
- Writes prompts to stdin
- Captures stdout/stderr
- Handles `ENOENT` errors for missing commands
- Returns `{ stdout, stderr }` on success

**Claude CLI Adapter (`src/query-factory.ts:28`):**
Executes `claude -p` and returns the trimmed stdout as the assistant's response.

**Codex CLI Adapter (`src/query-factory.ts:40`):**
Executes `codex exec --json -` and parses the output using `extractCodexResponse()`.

**Codex Response Parsing (`src/query-factory.ts:101`):**
The `extractCodexResponse()` function parses newline-delimited JSON, filtering for `agent_message` types and concatenating their content.

## Test Mode

When `TEST_MODE=true`, the factory returns `createMockQuery()` from `src/mock-agent-sdk.ts`, which generates realistic responses without API calls:

```typescript
// src/config.ts:45
const testMode = process.env.TEST_MODE === 'true';
const apiKey =
  process.env.ANTHROPIC_AUTH_TOKEN ||
  process.env.ANTHROPIC_API_KEY ||
  (testMode ? 'test-mode-key' : '');
```

Mock responses are pattern-matched based on prompt content (e.g., architectural overviews, file identification, area documentation).

## Usage Example

```typescript
// Bootstrapping the query function (src/index.ts:15)
const config = loadConfig();
const queryFn = createQueryFunction(config);
const wikiGenerator = new WikiGenerator(queryFn, config);

// Generating a document with the provider-agnostic query (src/wiki-generator.ts)
const prompt = await loadPrompt('generate-architectural-overview', { 
  structureText, 
  existingDoc: '' 
});
const response = await wikiGenerator.generateArchitecturalOverview(repoStructure);

// Enabling mock mode for tests
process.env.TEST_MODE = 'true';
const mockConfig = loadConfig();        // apiKey defaults to test-mode key
const mockQueryFn = createQueryFunction(mockConfig); // returns createMockQuery()
```

## Configuration Management

Provider selection is handled in `src/config.ts:42`:

```typescript
const rawProvider = process.env.LLM_PROVIDER?.toLowerCase();
let llmProvider: LlmProvider = 'agent-sdk';
if (rawProvider) {
  if (rawProvider === 'claude-cli' || rawProvider === 'claude') {
    llmProvider = 'claude-cli';
  } else if (rawProvider === 'codex-cli' || rawProvider === 'codex') {
    llmProvider = 'codex-cli';
  } else if (rawProvider === 'agent-sdk' || rawProvider === 'anthropic') {
    llmProvider = 'agent-sdk';
  }
}
