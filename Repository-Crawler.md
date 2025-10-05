### `RepoCrawler` Class

The main class exposes two public methods:
1. `crawl(repoPath)` - Entry point for crawling a repository
2. `getFilePaths(tree)` - Utility to flatten tree into array of file paths

Internally maintains an `ignoredPaths` Set to skip common non-source directories.

## How It Works

### Crawling Workflow

1. **Initialization**: The `crawl()` method is called with a repository root path
2. **Recursive Traversal**: The private `crawlDirectory()` method walks through each directory:
   - Reads all entries in the current directory using `fs/promises.readdir()`
   - Checks each entry against the ignored paths set
   - Uses `fs/promises.stat()` to determine if entry is a file or directory
   - For directories: recursively crawls and attaches results as children
   - For files: creates a leaf node with file metadata
3. **Path Normalization**: All paths are converted to relative paths from the repository root using `path.relative()`
4. **Tree Construction**: Returns a hierarchical `FileNode` tree representing the entire repository

### Ignored Paths Strategy

The crawler maintains a hardcoded set of commonly ignored directories:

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

This prevents the crawler from wasting time on files that are not relevant to documentation and keeps the resulting tree focused on source code.

### Tree to List Conversion

The `getFilePaths()` method flattens the tree structure into a simple array of file paths using a depth-first traversal:

1. Start at the root node
2. For each node:
   - If it's a file, add its path to the result array
   - If it's a directory, recursively traverse its children
3. Return the complete list of file paths

This is useful for downstream operations that need to iterate over all files without navigating the tree structure.

## Important Functions/Classes

### `async crawl(repoPath: string): Promise<FileNode>`

**Purpose**: Public entry point for crawling a repository.

**Parameters:**
- `repoPath`: Absolute path to the repository root directory

**Returns**: A `FileNode` representing the root of the repository with all nested files and directories

**Usage Context**: Called once at application startup in `src/index.ts` to build the initial repository snapshot

**Example:**
```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl('/path/to/repo');
```

---

### `private async crawlDirectory(dirPath: string, rootPath: string): Promise<FileNode>`

**Purpose**: Internal recursive method that performs the actual directory traversal.

**Parameters:**
- `dirPath`: Absolute path to the current directory being crawled
- `rootPath`: Absolute path to the repository root (used for calculating relative paths)

**Returns**: A `FileNode` representing the current directory and its contents

**Implementation Details:**
- Uses `fs/promises.readdir()` for non-blocking directory reads
- Skips entries found in `ignoredPaths` set before making additional I/O calls (performance optimization)
- Uses `fs/promises.stat()` to distinguish files from directories
- Recursively calls itself for subdirectories
- Calculates relative paths using Node's `path.relative()` utility
- For the root node, uses name 'root' instead of an empty string

**Error Handling**: Currently no explicit error handling; I/O errors will propagate as rejected promises

---

### `getFilePaths(tree: FileNode): string[]`

**Purpose**: Extract a flat list of all file paths from a repository tree structure.

**Parameters:**
- `tree`: The root `FileNode` from a previous crawl operation

**Returns**: Array of relative file paths (strings)

**Implementation Details:**
- Uses closure-based `traverse()` function to maintain state
- Performs depth-first traversal
- Only includes nodes with `type === 'file'` in the result
- Maintains order based on directory traversal sequence

**Usage Context**: Used by the wiki generator to identify which files to analyze for documentation

**Example:**
```typescript
const filePaths = crawler.getFilePaths(repoStructure);
console.log(`Found ${filePaths.length} files`);
```

## Developer Notes

### Best Practices

1. **Always use relative paths**: The crawler converts all paths to relative paths from the repository root. This ensures documentation is portable across different environments and doesn't leak local file system information.

2. **Extend ignored paths carefully**: If you need to add more ignored directories, update the `ignoredPaths` Set in the constructor. Consider whether the exclusion should be configurable via the `Config` system instead of hardcoded.

3. **Handle large repositories**: The crawler loads the entire directory structure into memory. For extremely large repositories (100k+ files), consider implementing streaming or chunked processing.

4. **Symlink behavior**: The current implementation follows symlinks by default (behavior of `fs.stat()`). If you need to treat symlinks specially, switch to `fs.lstat()`.

### Gotchas and Limitations

⚠️ **No error handling**: The crawler doesn't gracefully handle permission errors or inaccessible directories. A single `EACCES` error will cause the entire crawl to fail. Consider adding try-catch blocks around I/O operations for production use.

⚠️ **Memory usage**: The entire repository structure is loaded into memory as a nested object tree. For repositories with 10k+ files, this can consume significant memory (estimate ~200 bytes per file node).

⚠️ **No progress reporting**: Long-running crawls provide no feedback. Consider adding progress callbacks or event emitters for better UX in large repositories.

⚠️ **Hardcoded ignore list**: The ignored paths are not configurable. Future enhancement: accept ignore patterns via configuration or `.wikiignore` file similar to `.gitignore`.

⚠️ **Hidden files**: The crawler includes hidden files (files starting with `.`) except for explicitly ignored ones like `.git`. This may or may not be desired depending on your documentation needs.

⚠️ **Root node naming**: The root directory always gets the name 'root' instead of the actual directory name. This is intentional for consistency but may be surprising.

### Integration Points

The `RepoCrawler` is used by the main application (`src/index.ts`) in the following sequence:

```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);
```

The resulting data is then passed to:
- **`WikiGenerator.generateHomePage()`**: Uses the tree structure to create overview documentation
- **`WikiGenerator.generateArchitecturalOverview()`**: Analyzes the structure to identify architectural patterns
- **`WikiGenerator.identifyRelevantFiles()`**: Uses the flat file list to find files relevant to specific architectural areas

### Performance Considerations

- **Crawl time**: Expect ~1-5ms per directory on modern SSDs. A repository with 1000 directories will take 1-5 seconds to crawl.
- **Memory footprint**: Approximately 200-300 bytes per `FileNode`. A 10,000 file repository will use ~2-3 MB of memory for the tree.
- **Optimization opportunity**: The crawler currently makes sequential `stat()` calls. Parallelizing with `Promise.all()` could improve performance by 2-3x.

## Usage Examples

### Basic Repository Crawling

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const repoPath = '/path/to/my/project';

// Crawl the repository
const tree = await crawler.crawl(repoPath);

console.log(`Root directory: ${tree.name}`);
console.log(`Type: ${tree.type}`);
console.log(`Number of top-level items: ${tree.children?.length || 0}`);
```

### Getting All File Paths

```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl('./my-project');

// Extract flat list of all files
const allFiles = crawler.getFilePaths(tree);

// Filter for specific file types
const tsFiles = allFiles.filter(path => path.endsWith('.ts'));
const mdFiles = allFiles.filter(path => path.endsWith('.md'));

console.log(`TypeScript files: ${tsFiles.length}`);
console.log(`Markdown files: ${mdFiles.length}`);
```

### Walking the Tree Manually

```typescript
function printTree(node: FileNode, indent: string = '') {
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
```

### Custom Ignore Patterns

If you need to extend the ignored paths list for a specific use case:

```typescript
class CustomRepoCrawler extends RepoCrawler {
  constructor(additionalIgnores: string[] = []) {
    super();
    // Access to ignoredPaths is private, so this requires modification
    // Consider making ignoredPaths protected in the base class
    for (const ignore of additionalIgnores) {
      this.ignoredPaths.add(ignore);
    }
  }
}

// Usage
const crawler = new CustomRepoCrawler(['tmp', 'logs', '.vscode']);
