### Validation

`loadConfig()` enforces credential availability only when needed:
```typescript
const requiresAnthropicKey = llmProvider !== 'codex-cli';
if (!apiKey && !testMode && requiresAnthropicKey) {
  throw new Error('ANTHROPIC_AUTH_TOKEN or ANTHROPIC_API_KEY environment variable is required');
}
```

This ensures the application fails fast when Anthropic credentials are required (Agent SDK or Claude CLI runs) while allowing credential-free operation for the Codex CLI or explicit test mode.

## Important Functions/Classes

### `loadConfig(): Config`

**Purpose:** Load and normalize environment-driven configuration for the entire bot.

**Returns:** A fully typed `Config` object.

**Throws:** Error when Anthropic credentials are required but missing.

**Implementation Details:**
- Normalizes `LLM_PROVIDER` to a supported `LlmProvider` union and accepts shorthand aliases (`claude`, `codex`, `anthropic`).
- Determines whether Anthropic credentials are required based on the selected provider (`codex-cli` bypasses the check).
- Reuses consistent `||` fallback chains for environment variable aliases (tokens, wiki paths, repo URLs).
- Parses enum-like and boolean environment variables with lowercase normalization and strict string equality.
- Surfaces optional fields as `undefined`, keeping the function pure and side-effect free.

**Example:**
```typescript
const config = loadConfig();
console.log(`Provider: ${config.llmProvider}`);
console.log(`Test Mode: ${config.testMode}`);
console.log(`Incremental Docs: ${config.incrementalDocs}`);
```

### `Config` Interface

**Purpose:** Provide a strongly typed contract for configuration consumers.

**Key Fields:**
- **`apiKey: string`** — Anthropic credentials or `'test-mode-key'` when `TEST_MODE=true`.
- **`baseURL?: string`** — Optional Anthropic API endpoint override.
- **`repoUrl?: string` / `repoPath?: string`** — Metadata and source location for the repository under analysis.
- **`githubToken?: string`** — Credentials for wiki pushes (accepts `GITHUB_TOKEN` or `GH_TOKEN`).
- **`wikiRepoUrl?: string`, `wikiRepoPath?: string`, `wikiRepoBranch?: string`, `wikiCommitMessage?: string`** — GitHub wiki publishing options.
- **`wikiRepoMode?: RepositoryMode`** — Strategy for preparing the wiki checkout (`fresh`, `incremental`, `reuse-or-clone`).
- **`wikiRepoShallow?: boolean`** — Enables shallow clones for faster CI setups.
- **`testMode?: boolean`** — Routes prompts through the mock Agent SDK and relaxes credential checks.
- **`incrementalDocs?: boolean`** — Opts into reading existing wiki pages for incremental updates.
- **`llmProvider: LlmProvider`** — Selected LLM runtime (`agent-sdk`, `claude-cli`, or `codex-cli`).

## Developer Notes

### Configuration Best Practices

1. **Never commit `.env` files**
   - `.env` often contains live Anthropic and GitHub credentials.
   - Track `.env.example` instead and keep `.env` git-ignored.

2. **Use `.env` for local development only**
   - Production deployments should rely on secure environment variable injection (e.g., GitHub Secrets, Docker secrets, AWS environment settings).

3. **Test mode for development**
   - Set `TEST_MODE=true` to exercise the workflow without hitting external APIs.
   - Automatically substitutes a dummy key and uses `src/mock-agent-sdk.ts`.

4. **Multiple naming conventions supported**
   - Anthropic credentials: `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`.
   - GitHub tokens: `GITHUB_TOKEN` or `GH_TOKEN`.
   - Wiki locations: `GITHUB_WIKI_URL`/`WIKI_REPO_URL`, `GITHUB_WIKI_PATH`/`WIKI_REPO_PATH`.

5. **Pick the right LLM provider**
   - `LLM_PROVIDER=agent-sdk` (default) streams through the SDK.
   - `LLM_PROVIDER=claude-cli` shells out to the Claude CLI; still requires Anthropic credentials.
  - `LLM_PROVIDER=codex-cli` shells out to the Codex CLI and is the only mode that skips the Anthropic API key requirement.
   - Shorthand aliases (`claude`, `codex`, `anthropic`) map to the same providers.

### Common Gotchas

1. **Repository mode validation requires exact matches after normalization**
   - `WIKI_REPO_MODE=FRESH` is accepted, but any value outside the supported set becomes `undefined`, letting downstream defaults apply.

2. **Boolean parsing uses strict equality**
   - Only the literal string `'true'` enables the flag. Any other value (including `'True'`, `'1'`, `'yes'`) is treated as `false`.

3. **Path resolution remains a caller concern**
   - `config.repoPath` reflects the raw environment value. `src/index.ts` falls back to `process.cwd()` when absent.

4. **Missing wiki configuration is acceptable**
   - Lack of `wikiRepoUrl` disables publishing but still allows local documentation generation.

5. **LLM provider aliases can mask typos**
   - Unsupported `LLM_PROVIDER` values silently fall back to `'agent-sdk'`. Double-check the value if you expect CLI execution but see SDK logging.

6. **Incremental docs require both the flag and readable wiki checkout**
   - `INCREMENTAL_DOCS=true` enables reuse, but the wiki writer must also be configured so the bot can fetch existing pages.

### Type Safety

The strict TypeScript configuration (`tsconfig.json`) prevents many configuration mistakes:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

- Optional properties (`?`) are always treated as `Type | undefined`.
- Consumers must handle the presence or absence of optional configuration fields explicitly.
- Return types guard against unhandled branches in configuration logic.

### Security Considerations

1. **API keys in logs**
   - Avoid printing full credential values. When debugging, truncate or mask (`config.apiKey ? '***' : 'not set'`).

2. **Token exposure in error messages**
   - Validation errors never echo secrets. Maintain that pattern when adding new validation.

3. **Wiki token permissions**
   - Request the narrowest GitHub token scope needed (wiki write access). For CI, `secrets.GITHUB_TOKEN` usually suffices.

4. **Local CLI providers still need secure setup**
   - Claude/Codex CLI binaries should be installed from trusted sources and run in controlled environments.

## Usage Examples

### Basic Development Setup

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-yourkeyhere
REPO_PATH=.
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
WIKI_REPO_MODE=incremental
LLM_PROVIDER=agent-sdk
INCREMENTAL_DOCS=true
```

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Provider: ${config.llmProvider}`);
console.log(`Wiki configured: ${config.wikiRepoUrl ? 'Yes' : 'No'}`);
```

### Test Mode for Development

```bash
# .env
TEST_MODE=true
LLM_PROVIDER=codex
REPO_PATH=.
```

```typescript
const config = loadConfig();
const queryFn = createQueryFunction(config);
console.log(`Using ${config.testMode ? 'mock' : config.llmProvider} provider`);
```

This configuration exercises the workflow without real API usage and bypasses Anthropic credentials altogether.

### Production Deployment (GitHub Actions)

```yaml
# .github/workflows/wiki-update.yml
name: Update Wiki
on: [push]
jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Generate Wiki
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          REPO_URL: ${{ github.repository }}
          GITHUB_WIKI_URL: https://github.com/${{ github.repository }}.wiki.git
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          WIKI_REPO_MODE: fresh
          LLM_PROVIDER: agent-sdk
        run: npm start
```

### CLI-Based Generation Without Anthropic Credentials

```bash
# .env
LLM_PROVIDER=codex-cli
REPO_PATH=/path/to/repo
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
```

This setup shells out to the Codex CLI, allowing environments where Anthropic credentials are unavailable but the Codex binary is installed.

### Shallow Clone for CI

```bash
# .env
WIKI_REPO_SHALLOW=true
WIKI_REPO_MODE=fresh
INCREMENTAL_DOCS=false
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
```

### Local-Only Documentation Generation

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-yourkeyhere
REPO_PATH=/path/to/repo
LLM_PROVIDER=claude
# No wiki variables => documentation generated locally only
```

```typescript
const config = loadConfig();
const wikiWriter = config.wikiRepoUrl
  ? new GitHubWikiWriter({ /* ... */ })
  : undefined;

if (!wikiWriter) {
  console.log('No wiki configured; documentation stays local.');
}
```

### Programmatic Configuration (for testing)

```typescript
process.env.TEST_MODE = 'true';
process.env.REPO_PATH = '/tmp/test-repo';
process.env.WIKI_REPO_MODE = 'fresh';
process.env.LLM_PROVIDER = 'codex';

const config = loadConfig();
assert(config.testMode === true);
assert(config.repoPath === '/tmp/test-repo');
assert(config.wikiRepoMode === 'fresh');
assert(config.llmProvider === 'codex-cli');
