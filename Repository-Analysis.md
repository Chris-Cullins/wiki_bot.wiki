# Repository Analysis

## Overview

The Repository Analysis area is responsible for discovering, scanning, and organizing the structure of a codebase into a hierarchical tree representation. This foundational component crawls the file system, respects ignore patterns (`.gitignore` and defaults), and provides a complete inventory of files that can be processed by downstream documentation generators.

**Core Responsibilities:**
- Recursively traverse repository directories
- Build a structured tree representation (`FileNode`) of all files and folders
- Filter out ignored paths using `.gitignore` rules and sensible defaults
- Normalize paths across platforms (Windows/Unix)
- Provide flat file listings for batch processing

## Key Components

### `RepoCrawler` (src/repo-crawler.ts:20)

The primary class that orchestrates repository scanning. It manages ignore filters, coordinates recursive traversal, and constructs the final file tree.

### `FileNode` Interface (src/repo-crawler.ts:8)

A recursive data structure representing files and directories:
```typescript
interface FileNode {
  name: string;           // Filename or directory name
  path: string;           // Normalized relative path from repo root
  type: 'file' | 'directory';
  children?: FileNode[];  // Present only for directories
}
```

### Configuration Integration (src/config.ts:13)

The `Config` interface provides `repoPath` to specify the target repository. When unset, defaults to `process.cwd()` (src/index.ts:27).

## How It Works

### 1. Initialization and Ignore Filter Setup

When `crawl()` is invoked (src/repo-crawler.ts:38), the crawler first builds an ignore filter using the `ignore` library:

```typescript
private async buildIgnoreFilter(rootPath: string): Promise<Ignore> {
  const filter = ignore();
  filter.add(this.defaultIgnorePatterns);  // Add hardcoded patterns
  
  // Attempt to load .gitignore
  try {
    const gitignoreContents = await readFile(join(rootPath, '.gitignore'), 'utf-8');
    filter.add(gitignoreContents);
  } catch (error) {
    // Silently continue if .gitignore doesn't exist
  }
  
  return filter;
}
```

**Default ignore patterns** (src/repo-crawler.ts:22):
- `node_modules/`, `.git/`, `dist/`, `build/`, `.next/`
- `coverage/`, `.cache/`, `.wiki/`, `.wiki.ao/`

### 2. Recursive Directory Traversal

The `crawlDirectory()` method (src/repo-crawler.ts:48) performs depth-first traversal:

1. Read all directory entries
2. For each entry, compute relative path and normalize separators
3. Check against ignore filter (src/repo-crawler.ts:60)
4. If directory: recursively crawl and add to children
5. If file: create leaf `FileNode`
6. Return directory node with all children

### 3. Path Normalization

Cross-platform path handling is critical (src/repo-crawler.ts:122):
```typescript
private normalizePath(pathCandidate: string): string {
  return pathCandidate.split(sep).join('/');
}
```
This ensures all paths use forward slashes regardless of OS.

### 4. Ignore Logic

The `shouldIgnore()` method (src/repo-crawler.ts:109) checks both file and directory patterns:
- Directories are tested with trailing slash (`path/`)
- Handles edge cases like empty paths
- Returns early if no ignore filter exists

### 5. Flat File Extraction

`getFilePaths()` (src/repo-crawler.ts:131) provides a simple array of all file paths by recursively traversing the tree and collecting leaf nodes.

## Important Functions/Classes

### `RepoCrawler.crawl(repoPath: string): Promise<FileNode>`

**Entry point** for repository scanning. Returns the root `FileNode` representing the entire repository tree.

**Usage in application** (src/index.ts:50):
```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);
```

### `RepoCrawler.getFilePaths(tree: FileNode): string[]`

Flattens the tree into a simple array of file paths. Essential for batch operations where directory structure is irrelevant.

### `buildIgnoreFilter(rootPath: string): Promise<Ignore>`

Combines default patterns with `.gitignore` rules. Handles missing `.gitignore` gracefully but re-throws other errors (src/repo-crawler.ts:96).

### `shouldIgnore(relativePath: string, isDirectory: boolean): boolean`

Core filtering logic. Must be called with normalized paths. Returns `false` for empty paths and when no filter is configured.

## Developer Notes

### Gotchas and Best Practices

1. **Path Normalization is Critical**: Always use `normalizePath()` before passing paths to `shouldIgnore()`. The `ignore` library expects forward slashes.

2. **Directory Trailing Slashes**: The ignore filter treats `foo/` differently from `foo`. Always check both when `isDirectory` is true (src/repo-crawler.ts:115).

3. **Root Path Handling**: The root directory gets special treatment:
   - Its `name` is `'root'` (src/repo-crawler.ts:81)
   - Its `path` is `'.'` (src/repo-crawler.ts:83)

4. **Error Handling in `.gitignore` Loading**: Only `ENOENT` (file not found) is suppressed (src/repo-crawler.ts:94). Permission errors or I/O failures will bubble up.

5. **Shallow vs Deep Ignore Checks**: The crawler checks each path segment individually as it descends. If `node_modules/` is ignored, it never descends into that directory.

6. **Relative Path Calculation**: Uses Node's `path.relative()` which returns empty string for identical paths. This is handled in `crawlDirectory()` (src/repo-crawler.ts:78).

### Integration Points

- **Main Application** (src/index.ts:50): Crawls once at startup
- **Wiki Generator** (src/index.ts:108): Consumes `repoStructure` for overview generation
- **File Identification** (src/index.ts:118): Uses flat `filePaths` list for area-specific file discovery

### Performance Considerations

- **I/O Bound**: The crawler performs synchronous-style async I/O for each file/directory
- **No Parallelization**: Traversal is sequential to maintain tree structure
- **Memory**: Entire tree is held in memory; large repositories (100k+ files) may require optimization

### Testing in Test Mode

When `TEST_MODE=true`, the crawler still runs normally (src/index.ts:44). Test mode only affects LLM provider selection, not repository scanning.

## Usage Examples

### Basic Repository Crawl

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');

console.log(`Root: ${tree.name}`);
console.log(`Children: ${tree.children?.length ?? 0}`);
```

### Extract All File Paths

```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl(process.cwd());
const allFiles = crawler.getFilePaths(tree);

console.log(`Found ${allFiles.length} files`);
allFiles.forEach(file => console.log(file));
```

### Custom Ignore Patterns

To extend ignore patterns beyond defaults, modify `defaultIgnorePatterns` before crawling:

```typescript
class CustomCrawler extends RepoCrawler {
  constructor() {
    super();
    this.defaultIgnorePatterns.push('*.log', 'temp/');
  }
}
```

### Filtering Tree by Extension

```typescript
function filterByExtension(tree: FileNode, ext: string): string[] {
  const paths = crawler.getFilePaths(tree);
  return paths.filter(p => p.endsWith(ext));
}

const tsFiles = filterByExtension(tree, '.ts');
```
