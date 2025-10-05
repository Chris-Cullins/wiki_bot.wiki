# Documentation Generation

## Overview

The Documentation Generation area is responsible for analyzing repository structure and source code to automatically generate comprehensive GitHub wiki documentation. This system uses AI-powered analysis (via Anthropic's Claude or other LLM providers) to transform raw code and file structures into polished, human-readable markdown documentation organized by architectural areas.

## Key Components

### Core Generation Engine

- **`wiki-generator.ts`** — Central orchestrator that manages the entire documentation generation pipeline. Handles LLM interactions, response parsing, and markdown normalization to ensure consistent output format.

- **`prompt-loader.ts`** — Template engine for loading and variable interpolation in prompt markdown files. Injects context like repository structure, file contents, and existing documentation into prompts.

- **`query-factory.ts`** — Provider abstraction layer supporting multiple LLM backends (Agent SDK, Claude CLI, Codex CLI). Handles command execution, response parsing, and error management for different AI providers.

### Persistence Layer

- **`github-wiki-writer.ts`** — Manages wiki repository operations including cloning, file writing, sidebar generation, and git operations (commit/push). Implements intelligent change detection to avoid unnecessary commits.

### Prompt Templates

Located in `src/prompts/`, these markdown files define the AI instructions:

- **`generate-home-page.md`** / **`update-home-page.md`** — Project overview and getting started guide
- **`generate-architectural-overview.md`** / **`update-architectural-overview.md`** — System architecture with Mermaid diagrams
- **`generate-area-documentation.md`** / **`update-area-documentation.md`** — Deep-dive documentation for specific architectural areas
- **`extract-architectural-areas.md`** — Identifies logical groupings within the codebase
- **`identify-relevant-files.md`** — Maps files to architectural areas

### Configuration

- **`config.ts`** — Centralized configuration loaded from environment variables, supporting multiple LLM providers, test mode, incremental updates, and git repository settings.

- **`index.ts`** — Application entry point orchestrating the complete documentation generation workflow.

## How It Works

### Generation Pipeline

1. **Repository Analysis** — The `RepoCrawler` (from Repository Crawling area) scans the codebase to build a file tree structure.

2. **Home Page Generation** — Using the `generate-home-page.md` prompt, the LLM analyzes the repository structure to create an overview page with setup instructions and directory explanations.

3. **Architecture Analysis** — The `generate-architectural-overview.md` prompt identifies architectural patterns, key technologies, and generates a Mermaid diagram representing component relationships.

4. **Area Extraction** — The LLM parses the architectural overview to extract distinct architectural areas (e.g., "Documentation Generation", "Repository Crawling").

5. **File Mapping** — For each area, the `identify-relevant-files.md` prompt maps source files to that architectural domain.

6. **Area Documentation** — Source code from relevant files is passed to `generate-area-documentation.md` to generate detailed developer documentation.

7. **Wiki Persistence** — `GitHubWikiWriter` commits and pushes all generated markdown files to the configured wiki repository.

### LLM Provider Abstraction

The `createQueryFunction()` in `query-factory.ts` returns a unified `Query` interface regardless of backend:

- **Agent SDK** — Direct API calls to Anthropic
- **Claude CLI** — Spawns `claude` subprocess with repository context
- **Codex CLI** — Executes `codex exec` and parses JSON-streamed responses
- **Test Mode** — Returns mock data to avoid API costs during development

### Response Processing

`WikiGenerator` implements robust response handling:

1. **Stream Collection** — Aggregates text from various message types (stream events, SDK messages, mock messages)
2. **Fence Stripping** — Removes markdown code fences that LLMs sometimes add around responses
3. **Heading Normalization** — Ensures proper heading hierarchy and title consistency
4. **Section Enforcement** — For architecture docs, validates required sections exist with fallback content
5. **Mermaid Diagram Extraction** — Isolates and properly formats Mermaid diagrams

### Incremental Updates

When `incrementalDocs` is enabled:

- Existing wiki pages are read via `wikiWriter.readPage()`
- Update-specific prompts receive both old content and new structure
- LLM determines what sections need refreshing
- Unchanged content is preserved, reducing API costs and maintaining manual edits

## Important Functions/Classes

### WikiGenerator Class

**`generateHomePage(repoStructure, existingDoc?): Promise<string>`**  
Generates or updates the Home wiki page. Loads the appropriate prompt template, injects repository structure, queries the LLM, and normalizes the response to ensure proper markdown heading hierarchy.

**`generateArchitecturalOverview(repoStructure, existingDoc?): Promise<string>`**  
Creates the Architecture page with standardized sections (Summary, Architectural Pattern, Key Directories, etc.). Enforces section structure via `ensureArchitectureOutline()` and validates Mermaid diagram syntax.

**`extractArchitecturalAreas(architecturalOverview): Promise<string[]>`**  
Parses the architecture document to identify discrete areas. Returns JSON array of area names or empty array on parse failure.

**`identifyRelevantFiles(area, allFiles, repoStructure): Promise<string[]>`**  
Maps files to architectural areas. Validates returned file paths against known files and filters out hallucinated paths with warning logs.

**`generateAreaDocumentation(area, relevantFiles, existingDoc?): Promise<string>`**  
Reads source files, formats them as prompt context, and generates comprehensive developer documentation covering purpose, components, implementation details, and usage examples.

**`collectResponseText(query): Promise<string>`**  
Handles the asynchronous query iteration, collecting text from stream events, SDK messages, or mock responses. Prioritizes streaming text over static message content.

**`ensureArchitectureOutline(content): Promise<string>`**  
Enforces the standard architecture document structure. Adds missing sections with TODO placeholders, extracts and properly formats Mermaid diagrams, and removes duplicate diagram sections.

### GitHubWikiWriter Class

**`writeDocumentation(pages: Map<string, string>): Promise<void>`**  
Main entry point for wiki persistence. Writes all pages, generates sidebar navigation, and commits/pushes changes if modifications were detected.

**`readPage(pageName): Promise<string | undefined>`**  
Retrieves existing wiki content for incremental updates. Returns `undefined` for non-existent pages.

**`writePages(pages): Promise<boolean>`**  
Writes individual wiki files with normalized content (trailing newlines). Uses `hasContentChanged()` to skip unchanged files, returning true if any updates occurred.

**`writeSidebar(pages): Promise<boolean>`**  
Generates `_Sidebar.md` with alphabetized navigation links. Ensures Home and Architecture pages appear first.

**`mapPageNameToFile(pageName): string`**  
Converts human-readable page names to filesystem-safe slugs (e.g., "Documentation Generation" → "Documentation-Generation").

### Query Factory Functions

**`createQueryFunction(config, repoPath, logger): QueryFunction`**  
Factory that returns the appropriate LLM query implementation based on configuration. Enables easy provider switching without changing caller code.

**`createClaudeCliQuery(repoPath, logger): QueryFunction`**  
Spawns `claude` CLI with system prompt and repository context, yielding response as an async iterator.

**`createCodexCliQuery(logger): QueryFunction`**  
Executes `codex exec --json` and parses JSON-streamed `agent_message` objects, concatenating multiple messages into final response.

**`runCommand(command, args, input, logger): Promise<{stdout, stderr}>`**  
Generic subprocess executor with error handling for missing commands (ENOENT) and non-zero exit codes.

## Developer Notes

### Prompt Engineering Best Practices

- **Explicit Outlines** — Prompts include markdown structure templates to guide LLM output format
- **No Commentary** — Prompts explicitly instruct: "Do not include analysis notes or tool usage descriptions" to prevent meta-discussion in generated docs
- **Direct Access Messaging** — Phrases like "You have direct filesystem access to `{{repoRoot}}`" prevent the LLM from asking for permissions in generated content

### Content Normalization Gotchas

- **Fence Wrapping** — LLMs often wrap responses in ` ```markdown` fences. `stripFenceWrappers()` handles this but relies on regex matching that may fail with unconventional fence syntax.
- **Heading Conflicts** — If a generated document's first line matches the intended title, `ensureHeading()` preserves it as-is. Otherwise, it downgrades the heading and adds a new `# Title`.
- **Mermaid Extraction** — The architecture outline enforcer looks for both fenced (` ```mermaid`) and unfenced (`graph TD`) Mermaid code. Unfenced diagrams are wrapped automatically.

### Error Handling Patterns

- **File Validation** — `identifyRelevantFiles()` cross-references LLM output against `allFiles` set to catch hallucinated file paths before attempting reads.
- **JSON Parsing** — Area extraction and file identification wrap `JSON.parse()` with try-catch, falling back to empty arrays rather than crashing.
- **Command Failures** — `runCommand()` provides specific error messages for missing commands vs. execution failures, aiding debugging.

### Performance Considerations

- **Incremental Mode** — Reduces API calls by only updating changed sections. Enable via `INCREMENTAL_DOCS=true`.
- **Shallow Clones** — Set `WIKI_REPO_SHALLOW=true` for faster wiki repository setup when history isn't needed.
- **Test Mode** — Use `TEST_MODE=true` during development to use mock responses and avoid API costs.

### Debugging

- Enable debug logging with `DEBUG=true` environment variable
- `DebugLogger` instances throughout the pipeline log:
  - Prompt previews before LLM calls
  - Response previews after collection
  - File operation details (reads, area mappings)
  - Command execution details (args, exit codes)

### Repository Modes

The wiki writer supports three modes via `WIKI_REPO_MODE`:

- **`fresh`** — Deletes and re-clones the wiki repository on each run
- **`incremental`** — Reuses existing clone, pulling latest changes
- **`reuse-or-clone`** — Uses existing clone if available, otherwise clones fresh

## Usage Examples

### Basic Generation

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { query } from '@anthropic-ai/claude-agent-sdk';
import { loadConfig } from './config.js';

const config = loadConfig();
const generator = new WikiGenerator(query, config);

const repoStructure = /* from RepoCrawler */;

// Generate home page
const homePage = await generator.generateHomePage(repoStructure);
console.log(homePage);

// Generate architecture overview
const architecture = await generator.generateArchitecturalOverview(repoStructure);

// Extract areas and generate area docs
const areas = await generator.extractArchitecturalAreas(architecture);
for (const area of areas) {
  const files = await generator.identifyRelevantFiles(area, allFiles, repoStructure);
  const doc = await generator.generateAreaDocumentation(area, files);
  // persist doc...
}
```

### Using Custom LLM Provider

```typescript
import { createQueryFunction } from './query-factory.js';

// Use Claude CLI instead of Agent SDK
const config = { ...loadConfig(), llmProvider: 'claude-cli' };
const queryFn = createQueryFunction(config, '/path/to/repo');

const generator = new WikiGenerator(queryFn, config);
```

### Incremental Updates

```typescript
const wikiWriter = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental', // reuse existing clone
});

// Read existing content
const existingHome = await wikiWriter.readPage('Home');

// Update with existing context
const updatedHome = await generator.generateHomePage(
  repoStructure,
  existingHome // LLM will preserve unchanged sections
);

// Write only if changed
await wikiWriter.writeDocumentation(new Map([['Home', updatedHome]]));
```

### Custom Prompt Loading

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-home-page', {
  structureText: 'src/\n  index.ts\n  config.ts',
  repoRoot: '/home/user/myproject'
});

// Prompt now has {{structureText}} and {{repoRoot}} replaced
```

### Testing Without API Calls

```bash
# .env file
TEST_MODE=true
REPO_PATH=/path/to/repo
```

```typescript
// Will use mock responses instead of real LLM
const config = loadConfig(); // testMode=true
const generator = new WikiGenerator(mockQuery, config);
```
