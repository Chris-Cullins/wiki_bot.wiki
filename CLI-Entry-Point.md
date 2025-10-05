# CLI Entry Point

## Response Processing Pipeline

The `WikiGenerator` class handles heterogeneous response formats through type guards:

1. **Mock Responses** (test mode): `{ type: 'assistant', content: string }`
2. **SDK Messages**: `SDKAssistantMessage` with content blocks
3. **Stream Events**: `SDKPartialAssistantMessage` with delta updates

Response text extraction priority (`src/wiki-generator.ts:58-76`):
```
streamText (from delta events) → assistantText (from content blocks) → mockText (test mode)
```

Post-processing normalizes output (`src/wiki-generator.ts:78-148`):
- Strip code fence wrappers and language tags
- Remove commentary before first heading
- Ensure normalized H1 heading matching expected title
- Preserve existing heading if it matches title

## Important Functions/Classes

### `main()` (`src/index.ts:11-171`)

**Purpose**: Orchestrates the complete wiki generation workflow

**Key Responsibilities**:
- Configuration and provider initialization
- Repository crawling and file discovery
- Multi-stage documentation generation
- Incremental wiki persistence

**Error Handling**: Fatal errors caught at top level, exit code 1 on failure

### `WikiGenerator` Class

#### `generateHomePage(repoStructure, existingDoc?)` (`src/wiki-generator.ts:163-182`)

Generates or updates the wiki home page with repository overview.

**Parameters**:
- `repoStructure`: Hierarchical file tree
- `existingDoc`: Optional existing content for incremental updates

**Returns**: Markdown content with normalized H1 heading

**Prompt Selection**: Uses `update-home-page` when `incrementalDocs=true` and existing content present, otherwise `generate-home-page`

#### `extractArchitecturalAreas(architecturalOverview)` (`src/wiki-generator.ts:207-224`)

Extracts structured area list from architecture documentation.

**Returns**: `string[]` of area names, empty array on parse failure

**Implementation Note**: Expects JSON array response from LLM, includes fallback logging for debugging malformed responses

#### `generateAreaDocumentation(area, relevantFiles, existingDoc?)` (`src/wiki-generator.ts:286-324`)

Creates comprehensive documentation for a specific architectural area.

**Process**:
1. Read file contents for all relevant files
2. Format as concatenated file blocks with headers
3. Select update vs. generate prompt based on incremental mode
4. Execute query and normalize response

**Context Injection** (`src/wiki-generator.ts:296-301`):
```typescript
let fileContentText = '';
for (const [filePath, content] of fileContents) {
  fileContentText += `\n--- ${filePath} ---\n${content}\n`;
}
```

### `loadConfig()` (`src/config.ts:53-101`)

**Purpose**: Centralized environment variable parsing with type-safe defaults

**Provider Resolution** (`src/config.ts:56-66`):
- Normalizes `claude-cli`, `claude` → `'claude-cli'`
- Normalizes `codex-cli`, `codex` → `'codex-cli'`
- Normalizes `agent-sdk`, `anthropic` → `'agent-sdk'`
- Defaults to `'agent-sdk'`

**Validation**: Throws error if API key missing when `llmProvider='agent-sdk'` and not in test mode

### `createQueryFunction(config, repoPath)` (`src/query-factory.ts:15-28`)

**Purpose**: Factory function returning provider-specific query implementation

**Type Signature**:
```typescript
(params: { prompt: string; options?: any }) => Query
```

**Provider Routing**:
- `test-mode`: Returns mock query generator
- `claude-cli`: Spawns CLI with system prompt and directory context
- `codex-cli`: Spawns CLI with JSON output parsing
- `agent-sdk`: Returns SDK's native query function

## Developer Notes

### Authentication Flow for Agent SDK

The main function injects environment variables if missing (`src/index.ts:30-43`):

```typescript
if (config.llmProvider === 'agent-sdk') {
  if (config.apiKey && !process.env.ANTHROPIC_API_KEY) {
    process.env.ANTHROPIC_API_KEY = config.apiKey;
  }
  // ... similar for ANTHROPIC_AUTH_TOKEN and ANTHROPIC_BASE_URL
}
```

**Rationale**: Ensures SDK can access credentials regardless of which environment variable variant was set

### Page Name Sanitization

The `sanitizePageName()` helper (`src/index.ts:78-91`) implements GitHub wiki naming constraints:

- Trims whitespace
- Preserves "Home" casing for home page
- Converts path separators to spaces
- Removes special characters except `_` and `-`
- Collapses multiple spaces

**Example**: `"API/Authentication & Auth"` → `"API Authentication Auth"`

### Incremental Documentation Strategy

Incremental mode (`INCREMENTAL_DOCS=true`) loads existing wiki pages before generation:

```typescript
const loadExistingDoc = async (pageName: string): Promise<string | undefined> => {
  if (!config.incrementalDocs || !wikiWriter) return undefined;
  return await wikiWriter.readPage(pageName);
};
```

Prompts receive existing content to guide updates rather than full regeneration, preserving manual edits and reducing token usage.

### Persistence After Each Stage

Documentation persists incrementally (`src/index.ts:105-111`):

```typescript
await persistDocs('home page');        // After home generation
await persistDocs('architectural overview');  // After architecture
await persistDocs(`area ${area}`);     // After each area
```

**Benefit**: Preserves partial progress if generation fails mid-pipeline

### CLI Provider Gotchas

**Claude CLI**: Requires `claude` binary in PATH. Uses `--add-dir` to grant repository access. Output is synchronous (no streaming).

**Codex CLI**: Expects NDJSON output with `agent_message` types. Aggregates multiple messages. Non-zero exit codes reject promise.

**Command Not Found**: Both providers wrap `ENOENT` errors with helpful messages (`src/query-factory.ts:80-82`)

### Response Text Extraction Edge Cases

**Stream vs. Content Blocks** (`src/wiki-generator.ts:68-76`): Prioritizes stream text to handle progressive responses, falls back to content blocks for complete messages.

**Fence Stripping** (`src/wiki-generator.ts:78-103`): Handles cases where LLM wraps markdown in code fences with or without language tags. Preserves content if no valid fence pair found.

**Heading Normalization** (`src/wiki-generator.ts:105-130`): If first line is heading matching title (case-insensitive), preserves as-is. Otherwise, downgrades existing H1 to H2 and adds normalized H1.

## Usage Examples

### Basic Execution with Agent SDK

```bash
# Configure environment
export ANTHROPIC_API_KEY=sk-ant-xxxxx
export REPO_PATH=/path/to/project
export GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
export GITHUB_TOKEN=ghp_xxxxx

# Run generation
npm run dev
```

### Using Claude CLI Provider

```bash
export LLM_PROVIDER=claude-cli
export REPO_PATH=/path/to/project

# Ensure claude CLI is installed and authenticated
claude --version

npm run dev
```

### Test Mode (No API Calls)

```bash
export TEST_MODE=true
export REPO_PATH=./test-fixtures/sample-repo

npm run dev
```

**Output**: Uses mock responses defined in `src/mock-agent-sdk.ts`

### Incremental Update Workflow

```bash
# Initial generation
export INCREMENTAL_DOCS=false
npm run dev

# Subsequent updates preserve existing content
export INCREMENTAL_DOCS=true
npm run dev
```

**Behavior**: Second run loads existing wiki pages and uses update-specific prompts to merge changes rather than regenerate from scratch

### Production Build and Execution

```bash
npm run build
npm start
