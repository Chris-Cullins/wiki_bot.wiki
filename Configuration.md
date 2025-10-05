# Configuration

## `loadConfig(): Config`

**Location**: `src/config.ts:44`

Primary configuration loader. Reads all environment variables, applies normalization, validates required fields, and returns complete configuration object. Throws error if API key is missing when `agent-sdk` provider is selected without test mode.

### `loadPrompt(promptName: string, variables?: Record<string, string>): Promise<string>`

**Location**: `src/prompt-loader.ts:10`

Asynchronously loads a prompt file and injects variables:

- **`promptName`**: Base filename without `.md` extension
- **`variables`**: Key-value pairs for template substitution
- **Returns**: Fully interpolated prompt string

Uses `__dirname` resolution to locate prompts relative to the compiled module.

## Developer Notes

### Environment Variable Precedence

Multiple variables may map to the same configuration field. The system checks in order:

- **API Key**: `ANTHROPIC_AUTH_TOKEN` → `ANTHROPIC_API_KEY` → test mode fallback
- **GitHub Token**: `GITHUB_TOKEN` → `GH_TOKEN`
- **Wiki URL**: `GITHUB_WIKI_URL` → `WIKI_REPO_URL`
- **Wiki Path**: `GITHUB_WIKI_PATH` → `WIKI_REPO_PATH`

### Test Mode Behavior

Setting `TEST_MODE=true` bypasses API key validation and should prevent actual LLM calls (implementation-dependent). Use for integration testing or dry runs.

### TypeScript Configuration

The project enforces strict type checking (`strict: true`) with additional flags:

- `noImplicitReturns`: All code paths must return values
- `noFallthroughCasesInSwitch`: Explicit break/return required
- `strictNullChecks`: Explicit null/undefined handling required

### Build Process Gotcha

Prompts are **not** automatically copied during `tsc` compilation. The build script explicitly copies `src/prompts/*.md` to `dist/prompts/` after TypeScript compilation. If you add new prompts, they'll be included automatically via the wildcard pattern.

### Module Resolution

The project uses ES2022 modules (`"type": "module"` in package.json). All imports must include `.js` extensions, even when importing `.ts` files:

```typescript
import type { RepositoryMode } from './github/git-repository-manager.js';
```

This is required for proper runtime resolution after TypeScript compilation.

## Usage Examples

### Basic Configuration Setup

```bash
# Minimum configuration for agent-sdk
ANTHROPIC_API_KEY=sk-ant-xxx...
REPO_PATH=/path/to/project
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
GITHUB_TOKEN=ghp_xxx...
```

### Using Claude CLI Provider

```bash
# Delegate to Claude CLI (no API key needed)
LLM_PROVIDER=claude-cli
REPO_PATH=/path/to/project
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
GITHUB_TOKEN=ghp_xxx...
```

### Incremental Documentation Mode

```bash
# Reuse existing wiki content and update incrementally
WIKI_REPO_MODE=incremental
INCREMENTAL_DOCS=true
```

### Loading Configuration in Code

```typescript
import { loadConfig } from './config.js';
import { loadPrompt } from './prompt-loader.js';

// Load configuration
const config = loadConfig();
console.log(`Using ${config.llmProvider} provider`);

// Load and interpolate prompt
const prompt = await loadPrompt('generate-home-page', {
  repoUrl: config.repoUrl || 'unknown',
  language: 'TypeScript'
});
```

### Test Mode for Development

```bash
# Skip API calls during development
TEST_MODE=true
LLM_PROVIDER=agent-sdk
# ... other config
