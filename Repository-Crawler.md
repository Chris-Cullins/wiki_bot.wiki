# Repository Crawler

## Important Functions/Classes

### `RepoCrawler.crawl(repoPath: string): Promise<FileNode>`

Primary entry point for repository scanning.

**Parameters:**
- `repoPath`: Absolute path to repository root

**Returns:** Root `FileNode` with complete tree structure

**Side effects:** Performs synchronous filesystem I/O via `fs/promises`

### `RepoCrawler.getFilePaths(tree: FileNode): string[]`

Extracts flat file list from hierarchical tree.

**Algorithm:** Depth-first traversal collecting only file-type nodes

**Returns:** Array of relative paths (e.g., `["src/index.ts", "package.json"]`)

### `createQueryFunction(config: Config, repoPath: string): QueryFunction`

Factory that returns appropriate query function based on `config.llmProvider`.

**Special handling:**
- Claude CLI receives repository path for context injection
- Agent SDK requires `ANTHROPIC_API_KEY` environment variable
- Test mode returns deterministic mock responses

**Returns:** Async generator function matching the `Query` interface

### `GitRepositoryManager.prepare(): Promise<void>`

Mode-aware repository initialization.

**Behavior by mode:**
- `fresh`: Always clones fresh copy (deletes existing)
- `incremental`: Updates existing or clones if missing (throws if dirty)
- `reuse-or-clone`: Non-destructive; clones only if absent

**Throws:** Error if incremental mode detects uncommitted changes

### `GitRepositoryManager.commit(message: string): Promise<boolean>`

Stages all changes and creates commit.

**Returns:** 
- `true` if commit created
- `false` if working tree clean (nothing to commit)

**Pre-commit:** Automatically runs `git add .`

### `runCommand(command: string, args: string[], input: string)`

Generic child process spawner used by CLI providers.

**Error handling:**
- `ENOENT` → "Command not found" message
- Non-zero exit → Includes stderr in error message

**Input:** Written to stdin then closed

## Developer Notes

### Ignored Paths Configuration

The ignored path set is **hardcoded** in `RepoCrawler` constructor:

```typescript
private ignoredPaths = new Set([
  'node_modules', '.git', 'dist', 'build', 
  '.next', 'coverage', '.cache',
]);
```

**Recommendation:** Make this configurable via `Config` interface for project-specific exclusions.

### Path Normalization

All paths are stored **relative to repository root** using forward slashes, ensuring:
- Cross-platform compatibility
- Portability of serialized structures
- Consistency in generated documentation

### Symbolic Link Handling

**Current behavior:** Symbolic links are followed via `stat()`, potentially causing:
- Infinite loops if circular
- Duplicate content if links point within repository

**Mitigation:** Consider using `lstat()` and explicitly handling symlinks.

### Performance Considerations

**Sequential I/O**: Directory entries are processed one-by-one. For large directories (1000+ files), consider:

```typescript
const nodes = await Promise.all(
  entries.map(entry => this.processEntry(entry, ...))
);
```

**Memory usage**: Entire tree loaded in-memory. For monorepos with 100k+ files, consider streaming or pagination.

### Git Authentication

**Token injection:** When `token` provided, URLs are rewritten as:
```
https://x-access-token:<token>@github.com/user/repo.git
```

**Security:** Git commands with URLs use sanitized logging (`<redacted-url>`)

### CLI Provider Output Parsing

**Claude CLI**: Assumes stdout contains complete Markdown response (no parsing required).

**Codex CLI**: Expects newline-delimited JSON with structure:
```json
{"msg": {"type": "agent_message", "message": "content"}}
```

Invalid JSON lines are silently skipped. Empty results throw error.

### Environment Variable Precedence

Configuration uses fallback chains:

```typescript
githubToken: process.env.GITHUB_TOKEN || process.env.GH_TOKEN
apiKey: process.env.ANTHROPIC_AUTH_TOKEN || process.env.ANTHROPIC_API_KEY
```

Prefer the first option for consistency across deployments.

## Usage Examples

### Basic Repository Crawling

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/my-project');
const filePaths = crawler.getFilePaths(tree);

console.log(`Repository contains ${filePaths.length} files`);
console.log('Source files:', filePaths.filter(p => p.endsWith('.ts')));
```

### Using Different LLM Providers

```typescript
import { loadConfig } from './config.js';
import { createQueryFunction } from './query-factory.js';

// Agent SDK (default)
process.env.LLM_PROVIDER = 'agent-sdk';
process.env.ANTHROPIC_API_KEY = 'sk-ant-...';
const config1 = loadConfig();
const query1 = createQueryFunction(config1, '/repo');

// Claude CLI
process.env.LLM_PROVIDER = 'claude-cli';
const config2 = loadConfig();
const query2 = createQueryFunction(config2, '/repo');

// Codex CLI
process.env.LLM_PROVIDER = 'codex-cli';
const config3 = loadConfig();
const query3 = createQueryFunction(config3, '/repo');

// Execute query
const result = query1({ prompt: 'Explain this repository structure' });
for await (const msg of result) {
  console.log(msg.content);
}
```

### Git Repository Operations

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
  shallow: true, // Faster initial clone
});

// Setup repository
await manager.prepare();

// Check status
const status = await manager.status();
console.log(`On branch: ${status.branch}`);
console.log(`Uncommitted files: ${status.uncommittedChanges.length}`);

// Make changes, then commit and push
const committed = await manager.commit('Update documentation');
if (committed) {
  console.log('Pushing changes...');
  await manager.push();
} else {
  console.log('No changes to commit');
}
```

### Complete Workflow Example

```typescript
import { loadConfig } from './config.js';
import { RepoCrawler } from './repo-crawler.js';
import { createQueryFunction } from './query-factory.js';

// Initialize
const config = loadConfig();
const repoPath = process.cwd();
const queryFn = createQueryFunction(config, repoPath);

// Crawl repository
const crawler = new RepoCrawler();
const tree = await crawler.crawl(repoPath);
const files = crawler.getFilePaths(tree);

// Filter for TypeScript files
const tsFiles = files.filter(f => f.endsWith('.ts'));

// Generate documentation using LLM
const prompt = `Analyze these TypeScript files:\n${tsFiles.join('\n')}`;
const query = queryFn({ prompt });

for await (const message of query) {
  console.log('Documentation:', message.content);
}
```

### Configuration from Environment

```bash
# .env file
LLM_PROVIDER=claude-cli
REPO_PATH=/path/to/analyze
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
WIKI_REPO_MODE=incremental
WIKI_REPO_SHALLOW=true
INCREMENTAL_DOCS=true
GITHUB_TOKEN=ghp_xxx
```

```typescript
import { loadConfig } from './config.js';

const config = loadConfig();
console.log(`Provider: ${config.llmProvider}`);
console.log(`Mode: ${config.wikiRepoMode}`);
console.log(`Shallow: ${config.wikiRepoShallow}`);
console.log(`Incremental: ${config.incrementalDocs}`);
