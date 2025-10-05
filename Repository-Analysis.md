# Repository Analysis

## Important Functions/Classes

### `RepoCrawler`

**`async crawl(repoPath: string): Promise<FileNode>`**

Public method that initiates the crawl from a given repository path. Returns the complete file tree.

```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');
```

**`private async crawlDirectory(dirPath: string, rootPath: string): Promise<FileNode>`**

Recursive workhorse that builds the tree structure. For each directory:
- Reads all entries using `fs/promises.readdir`
- Filters out ignored paths
- Uses `fs/promises.stat` to determine file vs. directory
- Recursively processes subdirectories
- Returns a `FileNode` with all children attached

**`getFilePaths(tree: FileNode): string[]`**

Flattens the tree structure into a simple array of file paths. Uses an internal `traverse` function to walk the tree depth-first and collect only file nodes (not directories).

```typescript
const paths = crawler.getFilePaths(tree);
// Returns: ['src/index.ts', 'src/config.ts', 'package.json', ...]
```

### `FileNode` Interface

Simple but powerful structure that enables both hierarchical traversal and flat listing operations. The optional `children` array makes it easy to distinguish directories from files.

## Developer Notes

### Path Handling

- All paths stored in `FileNode` objects are **relative to the repository root**
- The crawler uses `path.relative()` extensively to maintain consistent path formatting
- Root node path is always `'.'` for consistency

### Ignored Paths

The default ignore list includes common build artifacts and dependencies:
- `node_modules` - Dependencies
- `.git` - Version control metadata
- `dist`, `build` - Build outputs
- `.next` - Next.js build cache
- `coverage` - Test coverage reports
- `.cache` - General cache directories

**Important**: The ignore check is performed on the **entry name only**, not the full path. This means `src/dist` would not be ignored, only a top-level `dist` directory.

### Performance Considerations

- The crawler uses `async/await` with sequential processing per directory
- For very large repositories, consider adding progress callbacks or streaming results
- The `getFilePaths` method builds the entire array in memory—consider iterators for massive repositories

### Error Handling

- File system errors (permissions, missing files) will propagate as rejected promises
- No retry logic is built in—calling code should handle failures
- The crawler assumes the root path exists and is accessible

## Usage Examples

### Basic Repository Crawl

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl(process.cwd());

console.log(`Repository contains ${tree.children?.length || 0} top-level entries`);
```

### Getting All File Paths

```typescript
const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');
const allFiles = crawler.getFilePaths(tree);

console.log(`Found ${allFiles.length} files`);
allFiles.forEach(file => console.log(file));
```

### Custom Traversal

```typescript
function findTypeScriptFiles(node: FileNode): string[] {
  const tsFiles: string[] = [];
  
  if (node.type === 'file' && node.name.endsWith('.ts')) {
    tsFiles.push(node.path);
  } else if (node.children) {
    for (const child of node.children) {
      tsFiles.push(...findTypeScriptFiles(child));
    }
  }
  
  return tsFiles;
}

const tree = await crawler.crawl('/path/to/repo');
const tsFiles = findTypeScriptFiles(tree);
```

### Integration with Documentation Generator

From `src/index.ts`:

```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);

// Pass structure to wiki generator
const wikiGenerator = new WikiGenerator(queryFn, config);
await wikiGenerator.generateHomePage(repoStructure);

// Use file paths for area documentation
const relevantFiles = await wikiGenerator.identifyRelevantFiles(
  area,
  filePaths,
  repoStructure
);
