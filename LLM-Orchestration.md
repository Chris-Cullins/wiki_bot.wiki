# LLM Orchestration

## Overview

The LLM Orchestration area is the core intelligence layer of the wiki generator. It manages all interactions with Large Language Models (LLMs) to transform repository code into structured documentation. This area abstracts away the complexity of different LLM providers (Anthropic Agent SDK, Claude CLI, Codex CLI) and provides a unified interface for generating wiki content through carefully crafted prompts.

**Core Responsibilities:**
- Orchestrating LLM queries to analyze repository structure and generate documentation
- Managing prompt templates for different documentation generation tasks
- Abstracting multiple LLM provider implementations behind a common interface
- Processing and normalizing LLM responses into valid Markdown wiki pages
- Providing test mode functionality for development without API costs

## Key Components

### `src/wiki-generator.ts`
The central orchestrator class that coordinates all documentation generation workflows. It consumes LLM queries and produces formatted wiki pages for home, architecture, and area-specific documentation.

### `src/prompt-loader.ts`
Simple utility for loading and variable-injecting prompt templates from Markdown files in `src/prompts/`.

### `src/query-factory.ts`
Factory function that creates the appropriate query implementation based on configuration, supporting three LLM providers and a test mode.

### `src/mock-agent-sdk.ts`
Test doubles that simulate LLM responses for development and CI/CD without hitting actual APIs.

### `src/prompts/*.md`
Template-based prompts that guide the LLM to generate specific documentation types with consistent structure and quality.

## How It Works

### 1. Query Creation Flow

```
Config → createQueryFunction() → QueryFunction
                ↓
    ┌───────────┴──────────┐
    │                      │
claude-cli          agent-sdk          test-mode
    │                      │                │
    ↓                      ↓                ↓
spawn CLI          @anthropic-ai     mockQuery()
```

The `createQueryFunction()` factory (src/query-factory.ts:15) examines the config and returns one of three implementations:
- **claude-cli**: Spawns the `claude` binary as a subprocess with system prompts
- **agent-sdk**: Uses the official `@anthropic-ai/claude-agent-sdk` package
- **test-mode**: Returns mock responses matching expected JSON/Markdown formats

### 2. Documentation Generation Workflow

Each documentation type follows this pattern:

```typescript
// 1. Load prompt template
const prompt = await loadPrompt('generate-home-page', { 
  structureText, 
  repoRoot 
});

// 2. Create query
const query = this.createQuery(prompt);

// 3. Collect response
const response = await this.collectResponseText(query);

// 4. Normalize output
const normalized = this.stripFenceWrappers(response);
const final = this.ensureHeading(normalized, 'Home');
```

### 3. Response Processing Pipeline

LLM responses go through several normalization stages (src/wiki-generator.ts:58-158):

1. **collectResponseText()**: Aggregates streaming/batch responses from different provider formats
2. **stripFenceWrappers()**: Removes markdown code fences that LLMs sometimes add
3. **ensureHeading()**: Guarantees proper H1 heading matching the page title
4. **ensureArchitectureOutline()**: Enforces specific section structure for Architecture pages

### 4. Prompt Template System

Prompts are Markdown files with `{{variable}}` placeholders (src/prompt-loader.ts:12):

```markdown
Repository Structure:
{{structureText}}

You have access to `{{repoRoot}}`.
```

Variables are replaced via regex before sending to the LLM, allowing dynamic context injection.

## Important Functions/Classes

### WikiGenerator Class

**Constructor** (src/wiki-generator.ts:20)
```typescript
constructor(
  _query: (params: { prompt: string; options?: any }) => Query,
  _config: Config,
  logger?: DebugLogger,
)
```
Initializes with a query function (from factory), configuration, and optional debug logger.

**generateHomePage()** (src/wiki-generator.ts:268)
- Generates the repository's main wiki landing page
- Uses `generate-home-page.md` or `update-home-page.md` prompt
- Returns Markdown with sections: Project Snapshot, Key Features, Architecture Highlights, Getting Started

**generateArchitecturalOverview()** (src/wiki-generator.ts:301)
- Creates high-level architecture documentation
- Enforces specific outline: Summary, Pattern, Directories, Areas, Interactions, Data Flow, Diagram
- Uses `ensureArchitectureOutline()` to validate section structure
- Ensures Mermaid diagram is properly fenced

**extractArchitecturalAreas()** (src/wiki-generator.ts:335)
- Parses Architecture.md to extract area names as JSON array
- Uses `extract-architectural-areas.md` prompt
- Returns `string[]` of area names for further processing

**identifyRelevantFiles()** (src/wiki-generator.ts:359)
- For a given architectural area, determines which files should be documented
- Validates returned paths against known files to prevent hallucination
- Filters duplicates and logs warnings for non-existent paths

**generateAreaDocumentation()** (src/wiki-generator.ts:428)
- Reads relevant source files and sends their content to LLM
- Formats file contents with `--- path ---` delimiters
- Returns area-specific documentation with Overview, Components, Implementation, Usage sections

### Query Factory

**createQueryFunction()** (src/query-factory.ts:18)
```typescript
function createQueryFunction(
  config: Config,
  repoPath: string,
  logger?: DebugLogger,
): QueryFunction
```
Central factory that selects the appropriate query implementation. Returns a function matching:
```typescript
type QueryFunction = (params: { prompt: string; options?: any }) => Query
```

**createClaudeCliQuery()** (src/query-factory.ts:38)
- Spawns `claude` CLI with `--add-dir` to give filesystem access
- Appends system prompt to enforce wiki formatting rules
- Yields single assistant message with complete output

**runCommand()** (src/query-factory.ts:64)
- Generic subprocess spawner with stdin/stdout/stderr handling
- Returns `{ stdout, stderr }` or throws on non-zero exit
- Detects "usage limit" messages in error output

### Prompt Loader

**loadPrompt()** (src/prompt-loader.ts:11)
```typescript
async function loadPrompt(
  promptName: string,
  variables: Record<string, string> = {},
): Promise<string>
```
Reads `src/prompts/${promptName}.md` and performs variable substitution. Simple but critical for keeping prompt logic separate from code.

### Mock Agent SDK

**createMockQuery()** (src/mock-agent-sdk.ts:7)
Returns a query function that yields realistic fake responses based on prompt content detection:
- JSON arrays for area extraction and file identification
- Structured Markdown for documentation generation
- No external API calls, ideal for CI/CD and development

**generateMockResponse()** (src/mock-agent-sdk.ts:26)
Pattern-matches prompts to return appropriate mock data. Checks for keywords like "json array", "home page", "architectural", "relevant files".

## Developer Notes

### Response Format Handling

The WikiGenerator handles **three different response formats** from providers (src/wiki-generator.ts:175-257):

1. **Mock messages**: `{ type: 'assistant', content: string }`
2. **SDK messages**: `{ type: 'assistant', message: { content: [{type:'text', text:string}] } }`
3. **Stream events**: `{ type: 'stream_event', event: { type: 'content_block_delta', delta: {...} } }`

The `collectResponseText()` method handles all three, prioritizing stream > SDK > mock.

### Architecture Page Validation

The `ensureArchitectureOutline()` method (src/wiki-generator.ts:169) is **highly opinionated** and enforces:
- Exactly these sections: Summary, Architectural Pattern, Key Directories, Architectural Areas, Component Interactions, Data Flow, Diagram
- Mermaid diagrams must be properly fenced (extracts from stray or fenced positions)
- Missing sections are auto-added with TODO placeholders

This ensures consistency across generated architecture docs.

### File Path Validation

When identifying relevant files (src/wiki-generator.ts:383), the code **validates every returned path** against the known file list:
```typescript
const knownFiles = new Set(allFiles);
if (!knownFiles.has(entry)) {
  console.warn(`Ignoring non-existent file path "${entry}"...`);
  continue;
}
```
This prevents LLM hallucination from breaking the documentation generation pipeline.

### CLI Provider System Prompt

The Claude CLI provider injects a hardcoded system prompt (src/query-factory.ts:11):
```
You are an expert technical writer generating polished GitHub wiki pages.
Always respond with complete Markdown documents...
Never return raw directory listings or commentary about your process.
```
This is **critical** for preventing the CLI from returning conversational responses instead of wiki content.

### Error Handling in runCommand

The `runCommand()` function (src/query-factory.ts:64) has special logic for:
- **ENOENT errors**: Detects missing CLI binaries and suggests installation
- **Usage limits**: Detects rate limiting from stdout/stderr
- **Non-zero exits**: Surfaces stderr or stdout in error messages for debugging

### Incremental Documentation Mode

The WikiGenerator checks `config.incrementalDocs` and switches prompt templates:
- `generate-*` → Full generation from scratch
- `update-*` → Passes existing doc and asks LLM to minimize changes

This reduces unnecessary churn in version control.

### Debug Logging

All major operations log to a `DebugLogger` instance:
```typescript
this._logger.debug('Loaded home page prompt', {
  promptName,
  length: prompt.length,
  prompt  // Full prompt content
});
```
Enable with `config.debug = true` to see prompt previews, response previews, and execution flow.

## Usage Examples

### Basic Documentation Generation

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { createQueryFunction } from './query-factory.js';
import type { FileNode } from './repo-crawler.js';

const config = {
  apiKey: process.env.ANTHROPIC_API_KEY,
  llmProvider: 'agent-sdk',
  repoPath: '/path/to/repo',
  debug: false,
};

const queryFn = createQueryFunction(config, config.repoPath);
const generator = new WikiGenerator(queryFn, config);

// Generate home page
const repoStructure: FileNode = { /* ... */ };
const homePage = await generator.generateHomePage(repoStructure);
console.log(homePage);
```

### Using Test Mode

```typescript
const testConfig = {
  ...config,
  testMode: true,  // No API calls
};

const mockQueryFn = createQueryFunction(testConfig, '/test/repo');
const testGenerator = new WikiGenerator(mockQueryFn, testConfig);

// Returns mock data instantly
const mockHome = await testGenerator.generateHomePage(repoStructure);
```

### Incremental Updates

```typescript
const incrementalConfig = {
  ...config,
  incrementalDocs: true,
};

const generator = new WikiGenerator(queryFn, incrementalConfig);

// Pass existing doc to minimize changes
const existingHome = await readFile('.wiki/Home.md', 'utf-8');
const updatedHome = await generator.generateHomePage(
  repoStructure,
  existingHome  // LLM will only update what changed
);
```

### Custom Prompt Variables

```typescript
import { loadPrompt } from './prompt-loader.js';

const customPrompt = await loadPrompt('generate-home-page', {
  structureText: 'src/\n  index.ts\n  config.ts',
  repoRoot: '/Users/dev/project',
  customVar: 'custom value',  // Additional variables
});
```

### Extracting and Documenting Areas

```typescript
// 1. Generate architecture
const archDoc = await generator.generateArchitecturalOverview(repoStructure);

// 2. Extract area names
const areas = await generator.extractArchitecturalAreas(archDoc);
// Returns: ['Configuration', 'Storage', 'Processing', ...]

// 3. For each area, identify files
const allFiles = ['src/config.ts', 'src/index.ts', /* ... */];
const configFiles = await generator.identifyRelevantFiles(
  'Configuration',
  allFiles,
  repoStructure
);
// Returns: ['src/config.ts', 'src/index.ts']

// 4. Generate area documentation
const configDoc = await generator.generateAreaDocumentation(
  'Configuration',
  configFiles
);
```

### Using Claude CLI Provider

```typescript
const cliConfig = {
  llmProvider: 'claude-cli',
  repoPath: '/path/to/repo',
  // No apiKey needed - uses local CLI auth
};

const cliQueryFn = createQueryFunction(cliConfig, cliConfig.repoPath);
const cliGenerator = new WikiGenerator(cliQueryFn, cliConfig);

// Uses `claude` binary with --add-dir for filesystem access
const result = await cliGenerator.generateHomePage(repoStructure);
```

### Debug Logging

```typescript
import { DebugLogger } from './logging.js';

const debugConfig = {
  ...config,
  debug: true,
};

const logger = new DebugLogger(true);
const debugGenerator = new WikiGenerator(queryFn, debugConfig, logger);

// Logs prompt previews, response previews, execution flow
const doc = await debugGenerator.generateHomePage(repoStructure);
```

---

**Related Documentation:**
- [Configuration Management](Configuration-Management.md) — Config schema and environment variables
- [Repository Crawling](Repository-Crawling.md) — FileNode structure and .gitignore handling
- [Wiki Storage](Wiki-Storage.md) — Git repository management and file writing
