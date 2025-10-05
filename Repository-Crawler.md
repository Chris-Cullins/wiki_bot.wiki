# Repository Crawler

## `RepoCrawler.crawl(repoPath: string): Promise<FileNode>`

**Purpose**: Public entry point to start crawling from a repository path.

**Returns**: Root `FileNode` representing the entire repository structure.

### `RepoCrawler.getFilePaths(tree: FileNode): string[]`

**Purpose**: Extract a flat list of all file paths from a tree structure.

**Algorithm**: Depth-first traversal that collects paths from file nodes only.

**Returns**: Array of relative file paths.

### `createQueryFunction(config: Config): QueryFunction`

**Purpose**: Factory that returns the appropriate query function based on LLM provider configuration.

**Supported providers**:
- `agent-sdk`: Direct Anthropic Agent SDK integration
- `claude-cli`: Spawns `claude` CLI with custom system prompt
- `codex-cli`: Spawns `codex exec` and parses JSON output
- `test-mode`: Returns mock query for testing without API calls

### `GitRepositoryManager.prepare(): Promise<void>`

**Purpose**: Prepares the git repository according to the configured mode.

**Modes**:
- `fresh`: Cleans existing repo and clones fresh
- `incremental`: Updates existing or clones if missing
- `reuse-or-clone`: Uses existing repo as-is or clones if missing

## Developer Notes

### Ignored Paths

The default ignored paths are hardcoded in a Set:
```typescript
'node_modules', '.git', 'dist', 'build', '.next', 'coverage', '.cache'
```

To modify this list, you must edit the `RepoCrawler` class constructor. Consider making this configurable via `Config` for more flexibility.

### Path Handling

- All paths are relative to the repository root for portability
- The special "root" name is used for the top-level directory
- Paths use forward slashes (`/`) even on Windows thanks to Node's `path` module

### Performance Considerations

- **Large repositories**: The crawler loads the entire tree into memory. For monorepos with 100k+ files, consider implementing streaming or pagination.
- **Symbolic links**: Currently not handled specially; they're treated as regular files/directories via `stat()`.
- **Parallel I/O**: Directory entries are processed sequentially. For better performance on large directories, consider using `Promise.all()` for parallel stat checks.

### Error Handling

- Missing directories or permission errors will propagate as rejected promises
- The caller (usually `main()` in `index.ts`) should handle errors appropriately
- No retry logic is implemented for transient filesystem errors

### Git Repository Modes

When working with wiki repositories:
- Use `fresh` mode in CI environments to ensure clean state
- Use `incremental` for local development to preserve uncommitted work
- Use `reuse-or-clone` for debugging when you want to manually inspect the repo

## Usage Examples

### Basic Repository Crawling

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');
const filePaths = crawler.getFilePaths(tree);

console.log(`Found ${filePaths.length} files`);
```

### Creating Query Functions

```typescript
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const queryFn = createQueryFunction(config);

// Use the query function
const query = queryFn({ 
  prompt: 'Analyze this code...',
  options: { /* provider-specific */ }
});

for await (const message of query) {
  console.log(message.content);
}
```

### Git Repository Management

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
  shallow: true
});

await manager.prepare(); // Clone or update
const hasChanges = await manager.commit('Update docs');
if (hasChanges) {
  await manager.push();
}
```

### Loading Configuration

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Using provider: ${config.llmProvider}`);
console.log(`Test mode: ${config.testMode}`);
console.log(`Incremental docs: ${config.incrementalDocs}`);
