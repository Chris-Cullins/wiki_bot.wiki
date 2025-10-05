# Wiki Management

## Overview

The Wiki Management area orchestrates the generation and persistence of GitHub wiki documentation for repositories. It analyzes repository structure, extracts architectural patterns, identifies logical areas, and generates comprehensive markdown documentation for each component. The system supports both fresh generation and incremental updates, integrating with GitHub's wiki repositories via Git operations.

## Key Components

- **`wiki-generator.ts`** - Core documentation generation engine that interfaces with LLM providers to analyze code and produce markdown
- **`github-wiki-writer.ts`** - Handles persistence of generated documentation to GitHub wiki repositories
- **`git-repository-manager.ts`** - Low-level Git operations manager with support for cloning, updating, and pushing changes
- **`prompt-loader.ts`** - Template system for loading and interpolating prompt files
- **`prompts/*.md`** - Prompt templates defining the structure and requirements for each documentation type
- **`config.ts`** - Configuration management for API keys, repository paths, and generation modes
- **`index.ts`** - Main orchestration logic that coordinates the full documentation workflow

## How It Works

### Documentation Generation Pipeline

1. **Repository Analysis** - The `RepoCrawler` scans the target repository to build a file tree structure
2. **Home Page Generation** - `WikiGenerator.generateHomePage()` creates an overview with project snapshot, features, and setup instructions
3. **Architecture Overview** - `generateArchitecturalOverview()` identifies patterns, key directories, and component interactions, including Mermaid diagrams
4. **Area Extraction** - `extractArchitecturalAreas()` parses the architecture document to identify logical slices (e.g., "Authentication", "Data Layer")
5. **File Identification** - For each area, `identifyRelevantFiles()` determines which source files belong to that architectural slice
6. **Area Documentation** - `generateAreaDocumentation()` reads relevant files and generates detailed developer documentation
7. **Wiki Persistence** - `GitHubWikiWriter.writeDocumentation()` commits and pushes all generated pages to the wiki repository

### LLM Integration Patterns

The `WikiGenerator` abstracts over multiple LLM providers through a query function pattern:

```typescript
type Query = AsyncIterable<Message>
private _query: (params: { prompt: string; options?: any }) => Query
```

Responses are streamed and collected via `collectResponseText()`, which handles three message formats:
- **Mock messages** - For test mode (`{ type: 'assistant', content: string }`)
- **Stream events** - From Agent SDK (`SDKPartialAssistantMessage` with delta text)
- **Complete messages** - From Agent SDK (`SDKAssistantMessage` with content blocks)

### Git Repository Modes

The `GitRepositoryManager` supports three operational modes:

- **`fresh`** - Deletes existing repo and clones from scratch on every run
- **`incremental`** - Reuses existing clone and pulls latest changes (default)
- **`reuse-or-clone`** - Uses existing repo as-is without updates, clones only if missing

### Incremental Documentation Updates

When `config.incrementalDocs` is enabled:

1. Existing wiki pages are read via `wikiWriter.readPage(pageName)`
2. The `update-*` prompts receive both current structure and existing documentation
3. LLM preserves accurate sections and modifies only what changed
4. Empty or missing pages trigger full generation using `generate-*` prompts

## Important Functions/Classes

### `WikiGenerator`

**`collectResponseText(query: Query): Promise<string>`**  
Consumes the async iterable query response, extracting text from various message formats. Prioritizes stream events over complete messages over mock text.

**`stripFenceWrappers(content: string): string`**  
Removes markdown code fences that LLMs sometimes wrap around responses. Handles language identifiers and nested fences.

**`ensureHeading(content: string, title: string): string`**  
Normalizes heading structure. If content starts with an H1 matching the title, preserves it. Otherwise, prepends `# {title}` and demotes existing H1 to H2.

**`ensureArchitectureOutline(content: string): string`**  
Enforces canonical architecture document structure with required sections (Summary, Architectural Pattern, Key Directories, etc.). Extracts and normalizes Mermaid diagrams into a dedicated "Diagram" section.

**`generateAreaDocumentation(area: string, relevantFiles: string[], existingDoc?: string): Promise<string>`**  
Reads file contents from disk, formats them with `--- filepath ---` separators, injects into prompt template, and generates comprehensive area documentation.

### `GitHubWikiWriter`

**`writeDocumentation(pages: Map<string, string>): Promise<void>`**  
Main entry point. Ensures repository is prepared, writes changed pages, updates sidebar navigation, commits, and pushes.

**`readPage(pageName: string): Promise<string | undefined>`**  
Reads existing wiki page content for incremental updates. Returns `undefined` for non-existent pages.

**`mapPageNameToFile(pageName: string): string`**  
Converts human-readable page names (e.g., "Data Layer") to filesystem-safe filenames (e.g., "Data-Layer"). Special-cases "Home" to preserve capitalization.

**`orderPagesForSidebar(pages: Map<string, string>): string[]`**  
Arranges sidebar links with Home first, Architecture second, and remaining pages alphabetically.

### `GitRepositoryManager`

**`prepare(): Promise<void>`**  
Idempotent setup based on configured mode. Handles clone, update, or reuse logic.

**`status(): Promise<RepositoryStatus>`**  
Returns detailed repository state including uncommitted changes, branch tracking, and ahead/behind counts.

**`commit(message: string): Promise<boolean>`**  
Stages all changes and commits. Returns `false` if nothing to commit, `true` if commit created.

**`buildAuthUrl(): string`**  
Injects personal access token into HTTPS URLs as `x-access-token:{token}@host`.

## Developer Notes

### Content Normalization

- **Trailing newlines**: All written files end with `\n` via `ensureTrailingNewline()`. Prevents noisy diffs.
- **Fence stripping**: LLMs often wrap markdown in code fences. `stripFenceWrappers()` removes these but preserves intentional fences like Mermaid blocks.
- **Heading normalization**: `ensureHeading()` prevents duplicate H1s and enforces title consistency.

### Error Handling

- **File identification**: `identifyRelevantFiles()` validates that LLM-returned paths exist in `allFiles` set. Non-existent paths are logged and filtered.
- **JSON parsing**: `extractArchitecturalAreas()` catches parse errors and falls back to empty array rather than crashing.
- **Git failures**: Most Git operations throw on error. Only `status()` tracking uses `allowFailure: true` for graceful degradation.

### Test Mode

Set `TEST_MODE=true` to bypass LLM calls:
- No API key required
- `createQueryFunction()` returns mock query iterator
- Useful for testing Git operations and file I/O without costs

### Prompt Engineering

Prompts in `src/prompts/*.md` use strict structural requirements:
- **Exact outlines**: Define required sections with `## Heading` markers
- **Variable interpolation**: `{{variableName}}` placeholders replaced by `loadPrompt()`
- **Output constraints**: "Return only the finished Markdown" prevents meta-commentary
- **Incremental vs. fresh**: Separate prompts allow update logic to preserve accurate content

### Performance Considerations

- **Shallow clones**: Set `WIKI_REPO_SHALLOW=true` for faster initial setup (uses `--depth 1`)
- **Incremental mode**: Reduces LLM tokens by providing existing documentation context
- **Parallel area processing**: Currently sequential; could parallelize `generateAreaDocumentation()` calls

## Usage Examples

### Basic Generation

```typescript
const config = loadConfig();
const queryFn = createQueryFunction(config, repoPath);
const generator = new WikiGenerator(queryFn, config);
const structure = await crawler.crawl(repoPath);

const homePage = await generator.generateHomePage(structure);
const archOverview = await generator.generateArchitecturalOverview(structure);
```

### Writing to GitHub Wiki

```typescript
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

const pages = new Map([
  ['Home', homeContent],
  ['Architecture', archContent],
]);

await writer.writeDocumentation(pages);
```

### Incremental Updates

```typescript
// Enable incremental mode
process.env.INCREMENTAL_DOCS = 'true';

// Read existing page
const existingHome = await writer.readPage('Home');

// Generate with context
const updatedHome = await generator.generateHomePage(
  structure,
  existingHome // LLM preserves accurate sections
);
```

### Custom Repository Mode

```typescript
const repoManager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/wiki',
  token: process.env.GH_TOKEN,
  branch: 'master',
  mode: 'fresh', // Always clone from scratch
  shallow: true, // Faster but no history
});

await repoManager.prepare();
await repoManager.commit('Update docs');
await repoManager.push();
```
