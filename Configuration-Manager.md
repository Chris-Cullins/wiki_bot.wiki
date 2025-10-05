# Configuration Manager

## Security Considerations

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
```

## Implementation Details

### Query Function Factory (`src/query-factory.ts:7`)

The `createQueryFunction` factory selects the appropriate LLM provider based on configuration:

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

**Provider-Specific Behaviors:**

- **`agent-sdk`** — Direct API calls using `@anthropic-ai/claude-agent-sdk`.
- **`claude-cli`** — Spawns `claude -p` subprocess and streams stdout.
- **`codex-cli`** — Spawns `codex exec --json -` and parses JSONL output for `agent_message` types.

### Environment Variable Injection (`src/index.ts:22-33`)

When using `agent-sdk` or `claude-cli`, the main application ensures that credentials are available to subprocesses:

```typescript
if (config.llmProvider !== 'codex-cli' && config.llmProvider !== 'claude-cli') {
  if (config.apiKey && !process.env.ANTHROPIC_API_KEY) {
    process.env.ANTHROPIC_API_KEY = config.apiKey;
  }
  if (config.apiKey && !process.env.ANTHROPIC_AUTH_TOKEN) {
    process.env.ANTHROPIC_AUTH_TOKEN = config.apiKey;
  }
  if (config.baseURL && !process.env.ANTHROPIC_BASE_URL) {
    process.env.ANTHROPIC_BASE_URL = config.baseURL;
  }
}
