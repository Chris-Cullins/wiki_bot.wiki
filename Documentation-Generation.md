# Documentation Generation

## Overview

The Documentation Generation area is responsible for automatically creating comprehensive GitHub wiki documentation for a codebase. It analyzes repository structure and source files to produce multiple wiki pages including a Home page, architectural overview, and detailed documentation for each architectural area. The system uses LLM providers (Claude Agent SDK, Claude CLI, or Codex CLI) to generate rich, contextual documentation with proper Markdown formatting, Mermaid diagrams, and structured content.

## Key Components

### `src/wiki-generator.ts` - WikiGenerator
The core orchestration class that manages the entire documentation generation pipeline. It handles:
- LLM query construction and response collection
- Content normalization (fence wrapper stripping, heading enforcement)
- Architecture outline validation and standardization
- Stream event parsing from multiple SDK formats

### `src/prompt-loader.ts` - Prompt Management
Loads Markdown-based prompt templates from `src/prompts/` and injects runtime variables using `{{placeholder}}` syntax. Enables separation of prompt engineering from code logic.

### `src/query-factory.ts` - LLM Provider Abstraction
Creates appropriate query functions based on configuration. Supports three provider modes:
- **agent-sdk**: Direct Anthropic Agent SDK integration
- **claude-cli**: Spawns Claude CLI as subprocess
- **codex-cli**: Spawns Codex CLI and parses JSON output
- **test-mode**: Mock implementation for testing

### `src/index.ts` - Main Entry Point
Orchestrates the complete workflow: crawl → home page → architecture → area extraction → area documentation. Manages incremental updates when existing wiki pages are present.

### `src/github/github-wiki-writer.ts` - GitHubWikiWriter
Handles persistence to GitHub wiki repositories:
- Writes individual wiki pages as `.md` files
- Generates `_Sidebar.md` for navigation
- Detects content changes to avoid unnecessary commits
- Sanitizes page names for filesystem compatibility

### `src/github/git-repository-manager.ts` - GitRepositoryManager
Low-level git operations manager supporting three repository modes:
- **fresh**: Clean clone every run
- **incremental**: Clone once, pull updates on subsequent runs
- **reuse-or-clone**: Use existing repo if present, otherwise clone

### `src/repo-crawler.ts` - RepoCrawler
Recursively scans repository directories to build a `FileNode` tree structure. Respects `.gitignore` patterns plus default exclusions (node_modules, .git, dist, etc.). Provides both tree and flat file path representations.

## How It Works

### Documentation Generation Pipeline

1. **Repository Crawling**: `RepoCrawler` builds a complete file tree while respecting ignore patterns
2. **Home Page Generation**: Analyzes repository structure to create overview, getting started guide, and directory descriptions
3. **Architectural Overview**: Identifies patterns, key directories, component interactions, data flow, and generates Mermaid diagrams
4. **Area Extraction**: Parses architectural overview to extract named areas (e.g., "Authentication", "Documentation Generation")
5. **Area Documentation**: For each area:
   - Identifies relevant source files via LLM analysis
   - Reads file contents
   - Generates comprehensive area documentation
6. **Wiki Persistence**: Writes all pages to local git repository and pushes to remote

### Incremental Update Flow

When `config.incrementalDocs = true` and wiki pages already exist:
- Loads existing page content before generation
- Uses `update-*` prompts instead of `generate-*` prompts
- LLM compares existing content with current codebase
- Only updates changed sections, preserving accurate content

### LLM Response Processing

The `WikiGenerator` handles three response formats:

1. **Stream Events** (`SDKPartialAssistantMessage`): Extracts text from `content_block_delta` events
2. **SDK Messages** (`SDKAssistantMessage`): Parses content blocks array
3. **Mock Messages**: Direct text content for testing

All responses are:
- Stripped of fence wrappers (````markdown` blocks)
- Normalized to enforce proper heading hierarchy
- Validated against required structure (especially for Architecture page)

### Content Normalization

**Architecture Page Enforcement** (`ensureArchitectureOutline`):
- Ensures `# Architecture` top-level heading exists
- Validates presence of required sections: Summary, Architectural Pattern, Key Directories, etc.
- Extracts and relocates Mermaid diagrams to dedicated Diagram section
- Provides TODO fallbacks for missing sections

**Heading Management** (`ensureHeading`):
- Ensures page has proper top-level `# Title` heading
- Converts mismatched headings to `## Subheading` format
- Preserves heading if it matches expected title

## Important Functions/Classes

### WikiGenerator Class

#### `createQuery(prompt: string): Query`
Wraps prompts with system prompt and API configuration. Logs prompt preview for debugging.

#### `collectResponseText(query: Query): Promise<string>`
Async generator consumer that aggregates text from stream events, SDK messages, or mock messages. Prioritizes stream text over assistant text over mock text.

#### `stripFenceWrappers(content: string): string`
Removes outer ````markdown` code fences that LLMs sometimes add. Handles optional language identifiers and strips leading commentary before first heading.

#### `ensureArchitectureOutline(content: string): string`
Critical validation function ensuring Architecture pages conform to required structure. Relocates Mermaid diagrams, ensures all required sections exist, provides defaults when missing.

#### `generateHomePage(repoStructure: FileNode, existingDoc?: string): Promise<string>`
Entry point for Home page generation. Selects `generate-home-page` or `update-home-page` prompt based on incremental mode.

#### `extractArchitecturalAreas(architecturalOverview: string): Promise<string[]>`
Sends architecture content to LLM requesting JSON array of area names. Falls back to empty array on parse failures.

#### `identifyRelevantFiles(area: string, allFiles: string[], repoStructure: FileNode): Promise<string[]>`
Uses LLM to map architectural areas to specific source files. Validates returned paths against `allFiles` list, warns about non-existent paths.

#### `generateAreaDocumentation(area: string, relevantFiles: string[], existingDoc?: string): Promise<string>`
Reads file contents, formats with `--- path ---` separators, sends to LLM for comprehensive area analysis.

### GitHubWikiWriter Class

#### `writeDocumentation(pages: Map<string, string>): Promise<void>`
Main entry point. Writes pages, generates sidebar, commits and pushes only if changes detected.

#### `readPage(pageName: string): Promise<string | undefined>`
Loads existing wiki page for incremental updates. Returns undefined if page doesn't exist.

#### `mapPageNameToFile(pageName: string): string`
Converts "Authentication & Security" → "Authentication-Security". Preserves "Home" casing.

#### `hasContentChanged(filePath: string, newContent: string): boolean`
Normalizes line endings and trailing newlines before comparison to avoid spurious diffs.

### GitRepositoryManager Class

#### `prepare(): Promise<void>`
Mode-based initialization:
- **fresh**: Delete and re-clone
- **incremental**: Clone or pull latest
- **reuse-or-clone**: Clone only if missing

#### `status(): Promise<RepositoryStatus>`
Returns detailed git state: branch, ahead/behind counts, uncommitted changes, clean status.

#### `commit(message: string): Promise<boolean>`
Stages all changes and commits. Returns `false` if nothing to commit (allows idempotent workflows).

#### `buildAuthUrl(): string`
Injects `x-access-token:TOKEN@` into HTTPS URLs for GitHub authentication.

## Developer Notes

### Prompt Engineering

All prompts live in `src/prompts/*.md` files. They follow a strict pattern:
- Define role and context upfront
- Provide exact output structure with code fences
- Explicitly prohibit meta-commentary in responses
- Use `{{variableName}}` for runtime injection

**Key Variables**:
- `{{repoRoot}}`: Absolute path for CLI file access
- `{{structureText}}`: Formatted directory tree
- `{{fileContentText}}`: Concatenated file contents with separators
- `{{existingDoc}}`: Current wiki page content (incremental mode)
- `{{area}}`: Architectural area name

### Error Handling Patterns

- **File operations**: Catch ENOENT specifically, warn but continue
- **JSON parsing**: Wrap in try/catch, log preview on failure, return sensible defaults
- **Git operations**: Fail fast with detailed error messages including stderr
- **LLM responses**: Validate expected formats, fall back gracefully

### Content Change Detection

The `normalizeContent()` approach prevents commits when only whitespace/line-endings differ:
```typescript
private normalizeContent(content: string): string {
  return ensureTrailingNewline(content).replace(/\r\n/g, '\n');
}
```

Always compare normalized versions, never raw strings.

### Debug Logging

When `config.debug = true`, the `DebugLogger` emits detailed traces:
- Prompt previews (first 200 chars)
- Response previews
- File read operations
- Command executions

Use `logger?.debug()` with structured context objects for consistency.

### Architecture Outline Enforcement

The Architecture page has special validation because it serves as the source for area extraction. If sections are missing or Mermaid diagrams are malformed, downstream generation fails. Always ensure:
- `## Architectural Areas` section exists with `- **Name** — description` format
- Mermaid block is fenced and contains valid `graph TD` syntax
- All sections use `##` heading level (not `###`)

### Incremental Update Gotchas

- `loadExistingDoc()` returns `undefined` if page missing OR read fails → always treat as "no existing doc"
- Prompt selection happens at generation time, not config time
- Incremental mode requires `wikiWriter` to be configured (needs remote URL)
- LLM may return unchanged content verbatim → `hasContentChanged()` prevents no-op commits

## Usage Examples

### Basic Usage (Fresh Documentation)
```typescript
const config = loadConfig(); // Loads from env/CLI args
const repoPath = resolve(config.repoPath || process.cwd());
const logger = new DebugLogger(config.debug);
const queryFn = createQueryFunction(config, repoPath, logger);

const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);

const generator = new WikiGenerator(queryFn, config, logger);
const homePage = await generator.generateHomePage(repoStructure);
console.log(homePage); // Markdown content
```

### Incremental Update Workflow
```typescript
const wikiWriter = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: join(repoPath, '.wiki'),
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental', // Reuse existing clone
});

config.incrementalDocs = true;

const existingHome = await wikiWriter.readPage('Home');
const updatedHome = await generator.generateHomePage(
  repoStructure,
  existingHome, // LLM compares and updates
);

await wikiWriter.writeDocumentation(new Map([
  ['Home', updatedHome],
])); // Only commits if changed
```

### Custom LLM Provider
```typescript
// Using Claude CLI instead of Agent SDK
const config = {
  ...baseConfig,
  llmProvider: 'claude-cli' as const,
  // No apiKey needed - claude CLI uses its own auth
};

const queryFn = createQueryFunction(config, repoPath);
// queryFn now spawns `claude -p` subprocess
```

### Area Documentation with File Filtering
```typescript
const archOverview = await generator.generateArchitecturalOverview(repoStructure);
const areas = await generator.extractArchitecturalAreas(archOverview);

for (const area of areas) {
  const allFiles = crawler.getFilePaths(repoStructure);
  const relevantFiles = await generator.identifyRelevantFiles(
    area,
    allFiles,
    repoStructure,
  );
  
  const areaDoc = await generator.generateAreaDocumentation(
    area,
    relevantFiles, // Only these files are read and sent to LLM
  );
  
  await wikiWriter.writeDocumentation(new Map([[area, areaDoc]]));
}
```

### Testing with Mock Provider
```typescript
const config = {
  ...baseConfig,
  testMode: true, // Activates mock query function
};

const queryFn = createQueryFunction(config, repoPath);
// Returns predefined responses, no API calls
```
