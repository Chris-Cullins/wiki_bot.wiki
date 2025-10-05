# Wiki Generator

## Core Public Methods

**`generateHomePage(repoStructure, existingDoc?)`** - Creates the main wiki landing page with project overview, features, and navigation links.

**`generateArchitecturalOverview(repoStructure, existingDoc?)`** - Analyzes repository structure to identify architectural patterns, component relationships, and system boundaries.

**`extractArchitecturalAreas(architecturalOverview)`** - Parses the architectural overview to extract 3-7 distinct areas (returns JSON array of area names).

**`identifyRelevantFiles(area, allFiles, repoStructure)`** - Determines which files belong to a specific architectural area (returns JSON array of file paths).

**`generateAreaDocumentation(area, relevantFiles, existingDoc?)`** - Creates detailed developer documentation for a specific area by reading and analyzing source files.

**`updateDocumentationFromDiff(diff, existingDocs)`** - Placeholder for git diff-based incremental updates (TODO).

**`reviewDocumentation(diff, docChanges)`** - Placeholder for PR documentation quality gates (TODO).

## How It Works

### 1. Prompt Loading

All prompts are stored as markdown templates in `src/prompts/`:
- `generate-home-page.md` / `update-home-page.md`
- `generate-architectural-overview.md` / `update-architectural-overview.md`
- `generate-area-documentation.md` / `update-area-documentation.md`
- `extract-architectural-areas.md`
- `identify-relevant-files.md`

The `loadPrompt()` function reads these templates and injects variables using `{{variableName}}` placeholders.

### 2. Query Execution

```typescript
private createQuery(prompt: string): Query {
  return this._query({
    prompt,
    options: {
      apiKey: this._config.apiKey,
      baseURL: this._config.baseURL,
      systemPrompt: { type: 'preset', preset: 'claude_code' },
    },
  });
}
```

Uses the `claude_code` system prompt preset for technical documentation style.

### 3. Response Collection

The `collectResponseText()` method handles three response formats:
- **Stream events**: Text deltas from `content_block_delta` events
- **SDK assistant messages**: Content blocks from completed responses  
- **Mock messages**: Simple `{type: 'assistant', content: string}` for testing

It prioritizes stream text, falls back to assistant message content, then mock content.

### 4. Post-Processing

**`stripFenceWrappers(content)`** - Removes markdown code fences (` ```markdown `) that LLMs sometimes add around responses. Also strips leading commentary before the first heading.

**`ensureHeading(content, title)`** - Guarantees proper heading hierarchy:
- Wraps content with `# Title` if missing
- Normalizes existing top-level headings to level 1
- Demotes original top-level heading to level 2 if title doesn't match

**`stripLeadingCommentary(content)`** - Removes any explanatory text before the first `#` heading.

### 5. File Operations

`readFileContents(repoPath, filePaths)` - Reads source files for area documentation, returning a `Map<string, string>` of path to content.

`formatRepoStructure(node, indent)` - Recursively converts `FileNode` tree into indented text representation with `/` suffix for directories.

## Incremental Documentation Mode

When `config.incrementalDocs` is enabled and `existingDoc` is provided:
- Uses `update-*` prompts instead of `generate-*` prompts
- Passes existing content to LLM for comparison
- LLM preserves accurate sections and updates only outdated/missing information
- Reduces API costs and maintains human edits

## Integration with Other Components

**RepoCrawler** → Provides `FileNode` tree structure and file path lists

**GitHubWikiWriter** → Consumes generated pages via `writeDocumentation(pages)` method, reads existing pages via `readPage(pageName)` for incremental mode

**prompt-loader** → Supplies prompt templates with variable injection

**Config** → Controls API settings, repository path, and feature flags like `incrementalDocs`

## Important Implementation Details

### Type Guards

The generator uses TypeScript type guards to handle different message formats:
- `isMockAssistantMessage()` - Detects test/mock responses
- `isSDKAssistantMessage()` - Detects Claude SDK message objects
- `isStreamEventMessage()` - Detects streaming events
- `isTextBlock()` / `isTextDelta()` - Extract text from content blocks

### Error Handling

- JSON parsing failures (in `extractArchitecturalAreas`, `identifyRelevantFiles`) log warnings and return empty arrays
- File read errors log warnings but don't halt execution
- Non-existent file paths suggested by LLM are filtered out with warnings

### Content Normalization

All generated content is normalized to:
- Use proper heading hierarchy (title as `#`, subheadings as `##`)
- Remove code fences and commentary
- Strip leading/trailing whitespace

## Developer Notes

**Prompt Engineering**: The prompts explicitly instruct the LLM to return "only the finished Markdown" without commentary to avoid post-processing complexity.

**Heading Strategy**: The dual-level heading approach (`ensureHeading`) ensures wiki pages have consistent navigation while allowing LLM-generated subheadings.

**Stream vs Batch**: The response collector handles both streaming and batch responses, prioritizing streams for better UX during long generations.

**File Path Validation**: `identifyRelevantFiles()` validates all LLM-suggested paths against the known file list to prevent hallucinated paths.

**Future Enhancements**: The placeholder methods (`updateDocumentationFromDiff`, `reviewDocumentation`) indicate planned features for git-aware updates and quality gates.

## Usage Example

```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);

const config = loadConfig();
const query = createQueryFunction(config);
const wikiGenerator = new WikiGenerator(query, config);

// Generate core pages
const home = await wikiGenerator.generateHomePage(repoStructure);
const architecture = await wikiGenerator.generateArchitecturalOverview(repoStructure);

// Extract areas and generate detailed docs
const areas = await wikiGenerator.extractArchitecturalAreas(architecture);
for (const area of areas) {
  const relevant = await wikiGenerator.identifyRelevantFiles(area, filePaths, repoStructure);
  if (!relevant.length) continue;
  const page = await wikiGenerator.generateAreaDocumentation(area, relevant);
  // Persist with GitHubWikiWriter
}
```

For incremental updates, pass existing content:
```typescript
const writer = new GitHubWikiWriter(options);
const existingHome = await writer.readPage('Home');
const updatedHome = await wikiGenerator.generateHomePage(repoStructure, existingHome);
