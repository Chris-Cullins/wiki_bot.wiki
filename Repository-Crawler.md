# Repository Crawler

## LLM Provider Abstraction

`createQueryFunction()` returns provider-specific implementations that all conform to the `QueryFunction` interface:

- **agent-sdk**: Direct SDK calls via `@anthropic-ai/claude-agent-sdk`
- **claude-cli**: Spawns `claude -p` subprocess with custom system prompt
- **codex-cli**: Spawns `codex exec --json -` and parses JSON output stream

All providers return async generators yielding `{ type: 'assistant', content: string }` messages.

### Git Repository Management

`GitRepositoryManager` handles three repository modes:

- **fresh**: Deletes existing repo and clones clean copy
- **incremental**: Updates existing repo or clones if missing
- **reuse-or-clone**: Clones only if repo doesn't exist, otherwise uses as-is

The manager validates repository state before destructive operations and provides authenticated URL construction for GitHub tokens.

## Important Functions/Classes

### `RepoCrawler.crawl(repoPath: string): Promise<FileNode>`

Entry point for repository scanning. Returns the root `FileNode` with complete tree structure.

**Example return value:**
```typescript
{
  name: 'root',
  path: '.',
  type: 'directory',
  children: [
    { name: 'src', path: 'src', type: 'directory', children: [...] },
    { name: 'README.md', path: 'README.md', type: 'file' }
  ]
}
```

### `RepoCrawler.getFilePaths(tree: FileNode): string[]`

Extracts flat list of all file paths from a tree structure. Used to generate file listings for LLM prompts.

**Location**: src/repo-crawler.ts:83

### `GitRepositoryManager.prepare(): Promise<void>`

Prepares repository according to configured mode. Handles cloning, updating, or reusing existing repositories.

**Location**: src/github/git-repository-manager.ts:60

### `GitRepositoryManager.status(): Promise<RepositoryStatus>`

Returns comprehensive repository state including branch, uncommitted changes, and sync status with remote.

**Location**: src/github/git-repository-manager.ts:87

### `createQueryFunction(config: Config, repoPath: string): QueryFunction`

Factory that returns the appropriate LLM query implementation. Enables swapping providers without changing calling code.

**Location**: src/query-factory.ts:17

## Developer Notes

### Ignore Patterns

The default ignore list in `RepoCrawler` covers common Node.js artifacts:
- `node_modules`, `.git`, `dist`, `build`, `.next`, `coverage`, `.cache`

**Gotcha**: The ignore list is path-segment based, not glob-based. A path segment like `node_modules` anywhere in the tree will be skipped, not just at the root.

### CLI Provider Requirements

When using `claude-cli` or `codex-cli`, ensure:
1. The binary is installed and on `PATH`
2. Authentication is configured (varies by tool)
3. The tool supports non-interactive execution

**Error handling**: Both CLI adapters detect `ENOENT` errors and provide helpful messages when the command is not found.

### Git Authentication

`GitRepositoryManager` supports token-based authentication by injecting credentials into HTTPS URLs:

```typescript
// https://github.com/user/repo.git
// becomes
// https://x-access-token:TOKEN@github.com/user/repo.git
```

**Security note**: Git commands containing URLs are sanitized before error logging to prevent token leakage.

### Environment Variable Aliases

Configuration supports multiple variable names for convenience:
- `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`
- `GITHUB_TOKEN` or `GH_TOKEN`
- `LLM_PROVIDER=claude` normalized to `claude-cli`
- `LLM_PROVIDER=anthropic` normalized to `agent-sdk`

### Repository Mode Selection

Choose the appropriate mode for your use case:

- **fresh**: CI/CD pipelines where clean state is required
- **incremental**: Development workflows with frequent updates
- **reuse-or-clone**: Local development with manual git management

## Usage Examples

### Basic Repository Scan

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');
const allFiles = crawler.getFilePaths(tree);

console.log(`Found ${allFiles.length} files`);
```

### Loading Configuration

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Using LLM provider: ${config.llmProvider}`);

if (config.testMode) {
  console.log('Running in test mode - no API calls will be made');
}
```

### Managing a Wiki Repository

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './wiki-checkout',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
});

await manager.prepare();
const status = await manager.status();

if (!status.clean) {
  console.log('Uncommitted changes:', status.uncommittedChanges);
}
```

### Creating an LLM Query Function

```typescript
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const query = createQueryFunction(config, '/path/to/repo');

const stream = query({ 
  prompt: 'Analyze this repository structure' 
});

for await (const message of stream) {
  console.log(message.content);
}
