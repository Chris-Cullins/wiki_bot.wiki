# Configuration Manager

## Prompt Template Resolution

The `loadPrompt()` function:
1. Resolves `__dirname` using `fileURLToPath(import.meta.url)` (required for ES modules)
2. Constructs path: `dist/prompts/{promptName}.md`
3. Reads file contents
4. Replaces `{{variableName}}` placeholders with provided values using regex
5. Returns fully-rendered string

Build process ensures prompts are copied from `src/prompts/` to `dist/prompts/` via the npm build script.

## Important Functions/Classes

### `Config` Interface

**Location**: `src/config.ts:8`

Central configuration schema defining all application settings:

```typescript
interface Config {
  apiKey: string;              // Anthropic API key (agent-sdk only)
  baseURL?: string;            // Custom API endpoint
  repoUrl?: string;            // GitHub repo URL for metadata
  repoPath?: string;           // Local directory to scan
  githubToken?: string;        // PAT for wiki commits
  wikiRepoUrl?: string;        // Git remote for wiki
  wikiRepoPath?: string;       // Local wiki checkout directory
  wikiRepoBranch?: string;     // Target branch for pushes
  wikiCommitMessage?: string;  // Custom commit message
  wikiRepoMode?: RepositoryMode; // fresh | incremental | reuse-or-clone
  wikiRepoShallow?: boolean;   // Use shallow git clone
  testMode?: boolean;          // Bypass API calls
  incrementalDocs?: boolean;   // Reuse existing wiki pages
  llmProvider: LlmProvider;    // agent-sdk | claude-cli | codex-cli
}
```

### `loadConfig()`

**Location**: `src/config.ts:54`

Parses environment variables and returns populated `Config` object. Throws error if required credentials are missing.

**Validation Logic**:
- API key required only when `llmProvider === 'agent-sdk'` and `testMode !== true`
- Repository mode validated against `'fresh' | 'incremental' | 'reuse-or-clone'`
- Provider aliases normalized to canonical names

**Environment Variable Precedence**:

| Purpose | Primary | Fallback |
|---------|---------|----------|
| API Key | `ANTHROPIC_AUTH_TOKEN` | `ANTHROPIC_API_KEY` |
| GitHub Token | `GITHUB_TOKEN` | `GH_TOKEN` |
| Wiki URL | `GITHUB_WIKI_URL` | `WIKI_REPO_URL` |
| Wiki Path | `GITHUB_WIKI_PATH` | `WIKI_REPO_PATH` |

### `loadPrompt(promptName, variables)`

**Location**: `src/prompt-loader.ts:11`

Loads prompt templates from `src/prompts/` directory and performs variable substitution.

**Parameters**:
- `promptName` (string): Filename without `.md` extension
- `variables` (Record<string, string>): Key-value pairs for template placeholders

**Returns**: `Promise<string>` containing rendered prompt text

**Template Syntax**: Uses `{{variableName}}` placeholders replaced via regex

## Developer Notes

### Repository Modes

- **`fresh`**: Deletes and re-clones wiki repository on every run. Slowest but guarantees clean state.
- **`incremental`**: Updates existing clone with `git pull` or creates new if missing. Recommended for most workflows.
- **`reuse-or-clone`**: Uses existing checkout without updates, clones only if directory doesn't exist. Fastest but may miss upstream changes.

### Test Mode Behavior

Setting `TEST_MODE=true`:
- Bypasses API key validation (uses placeholder `'test-mode-key'`)
- Intended for CI/CD pipelines and cost-free development
- Implementation-specific: actual API mocking depends on consumer code

### Provider Gotchas

**Agent SDK**:
- Requires valid `ANTHROPIC_API_KEY` unless `TEST_MODE=true`
- Uses official Anthropic SDK with full API feature support

**Claude CLI**:
- Assumes `claude` command is installed and authenticated separately
- Does not validate API credentials in configuration layer
- May respect `CLAUDE_SETTINGS_JSON` environment variable for config overrides

**Codex CLI**:
- Assumes `codex` command is installed and configured
- May use `CODEX_PROFILE` for profile selection

### TypeScript Configuration

Strict mode enabled with:
- `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`
- ES2022 target with Node16 module resolution
- Source maps and declaration files generated for debugging
- `type: "module"` in `package.json` enables native ESM support

### Build Process

The npm build script ensures prompts are available at runtime:

```json
"build": "tsc && mkdir -p dist/prompts && cp src/prompts/*.md dist/prompts/"
```

**Critical**: Forgetting to copy prompts will cause runtime errors when `loadPrompt()` attempts to read non-existent files.

## Usage Examples

### Basic Agent SDK Setup

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxx
REPO_PATH=/Users/dev/my-project
GITHUB_WIKI_URL=https://github.com/myorg/myrepo.wiki.git
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxx
LLM_PROVIDER=agent-sdk
WIKI_REPO_MODE=incremental
```

### Claude CLI Setup

```bash
# .env
LLM_PROVIDER=claude-cli
REPO_PATH=./src
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
GITHUB_TOKEN=ghp_yyyyyyyyyyyyyyyy
INCREMENTAL_DOCS=true
WIKI_REPO_MODE=reuse-or-clone
WIKI_REPO_SHALLOW=true
```

### Loading Configuration in Code

```typescript
import { loadConfig } from './config.js';

try {
  const config = loadConfig();
  console.log(`Provider: ${config.llmProvider}`);
  console.log(`Target: ${config.repoPath || process.cwd()}`);
  
  if (config.testMode) {
    console.warn('Running in TEST MODE - API calls mocked');
  }
} catch (error) {
  console.error('Configuration error:', error.message);
  process.exit(1);
}
```

### Using Prompt Templates

```typescript
import { loadPrompt } from './prompt-loader.js';

// Load system prompt with variables
const systemPrompt = await loadPrompt('system-prompt', {
  repositoryName: 'wiki-bot',
  targetBranch: 'main',
  timestamp: new Date().toISOString()
});

// Load area analysis prompt
const areaPrompt = await loadPrompt('area-analysis', {
  areaName: 'Authentication',
  fileList: 'auth.ts, oauth.ts, session.ts'
});
```

### Conditional Logic Based on Provider

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();

if (config.llmProvider === 'agent-sdk') {
  // Use Anthropic SDK client
  const client = new Anthropic({ apiKey: config.apiKey });
} else if (config.llmProvider === 'claude-cli') {
  // Spawn CLI process
  const result = await spawnClaude('prompt.md');
} else {
  // Handle codex-cli
  const result = await spawnCodex('prompt.md');
}
```

### Custom Repository Modes

```typescript
import { loadConfig } from './config.js';
import { setupRepository } from './github/git-repository-manager.js';

const config = loadConfig();

// Repository manager respects wikiRepoMode setting
const wikiRepo = await setupRepository({
  url: config.wikiRepoUrl!,
  localPath: config.wikiRepoPath!,
  mode: config.wikiRepoMode || 'reuse-or-clone',
  shallow: config.wikiRepoShallow || false
});

console.log(`Wiki ready at: ${wikiRepo.path}`);
