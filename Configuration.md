### `Config` Interface

TypeScript interface defining all available configuration options with clear documentation comments.

**Required fields:**
- `apiKey`: Anthropic API credentials (skipped in test mode)

**Optional fields:**
- API configuration: `baseURL`
- Repository settings: `repoUrl`, `repoPath`
- GitHub wiki settings: `githubToken`, `wikiRepoUrl`, `wikiRepoPath`, `wikiRepoBranch`, `wikiCommitMessage`
- Operational modes: `wikiRepoMode`, `wikiRepoShallow`, `testMode`

## Developer Notes

### Configuration Best Practices

1. **Never commit `.env` files**: The `.env` file contains sensitive credentials and is gitignored. Use `.env.example` or document environment variables in README.md

2. **Use `.env` for local development**: The `dotenv` package only loads `.env` in development. Production deployments should set environment variables through their hosting platform

3. **Test mode for development**: Enable `TEST_MODE=true` to avoid API charges during development. This uses mock responses instead of calling the Anthropic API

4. **Multiple naming conventions**: The configuration system supports both `ANTHROPIC_AUTH_TOKEN` (Agent SDK convention) and `ANTHROPIC_API_KEY` (standard Anthropic SDK convention) for flexibility

### Common Gotchas

1. **Repository mode validation**: Only lowercase values (`'fresh'`, `'incremental'`, `'reuse-or-clone'`) are accepted. Invalid values silently default to `undefined`, falling back to the default mode in `GitRepositoryManager`

2. **Boolean parsing**: Environment variables are strings. The code checks for exact string match `'true'` (e.g., `process.env.TEST_MODE === 'true'`). Values like `'1'`, `'yes'`, or `'TRUE'` will not activate boolean flags

3. **Path resolution**: The `repoPath` defaults to `process.cwd()` in `src/index.ts`, not in `loadConfig()`. The configuration only stores the raw environment variable value

4. **Missing wiki configuration**: If `wikiRepoUrl` is not provided, the application generates documentation but skips writing to a wiki. This is valid for local-only documentation generation

### Type Safety

The strict TypeScript configuration (`tsconfig.json`) enforces:
- `strict: true` - All strict mode checks enabled
- `noImplicitAny: true` - Explicit typing required
- `strictNullChecks: true` - Null/undefined must be explicitly handled
- `noImplicitReturns: true` - All code paths must return values

This prevents configuration-related bugs at compile time.

## Usage Examples

### Basic Development Setup

```bash
# .env file
ANTHROPIC_API_KEY=sk-ant-api03-...
REPO_PATH=.
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
WIKI_REPO_MODE=incremental
```

```typescript
// src/index.ts
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Working directory: ${config.repoPath || process.cwd()}`);
```

### Test Mode for Development

```bash
# .env file
TEST_MODE=true
REPO_PATH=.
```

This configuration skips API calls and doesn't require an API key, perfect for testing the application logic without incurring API costs.

### Production Deployment

Set environment variables directly in your hosting platform (e.g., GitHub Actions secrets, AWS Lambda environment variables):

```yaml
# GitHub Actions example
env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  REPO_URL: ${{ github.repository }}
  GITHUB_WIKI_URL: https://github.com/${{ github.repository }}.wiki.git
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  WIKI_REPO_MODE: fresh
```

### Custom API Endpoint

```bash
# .env file
ANTHROPIC_API_KEY=sk-ant-api03-...
ANTHROPIC_BASE_URL=https://custom-proxy.example.com
```

Useful for enterprise deployments with API proxies or custom Anthropic API endpoints.

### Shallow Clone for CI

```bash
# .env file
WIKI_REPO_SHALLOW=true
WIKI_REPO_MODE=fresh
