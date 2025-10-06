# Repository Analysis

## Overview

The Repository Analysis area is responsible for scanning, indexing, and understanding the structure of a code repository. It provides the foundational data layer that enables the wiki bot to intelligently analyze codebases and generate documentation. This area handles file system traversal, .gitignore filtering, and building hierarchical representations of repository contents.

## Key Components

### `src/repo-crawler.ts`

The core component that handles repository scanning and indexing.

**Main exports:**
- `FileNode` interface: Represents files and directories in a tree structure
- `RepoCrawler` class: Orchestrates the repository crawling process

**Key responsibilities:**
- Recursive directory traversal starting from a repository root
- File and directory filtering using .gitignore patterns
- Building hierarchical tree structures of repository contents
- Extracting flat file path lists from tree structures

### `src/query-factory.ts`

Manages the creation and configuration of LLM query functions that power documentation generation.

**Main exports:**
- `QueryFunction` type: Unified interface for different LLM providers
- `createQueryFunction()`: Factory that returns the appropriate query implementation

**Key responsibilities:**
- Abstracting over multiple LLM providers (Agent SDK, Claude CLI, Codex CLI)
- Executing external CLI commands for Claude and Codex providers
- Parsing and normalizing responses from different provider formats
- Handling authentication and system prompt configuration

## How It Works

### Repository Crawling Flow

1. **Initialization**: `RepoCrawler.crawl()` is called with a repository path
2. **Ignore Filter Setup**: Builds a filter from default patterns + `.gitignore` contents
3. **Recursive Traversal**: `crawlDirectory()` recursively walks the file tree
4. **Filtering**: Each file/directory is checked against ignore patterns
5. **Tree Construction**: Builds a `FileNode` tree representing the repository structure
6. **Path Normalization**: Converts OS-specific paths to forward-slash format

### LLM Provider Abstraction

The query factory supports three provider modes:

**Agent SDK Mode** (default):
- Uses `@anthropic-ai/claude-agent-sdk` directly
- Requires `ANTHROPIC_API_KEY` environment variable
- Returns native Query iterators

**Claude CLI Mode**:
- Spawns `claude` subprocess with `--add-dir` flag
- Passes system prompt via `--append-system-prompt`
- Captures stdout as complete response

**Codex CLI Mode**:
- Spawns `codex exec --json` subprocess
- Parses newline-delimited JSON stream
- Extracts `agent_message` type entries

## Important Functions/Classes

### `RepoCrawler`

**`crawl(repoPath: string): Promise<FileNode>`**
- Entry point for repository scanning
- Returns root `FileNode` representing entire repository tree
- Automatically loads .gitignore and applies default ignore patterns

**`getFilePaths(tree: FileNode): string[]`**
- Flattens a `FileNode` tree into an array of file paths
- Used by `src/index.ts:146` to get all indexable files
- Returns paths relative to repository root with forward slashes

**`shouldIgnore(relativePath: string, isDirectory: boolean): boolean`**
- Determines if a path should be excluded from crawling
- Checks both file paths and directory paths (with trailing `/`)
- Returns `false` for empty paths or when no filter is configured

**`normalizePath(pathCandidate: string): string`**
- Converts platform-specific path separators to `/`
- Ensures consistent path representation across Windows/Unix
- Critical for cross-platform ignore pattern matching

### `createQueryFunction()`

**Parameters:**
- `config: Config` - Application configuration including provider selection
- `repoPath: string` - Repository root path (used for Claude CLI `--add-dir`)
- `logger?: DebugLogger` - Optional debug logging instance

**Returns:** `QueryFunction` that accepts `{ prompt: string; options?: any }`

**Provider Selection Logic:**
```typescript
if (config.testMode) return createMockQuery();
switch (config.llmProvider) {
  case 'claude-cli': return createClaudeCliQuery(repoPath, logger);
  case 'codex-cli': return createCodexCliQuery(logger);
  default: return agentQuery; // Agent SDK
}
```

### `runCommand()`

**Critical internal function for CLI provider execution:**
- Spawns child process with `stdio: ['pipe', 'pipe', 'pipe']`
- Streams input prompt to stdin
- Accumulates stdout/stderr output
- Handles `ENOENT` errors (command not found) with clear error messages
- Returns `{ stdout, stderr }` on success
- Throws descriptive errors on non-zero exit codes

**Error handling highlights:**
- Detects "usage limit" messages in stdout
- Surfaces stderr details in error messages
- Provides debug logging at key execution points

## Developer Notes

### Ignore Pattern Handling

The `RepoCrawler` uses the `ignore` package which follows gitignore semantics:

- **Directory patterns** must include trailing `/` to match correctly
- **Negation patterns** (starting with `!`) are supported
- **Default patterns** are always applied, even if .gitignore is missing

**Default ignored paths:**
```typescript
'node_modules/', '.git/', 'dist/', 'build/', '.next/', 
'coverage/', '.cache/', '.wiki/', '.wiki.ao/'
```

### Path Normalization Gotchas

- **Always normalize** paths before comparing against the file tree
- **Relative vs absolute**: File paths in `FileNode` are relative to repo root
- **Cross-platform**: Windows backslashes must be converted to forward slashes
- **Edge case**: Root directory has path `"."` not `""`

### Query Function Provider Differences

**Response format variations:**

| Provider | Output Type | Streaming | Authentication |
|----------|------------|-----------|----------------|
| Agent SDK | `Query` iterator | Yes (content blocks) | API key via env |
| Claude CLI | Single stdout string | No | Managed by CLI |
| Codex CLI | NDJSON stream | Partial (JSON lines) | Managed by CLI |

**When to use each:**

- **Agent SDK**: Production environments with direct API access
- **Claude CLI**: Local development, leverages existing auth setup
- **Codex CLI**: Integration with Codex workflows/tooling
- **Test mode**: CI/CD, avoiding API costs during testing

### Performance Considerations

**Repository crawling:**
- Large repos (>10k files) may take several seconds to crawl
- `.gitignore` parsing happens once per crawl
- Directory filtering is eager (skipped dirs aren't descended)

**LLM provider execution:**
- CLI providers have subprocess spawn overhead (~100-500ms)
- Agent SDK has lower latency for first token
- Codex CLI streaming requires NDJSON parsing (line-by-line)

## Usage Examples

### Basic Repository Crawling

```typescript
import { RepoCrawler } from './repo-crawler.js';

const crawler = new RepoCrawler();
const tree = await crawler.crawl('/path/to/repo');

console.log(`Repository: ${tree.name}`);
console.log(`Files found: ${crawler.getFilePaths(tree).length}`);
```

### Creating a Query Function

```typescript
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const queryFn = createQueryFunction(config, '/repo/path');

// Execute a query
const query = queryFn({ 
  prompt: 'Analyze this codebase...' 
});

// Consume response
for await (const message of query) {
  if (message.type === 'assistant') {
    console.log(message.content);
  }
}
```

### Using Different Providers

```typescript
// Agent SDK (default)
process.env.LLM_PROVIDER = 'agent-sdk';
process.env.ANTHROPIC_API_KEY = 'sk-...';

// Claude CLI
process.env.LLM_PROVIDER = 'claude-cli';
// Assumes `claude` command is available in PATH

// Codex CLI
process.env.LLM_PROVIDER = 'codex-cli';
// Assumes `codex` command is available in PATH

// Test mode (no API calls)
process.env.TEST_MODE = 'true';
```

### Filtering Files by Area

```typescript
// From src/index.ts pattern
const crawler = new RepoCrawler();
const tree = await crawler.crawl(repoPath);
const allFiles = crawler.getFilePaths(tree);

// Use query function to identify area-specific files
const relevantFiles = await wikiGenerator.identifyRelevantFiles(
  'Authentication',
  allFiles,
  tree
);
// Returns: ['src/auth/login.ts', 'src/auth/middleware.ts', ...]
```

### Resolving Target Files

```typescript
// From src/index.ts:97-132
function resolveTargetFiles(
  inputs: string[],
  filePaths: string[],
  repoPath: string
): TargetResolutionResult {
  const matched = new Set<string>();
  const unmatched: string[] = [];
  const knownFiles = new Set(filePaths.map(normalizeRepoPath));

  for (const input of inputs) {
    const normalized = normalizeRepoPath(input.replace(/^\.\/+/, ''));
    if (knownFiles.has(normalized)) {
      matched.add(normalized);
      continue;
    }
    
    const absoluteCandidate = isAbsolute(input) 
      ? input 
      : resolve(repoPath, input);
    const relativeToRepo = normalizeRepoPath(
      relative(repoPath, absoluteCandidate)
    );
    
    if (!relativeToRepo.startsWith('..') && knownFiles.has(relativeToRepo)) {
      matched.add(relativeToRepo);
    } else {
      unmatched.push(input);
    }
  }

  return { matched, unmatched };
}
```

This pattern enables selective documentation regeneration when specific files change, as seen in the `--target-file` CLI option implementation.
