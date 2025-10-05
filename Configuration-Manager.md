### Configuration Parsing Logic

**API Key Resolution** (supports multiple naming conventions):
```typescript
const apiKey = process.env.ANTHROPIC_AUTH_TOKEN 
  || process.env.ANTHROPIC_API_KEY 
  || (testMode ? 'test-mode-key' : '');
```

**GitHub Token Resolution** (supports legacy `GH_TOKEN`):
```typescript
githubToken: process.env.GITHUB_TOKEN || process.env.GH_TOKEN
```

**Repository Mode Validation** (enum parsing with type safety):
```typescript
const rawMode = process.env.WIKI_REPO_MODE?.toLowerCase();
let wikiRepoMode: RepositoryMode | undefined;
if (rawMode === 'fresh' || rawMode === 'incremental' || rawMode === 'reuse-or-clone') {
  wikiRepoMode = rawMode;
}
```

**Boolean Parsing** (explicit string comparison):
```typescript
wikiRepoShallow: process.env.WIKI_REPO_SHALLOW === 'true',
testMode: process.env.TEST_MODE === 'true',
```

### Validation

The `loadConfig()` function performs minimal validation:

```typescript
if (!apiKey && !testMode) {
  throw new Error('ANTHROPIC_AUTH_TOKEN or ANTHROPIC_API_KEY environment variable is required');
}
```

This ensures the application fails fast on startup if critical configuration is missing, rather than failing later during API calls.

## Important Functions/Classes

### `loadConfig(): Config`

**Purpose:** Load and parse all configuration from environment variables

**Returns:** `Config` object with all application settings

**Throws:** Error if API key is missing in non-test mode

**Implementation Details:**
- Checks `TEST_MODE` first to determine if API key is required
- Uses `||` chaining for fallback resolution (e.g., multiple token names)
- Parses enum values with lowercase normalization and type guarding
- Returns `undefined` for optional fields when not provided (TypeScript handles this safely)

**Example:**
```typescript
const config = loadConfig();
console.log(`API Key: ${config.apiKey.substring(0, 10)}...`);
console.log(`Test Mode: ${config.testMode}`);
console.log(`Wiki URL: ${config.wikiRepoUrl || 'Not configured'}`);
```

### `Config` Interface

**Purpose:** Type-safe contract for application configuration

**Key Fields:**

- **`apiKey: string`** - Anthropic API credentials (required but can be dummy value in test mode)
- **`baseURL?: string`** - Optional custom Anthropic API endpoint (for proxies or enterprise deployments)
- **`repoUrl?: string`** - GitHub repository URL (informational, not currently used for cloning)
- **`repoPath?: string`** - Local filesystem path to the repository to document
- **`githubToken?: string`** - Personal access token for GitHub API and git operations
- **`wikiRepoUrl?: string`** - Git URL for the wiki repository (e.g., `https://github.com/user/repo.wiki.git`)
- **`wikiRepoPath?: string`** - Local directory for wiki checkout (defaults to `.wiki` in repo root)
- **`wikiRepoBranch?: string`** - Branch to push wiki updates to (defaults to `master`)
- **`wikiCommitMessage?: string`** - Custom commit message for wiki updates
- **`wikiRepoMode?: RepositoryMode`** - Repository management strategy (`fresh`, `incremental`, `reuse-or-clone`)
- **`wikiRepoShallow?: boolean`** - Use shallow git clone for faster initial setup
- **`testMode?: boolean`** - Enable test mode to skip Agent SDK calls and use mock responses

## Developer Notes

### Configuration Best Practices

1. **Never commit `.env` files**
   - The `.env` file contains sensitive API keys and tokens
   - Always add `.env` to `.gitignore`
   - Use `.env.example` (without real credentials) as a template for developers

2. **Use `.env` for local development only**
   - The `dotenv` package is designed for development environments
   - Production deployments should set environment variables through platform-specific mechanisms (AWS Lambda environment variables, Docker secrets, GitHub Actions secrets, etc.)

3. **Test mode for development**
   - Set `TEST_MODE=true` to avoid API charges during development
   - Test mode uses mock responses from `src/mock-agent-sdk.ts` instead of calling the Anthropic API
   - API key validation is skipped in test mode (uses dummy key `'test-mode-key'`)

4. **Multiple naming conventions supported**
   - `ANTHROPIC_AUTH_TOKEN` (Agent SDK convention) or `ANTHROPIC_API_KEY` (standard SDK convention)
   - `GITHUB_TOKEN` (standard) or `GH_TOKEN` (legacy GitHub Actions default)
   - `GITHUB_WIKI_URL` (explicit) or `WIKI_REPO_URL` (shorter alternative)
   - `GITHUB_WIKI_PATH` (explicit) or `WIKI_REPO_PATH` (shorter alternative)

### Common Gotchas

1. **Repository mode validation is case-sensitive after normalization**
   - The code calls `.toLowerCase()` on the input, so `WIKI_REPO_MODE=FRESH` works
   - However, only exact matches to `'fresh'`, `'incremental'`, or `'reuse-or-clone'` are accepted
   - Invalid values silently default to `undefined`, which causes `GitRepositoryManager` to use its default mode

2. **Boolean parsing requires exact string match**
   - Environment variables are always strings in Node.js
   - The code checks for `=== 'true'` (case-sensitive string comparison)
   - Values like `'1'`, `'yes'`, `'TRUE'`, or `'True'` will NOT activate boolean flags
   - Missing environment variables are `undefined`, which is falsy (correct behavior)

3. **Path resolution happens in `src/index.ts`, not `loadConfig()`**
   - `config.repoPath` is the raw environment variable value (may be `undefined`)
   - The fallback to `process.cwd()` happens in `main()`: `const repoPath = config.repoPath || process.cwd();`
   - This design keeps `loadConfig()` simple and pure (no side effects or filesystem calls)

4. **Missing wiki configuration is valid**
   - If `wikiRepoUrl` is not provided, the application generates documentation but doesn't write it to a wiki
   - This is intentional to support local-only documentation generation
   - The code checks `if (!wikiWriter)` and skips wiki writing gracefully

5. **Agent SDK environment variable propagation**
   - The Agent SDK reads `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_BASE_URL` from environment variables
   - Even though `loadConfig()` reads these into the `config` object, the code must write them back to `process.env` for the Agent SDK to find them
   - This happens in `src/index.ts` after loading configuration

### Type Safety

The project uses strict TypeScript configuration (`tsconfig.json`):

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

This prevents configuration-related bugs at compile time:
- All `Config` fields must be explicitly typed
- Optional fields are marked with `?` and typed as `Type | undefined`
- Functions must handle `undefined` values explicitly
- No implicit `any` types allowed

### Security Considerations

1. **API keys in logs**
   - Never log the full `config.apiKey` value
   - Use `config.apiKey.substring(0, 10)` or `config.apiKey ? '***' : 'not set'` for debugging

2. **Token exposure in error messages**
   - The validation error message does NOT include the actual token value
   - Avoid passing `config` objects to external logging services without sanitization

3. **Wiki token permissions**
   - The `githubToken` needs write access to the wiki repository
   - Use fine-grained GitHub personal access tokens with minimal scope (only wiki access)
   - For GitHub Actions, use `secrets.GITHUB_TOKEN` which has automatic repo access

## Usage Examples

### Basic Development Setup

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-yourkeyhere
REPO_PATH=.
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
WIKI_REPO_MODE=incremental
```

```typescript
// src/index.ts
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Working directory: ${config.repoPath || process.cwd()}`);
console.log(`Wiki configured: ${config.wikiRepoUrl ? 'Yes' : 'No'}`);
```

### Test Mode for Development

```bash
# .env
TEST_MODE=true
REPO_PATH=.
```

```typescript
const config = loadConfig();
const queryFn = config.testMode ? createMockQuery() : query;
console.log(`Using ${config.testMode ? 'mock' : 'real'} Agent SDK`);
```

This configuration skips API calls and doesn't require an API key, perfect for testing application logic without incurring API costs.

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
        run: npm start
```

### Custom API Endpoint

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-yourkeyhere
ANTHROPIC_BASE_URL=https://custom-proxy.example.com
```

Useful for enterprise deployments with API proxies or custom Anthropic API endpoints.

### Shallow Clone for CI

```bash
# .env
WIKI_REPO_SHALLOW=true
WIKI_REPO_MODE=fresh
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
```

Reduces clone time in CI environments by using `git clone --depth 1`.

### Local-Only Documentation Generation

```bash
# .env
ANTHROPIC_API_KEY=sk-ant-api03-yourkeyhere
REPO_PATH=/path/to/repo
# No GITHUB_WIKI_URL - documentation generated but not written to wiki
```

```typescript
const config = loadConfig();
const wikiWriter = config.wikiRepoUrl
  ? new GitHubWikiWriter({ /* ... */ })
  : undefined;

// Later in code:
if (!wikiWriter) {
  console.log('No wiki configured, documentation generated locally only');
}
```

### Programmatic Configuration (for testing)

```typescript
// Override environment variables before loading config
process.env.TEST_MODE = 'true';
process.env.REPO_PATH = '/tmp/test-repo';
process.env.WIKI_REPO_MODE = 'fresh';

const config = loadConfig();
assert(config.testMode === true);
assert(config.repoPath === '/tmp/test-repo');
assert(config.wikiRepoMode === 'fresh');
