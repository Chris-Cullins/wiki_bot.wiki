# Configuration

## `loadPrompt(promptName: string, variables?: Record<string, string>): Promise<string>`

**Location**: `src/prompt-loader.ts:10`

Loads prompt templates with variable interpolation.

**Parameters**:
- `promptName`: Filename (without `.md` extension) of the prompt to load
- `variables`: Optional key-value pairs for template substitution

**Returns**: Processed prompt string with all variables replaced

**Example**:
```typescript
const prompt = await loadPrompt('wiki-generator', {
  repoUrl: 'https://github.com/user/repo',
  files: JSON.stringify(fileList)
});
```

## Developer Notes

### API Key Management

- The system accepts either `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`
- API keys are **not required** when `TEST_MODE=true` or when using CLI providers
- Always check `testMode` flag before making actual API calls to avoid unnecessary costs

### Test Mode

Setting `TEST_MODE=true`:
- Bypasses API key validation
- Provides placeholder API key (`test-mode-key`)
- Should be used with mock implementations to avoid actual LLM calls

### Environment Variable Fallbacks

Several variables support dual naming for flexibility:
- `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`
- `GITHUB_TOKEN` or `GH_TOKEN`
- `GITHUB_WIKI_URL` or `WIKI_REPO_URL`
- `GITHUB_WIKI_PATH` or `WIKI_REPO_PATH`

### Prompt Template Location

- **Development**: Prompts loaded from `src/prompts/`
- **Production**: Build script copies prompts to `dist/prompts/`
- Ensure the build script in `package.json` maintains this copy step

### Repository Mode Gotchas

- `fresh` mode **deletes** the local wiki directory on every run - use cautiously
- `incremental` mode is recommended for iterative development workflows
- `reuse-or-clone` mode can lead to stale content if upstream wiki changes frequently

### TypeScript Configuration

The `tsconfig.json` enforces strict type checking:
- All strict flags enabled (`strictNullChecks`, `strictFunctionTypes`, etc.)
- ES2022 target for modern JavaScript features
- Source maps and declarations generated for debugging

## Usage Examples

### Basic Configuration Loading

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();

console.log(`Using provider: ${config.llmProvider}`);
console.log(`Repository: ${config.repoUrl}`);
console.log(`Wiki path: ${config.wikiRepoPath}`);
```

### Conditional Logic Based on Provider

```typescript
const config = loadConfig();

if (config.llmProvider === 'agent-sdk') {
  // Use Agent SDK
  const agent = new Agent({ apiKey: config.apiKey });
} else {
  // Delegate to CLI
  const cliCommand = config.llmProvider === 'claude-cli' ? 'claude' : 'codex';
  // Execute CLI command...
}
```

### Loading and Using Prompts

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('wiki-generator', {
  repoUrl: config.repoUrl || 'unknown',
  timestamp: new Date().toISOString(),
  mode: config.incrementalDocs ? 'incremental' : 'full'
});

// Use prompt with LLM provider
const response = await agent.execute(prompt);
```

### Environment File Setup

```bash
# Minimal configuration for Agent SDK
ANTHROPIC_API_KEY=sk-ant-api03-...
REPO_URL=https://github.com/user/repo
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git

# CLI provider configuration
LLM_PROVIDER=claude-cli
REPO_URL=https://github.com/user/repo
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git

# Test mode (no API calls)
TEST_MODE=true
REPO_URL=https://github.com/user/repo
