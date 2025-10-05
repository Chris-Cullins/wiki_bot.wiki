# Repository Crawling

## Overview

The Repository Crawling area provides intelligent file system traversal and git repository management capabilities. It consists of two primary systems:

1. **File Structure Crawling** (`RepoCrawler`) - Recursively scans directories to build a tree representation of the repository, respecting `.gitignore` patterns
2. **Git Repository Management** (`GitRepositoryManager`) - Handles cloning, updating, and maintaining local git repositories with multiple operational modes

These components work together to provide the foundation for repository analysis, enabling the application to understand project structure and maintain synchronized wiki documentation.

## Key Components

### `src/repo-crawler.ts`
- **`RepoCrawler` class**: Main crawling engine that builds hierarchical file trees
- **`FileNode` interface**: Data structure representing files and directories
- Handles ignore patterns from `.gitignore` and default exclusions

### `src/github/git-repository-manager.ts`
- **`GitRepositoryManager` class**: Comprehensive git operations wrapper
- **`RepositoryMode` type**: Defines repository handling strategies (`fresh`, `incremental`, `reuse-or-clone`)
- **`RepositoryStatus` interface**: Represents current repository state

### Integration Points

The main application (`src/index.ts`) uses `RepoCrawler` to scan the target repository, while wiki updates are managed through `GitRepositoryManager` via `GitHubWikiWriter`. Configuration is loaded from `src/config.ts` which defines repository paths and modes.

## How It Works

### File Crawling Process

1. **Initialize Ignore Filter**: Loads default patterns (node_modules, .git, dist, etc.) and merges with `.gitignore` contents
2. **Recursive Traversal**: Starting from the root, recursively reads directories using `fs/promises`
3. **Path Filtering**: Each file/directory is checked against ignore patterns before inclusion
4. **Tree Building**: Constructs a hierarchical `FileNode` structure with normalized paths (Unix-style separators)
5. **Path Extraction**: Provides flat list of all file paths via `getFilePaths()`

### Repository Management Modes

**Fresh Mode** (`fresh`)
- Deletes existing local repository if present
- Performs clean clone from remote
- Use case: Ensuring pristine state, avoiding local modifications

**Incremental Mode** (`incremental`)
- Clones if repository doesn't exist
- Updates existing repository: fetches, checks out target branch, hard resets to remote
- Fails if uncommitted changes exist
- Use case: Default mode for keeping wiki synchronized

**Reuse-or-Clone Mode** (`reuse-or-clone`)
- Clones only if repository doesn't exist locally
- Never modifies existing repository
- Use case: Development/testing without network operations

## Important Functions/Classes

### `RepoCrawler.crawl(repoPath: string): Promise<FileNode>`

Entry point for crawling. Returns the root `FileNode` containing the entire repository tree.

```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');
```

### `RepoCrawler.getFilePaths(tree: FileNode): string[]`

Extracts a flat array of all file paths from the tree structure. Essential for identifying files to analyze.

```typescript
const filePaths = crawler.getFilePaths(tree);
// ['src/index.ts', 'src/config.ts', 'package.json', ...]
```

### `GitRepositoryManager.prepare(): Promise<void>`

Primary setup method that handles repository initialization based on configured mode. Automatically determines whether to clone, update, or reuse.

**Located at**: `src/github/git-repository-manager.ts:57`

### `GitRepositoryManager.status(): Promise<RepositoryStatus>`

Returns comprehensive repository state including branch, uncommitted changes, and sync status with remote.

```typescript
const status = await manager.status();
if (!status.clean) {
  console.log('Uncommitted changes:', status.uncommittedChanges);
}
```

**Located at**: `src/github/git-repository-manager.ts:87`

### `RepoCrawler.shouldIgnore(relativePath: string, isDirectory: boolean): boolean`

Core filtering logic that determines whether a path should be excluded. Handles both file and directory patterns, including trailing slash directory notation.

**Located at**: `src/repo-crawler.ts:96`

## Developer Notes

### Path Normalization

All paths are normalized to use forward slashes (`/`) regardless of platform. The `normalizePath()` method converts platform-specific separators to ensure consistency.

```typescript
// Windows: 'src\\index.ts' becomes 'src/index.ts'
// Unix: 'src/index.ts' remains 'src/index.ts'
```

### Ignore Pattern Behavior

- Directory patterns should end with `/` in `.gitignore` for proper matching
- The crawler automatically tests both `path` and `path/` for directories
- Default patterns include `.wiki/` and `.wiki.ao/` to prevent recursion into wiki repositories

### Git Authentication

Token authentication is handled by injecting credentials into HTTPS URLs:
```
https://github.com/user/repo.git 
→ https://x-access-token:TOKEN@github.com/user/repo.git
```

Credentials are automatically sanitized in error messages and logs using `sanitizeGitArgs()`.

### Error Handling

- **Missing `.gitignore`**: Silently ignored (ENOENT), only default patterns used
- **Uncommitted Changes**: `update()` throws error to prevent data loss
- **Git Command Failures**: Wrapped with context unless `allowFailure: true` is set

### Performance Considerations

- **Shallow Clones**: Enable via `shallow: true` to fetch only latest commit (faster, smaller)
- **File Count**: The `getFilePaths()` traversal is O(n) where n = total nodes in tree
- **Git Operations**: All git commands have 10MB buffer limit (`maxBuffer`)

## Usage Examples

### Basic Repository Crawling

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl(process.cwd());
const allFiles = crawler.getFilePaths(tree);

console.log(`Found ${allFiles.length} files`);
```

### Managing a Wiki Repository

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

// Setup repository
await manager.prepare();

// Check status
const status = await manager.status();
console.log(`On branch: ${status.branch}`);

// Make changes and commit
await manager.stageAll();
const committed = await manager.commit('Update documentation');
if (committed) {
  await manager.push();
}
```

### Custom Ignore Patterns

To extend ignore patterns beyond defaults and `.gitignore`, modify the `defaultIgnorePatterns` array in `RepoCrawler`:

```typescript
private readonly defaultIgnorePatterns = [
  'node_modules/',
  '.git/',
  'dist/',
  'build/',
  '.next/',
  'coverage/',
  '.cache/',
  '.wiki/',
  '.wiki.ao/',
  'custom-ignored-dir/', // Add custom patterns here
];
```

### Safe Repository Updates

```typescript
const status = await manager.status();

if (!status.clean) {
  throw new Error('Cannot update: uncommitted changes present');
}

if (status.behind > 0) {
  await manager.update(); // Safe: will hard reset to remote
}
```
