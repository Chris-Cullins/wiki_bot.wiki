## How It Works

### Crawling Workflow
1. **Initialization**: `crawl(repoPath)` is invoked with the absolute repository root. It delegates to the private `crawlDirectory()` method with both the current directory and the original root.
2. **Recursive Traversal**: `crawlDirectory()` walks each directory:
   - Reads entries with `fs/promises.readdir()`.
   - Skips entries whose names match the hardcoded `ignoredPaths`.
   - Calls `fs/promises.stat()` to distinguish files from directories (symlinks are followed).
   - Recursively processes directories, collecting their child `FileNode`s.
   - Creates leaf nodes for files with their relative paths.
3. **Path Normalization**: All node paths are derived via `path.relative(rootPath, targetPath)`. The root directory uses `path: '.'` and `name: 'root'` for consistency.
4. **Tree Construction**: Each call returns a `FileNode` subtree that is attached to its parent, producing a full repository tree when the recursion finishes.

### Ignored Paths Strategy
The crawler skips a fixed list of directories that typically contain build artifacts, dependency caches, or other non-source files:

```typescript
private ignoredPaths = new Set([
  'node_modules',  // NPM dependencies
  '.git',          // Git metadata
  'dist',          // Build output
  'build',         // Build output
  '.next',         // Next.js build cache
  'coverage',      // Test coverage reports
  '.cache',        // Various caching directories
]);
```

Matches are performed against raw entry names returned by `readdir()`, so nested directories with these names are also ignored.

### Tree to List Conversion
`getFilePaths()` performs a depth-first traversal that:
1. Visits each node in order.
2. Pushes `node.path` into a result array whenever `node.type === 'file'`.
3. Recurses into `children` for directory nodes.
The resulting array preserves the traversal order and contains relative paths suitable for downstream analysis.

## Important Functions/Classes

### `async crawl(repoPath: string): Promise<FileNode>`
**Purpose**: Public entry point to produce the repository tree.

**Parameters**
- `repoPath`: Absolute path to the repository root directory.

**Returns**: Root `FileNode` (`name: 'root'`, `path: '.'`) containing nested files and directories.

**Usage Context**: Invoked during application startup in `src/index.ts` to obtain both the hierarchical tree and the flattened file list.

**Example**
```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl('/path/to/repo');
```

---

### `private async crawlDirectory(dirPath: string, rootPath: string): Promise<FileNode>`
**Purpose**: Performs the recursive filesystem walk.

**Parameters**
- `dirPath`: Absolute path to the current directory.
- `rootPath`: Absolute path to the root directory (used to derive relative paths).

**Returns**: A directory `FileNode` with populated `children`.

**Implementation Notes**
- Uses `readdir()` without `withFileTypes`, so a `stat()` call is required per entry.
- Skips ignored entry names before issuing `stat()`, avoiding unnecessary I/O.
- Recursively descends into directories; file nodes include only name, relative path, and `type: 'file'`.
- Directory node names are derived by taking the last segment of the relative path and defaulting to `'root'` for the top-level directory.

**Error Handling**: No explicit error management—any filesystem error rejects the promise and bubbles up.

---

### `getFilePaths(tree: FileNode): string[]`
**Purpose**: Produces a flat array of relative file paths from a previously crawled tree.

**Parameters**
- `tree`: Root `FileNode` produced by `crawl()`.

**Returns**: `string[]` containing relative file paths (directories are excluded).

**Implementation Notes**
- Uses an inner `traverse()` closure for stateful recursion.
- Depth-first order mirrors the tree traversal sequence.
- Only nodes marked as files are collected.

**Usage Context**: Feeds the wiki generator’s file relevance and documentation prompts with a simple list of source files.

**Example**
```typescript
const filePaths = crawler.getFilePaths(repoStructure);
console.log(`Found ${filePaths.length} files`);
```

## Developer Notes

### Best Practices
1. **Use relative paths**: All consumers should assume `FileNode.path` values are relative and rooted at `'.'`.
2. **Extend ignores deliberately**: Update the `ignoredPaths` set in `RepoCrawler` (or introduce configuration) when skipping additional directories; changes require editing the class itself because the list is not currently configurable.
3. **Plan for large repositories**: Entire trees are held in memory. Very large repos may warrant streaming approaches or pagination.
4. **Symlink awareness**: `stat()` follows symlinks. Switch to `lstat()` if symlinks need bespoke handling.

### Gotchas and Limitations
⚠️ **No error handling**: Permission issues (e.g., `EACCES`) abort the crawl. Wrap calls in try/catch if resilience is required.

⚠️ **Memory usage**: Every node persists in memory. Expect ~200–300 bytes per node, which can add up in large repos.

⚠️ **No progress reporting**: Long-running crawls provide minimal console feedback. Hook in progress logging when instrumenting.

⚠️ **Hardcoded ignore list**: Runtime configuration is not yet supported. Consider plumbing ignores through the `Config` system or a `.wikiignore` file.

⚠️ **Hidden files included**: Files beginning with `.` are crawled unless explicitly ignored.

⚠️ **Root naming**: The root directory is always reported as `name: 'root'`, with `path: '.'`.

⚠️ **Windows path quirk**: Directory names are derived via `relative(...).split('/')`; on Windows this can leave backslashes in directory names. Adjust the implementation when full cross-platform fidelity is required.

### Integration Points
Used in `src/index.ts` as the first step of the documentation workflow:

```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);
```

Results feed into:
- `WikiGenerator.generateHomePage()` – uses the tree structure for overview prompts.
- `WikiGenerator.generateArchitecturalOverview()` – summarizes architecture from the tree.
- `WikiGenerator.identifyRelevantFiles()` – filters files per architectural area using the flattened list.

### Performance Considerations
- **Crawl time**: Roughly 1–5 ms per directory on modern SSDs; 1,000 directories can take a few seconds.
- **Sequential stats**: `stat()` calls are issued sequentially, leaving room for batching or parallelism via `Promise.all()` where safe.
- **Memory footprint**: Expect multi-megabyte usage for repositories with tens of thousands of files.

## Usage Examples

### Basic Repository Crawling
```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const repoPath = '/path/to/my/project';

const tree = await crawler.crawl(repoPath);

console.log(`Root directory: ${tree.name}`);         // 'root'
console.log(`Path: ${tree.path}`);                   // '.'
console.log(`Items at top level: ${tree.children?.length ?? 0}`);
```

### Getting All File Paths
```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl('./my-project');

const allFiles = crawler.getFilePaths(tree);

const tsFiles = allFiles.filter(path => path.endsWith('.ts'));
const mdFiles = allFiles.filter(path => path.endsWith('.md'));

console.log(`TypeScript files: ${tsFiles.length}`);
console.log(`Markdown files: ${mdFiles.length}`);
```

### Walking the Tree Manually
```typescript
function printTree(node: FileNode, indent = '') {
  const icon = node.type === 'directory' ? '📁' : '📄';
  console.log(`${indent}${icon} ${node.name}`);

  if (node.children) {
    for (const child of node.children) {
      printTree(child, indent + '  ');
    }
  }
}

const tree = await crawler.crawl('./my-project');
printTree(tree);
```

### Finding Specific Files
```typescript
function findFile(tree: FileNode, fileName: string): FileNode | null {
  if (tree.type === 'file' && tree.name === fileName) {
    return tree;
  }

  if (tree.children) {
    for (const child of tree.children) {
      const result = findFile(child, fileName);
      if (result) return result;
    }
  }

  return null;
}

const configFile = findFile(tree, 'config.ts');
if (configFile) {
  console.log(`Found at: ${configFile.path}`);
}
```

### Counting Files by Extension
```typescript
const tree = await crawler.crawl('./my-project');
const allFiles = crawler.getFilePaths(tree);

const extensionCounts = new Map<string, number>();

for (const filePath of allFiles) {
  const ext = filePath.split('.').pop() || 'no-extension';
  extensionCounts.set(ext, (extensionCounts.get(ext) || 0) + 1);
}

console.log('Files by extension:');
for (const [ext, count] of extensionCounts) {
  console.log(`  .${ext}: ${count}`);
}
