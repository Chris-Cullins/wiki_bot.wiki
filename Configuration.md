# Configuration

## Repository Modes

- **`fresh`**: Clone wiki repository from scratch every run
- **`incremental`**: Update existing clone or create new if missing
- **`reuse-or-clone`**: Prefer existing checkout, clone only if necessary

## Important Functions/Classes

### `Config` Interface

Defines the complete configuration schema for the application:

```typescript
interface Config {
  apiKey: string;              // Anthropic API key (required for agent-sdk)
  baseURL?: string;            // Custom Anthropic API endpoint
  repoUrl?: string;            // GitHub repository URL for metadata
  repoPath?: string;           // Local path to scan
  githubToken?: string;        // PAT for wiki publishing
  wikiRepoUrl?: string;        // Git URL for wiki repository
  wikiRepoPath?: string;       // Local wiki checkout path
  wikiRepoBranch?: string;     // Target branch for commits
  wikiCommitMessage?: string;  // Custom commit message
  wikiRepoMode?: RepositoryMode;
  wikiRepoShallow?: boolean;   // Use shallow git clone
  testMode?: boolean;          // Skip real API calls
  incrementalDocs?: boolean;   // Reuse existing wiki content
  llmProvider: LlmProvider;    // 'agent-sdk' | 'claude-cli' | 'codex-cli'
}
```

### `loadConfig()`

**Location**: `src/config.ts:54`

Parses environment variables and returns a fully-populated `Config` object. Throws an error if required credentials are missing for the selected provider.

**Key Logic**:
- Normalizes provider aliases (`claude` → `claude-cli`, `anthropic` → `agent-sdk`)
- Allows `testMode` to bypass API key requirements
- Validates `RepositoryMode` enum values before assignment
- Checks multiple environment variable names for flexibility

### `loadPrompt(promptName, variables)`

**Location**: `src/prompt-loader.ts:11`

Loads prompt templates from `src/prompts/*.md` and injects runtime variables using `{{variableName}}` placeholder syntax.

**Parameters**:
- `promptName`: Filename without extension (e.g., `'system-prompt'`)
- `variables`: Key-value pairs for template substitution

**Returns**: String containing the fully-rendered prompt text

**Implementation Note**: Uses `__dirname` workaround for ES modules via `fileURLToPath(import.meta.url)`

## Developer Notes

### Environment Variable Precedence

When multiple environment variables serve the same purpose, the following precedence is applied:

| Purpose | Primary | Fallback |
|---------|---------|----------|
| API Key | `ANTHROPIC_AUTH_TOKEN` | `ANTHROPIC_API_KEY` |
| GitHub Token | `GITHUB_TOKEN` | `GH_TOKEN` |
| Wiki URL | `GITHUB_WIKI_URL` | `WIKI_REPO_URL` |
| Wiki Path | `GITHUB_WIKI_PATH` | `WIKI_REPO_PATH` |

### Provider Selection Gotchas

- Setting `LLM_PROVIDER=agent-sdk` but omitting `ANTHROPIC_API_KEY` will throw an error unless `TEST_MODE=true`
- CLI providers (`claude-cli`, `codex-cli`) assume the respective CLI tools are installed and authenticated externally
- Provider aliases are case-insensitive: `CLAUDE`, `claude`, and `Claude-CLI` all map to `claude-cli`

### Test Mode Behavior

When `TEST_MODE=true`:
- API key validation is bypassed (uses `'test-mode-key'` placeholder)
- Actual LLM API calls may be mocked (implementation-specific)
- Useful for CI/CD environments and cost-free testing

### TypeScript Configuration

The project uses strict TypeScript settings:
- `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes` all enabled
- ES2022 target with Node-style module resolution
- Source maps and declaration files generated for debugging

### Prompt Template System

Prompt files must reside in `src/prompts/` and use `.md` extension. The build script copies them to `dist/prompts/` to ensure runtime availability:

```json
"build": "tsc && mkdir -p dist/prompts && cp src/prompts/*.md dist/prompts/"
```

## Usage Examples

### Basic Configuration (Agent SDK)

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-xxxx
REPO_PATH=./my-project
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
GITHUB_TOKEN=ghp_xxxx
LLM_PROVIDER=agent-sdk
```

### CLI Provider Configuration

```bash
# .env
LLM_PROVIDER=claude-cli
REPO_PATH=/Users/dev/project
GITHUB_WIKI_URL=https://github.com/org/repo.wiki.git
GITHUB_TOKEN=ghp_yyyy
INCREMENTAL_DOCS=true
WIKI_REPO_MODE=reuse-or-clone
```

### Loading Configuration in Code

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Using provider: ${config.llmProvider}`);

if (config.testMode) {
  console.log('Running in test mode - API calls will be mocked');
}
```

### Using Prompt Loader

```typescript
import { loadPrompt } from './prompt-loader.js';

const systemPrompt = await loadPrompt('system-prompt', {
  repositoryName: 'wiki-bot',
  targetBranch: 'main'
});

// systemPrompt now contains rendered template with variables replaced
```

### Repository Mode Selection

```bash
# Start fresh every time (deletes existing wiki clone)
WIKI_REPO_MODE=fresh

# Incremental updates (faster, preserves git history)
WIKI_REPO_MODE=incremental

# Reuse existing or clone if missing (safest default)
WIKI_REPO_MODE=reuse-or-clone
