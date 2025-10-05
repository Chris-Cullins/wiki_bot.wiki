# Orchestration & Entry Point

## Overview

This area serves as the **main orchestration layer** for the wiki bot application. It coordinates the entire documentation generation pipeline, from repository crawling through LLM-powered content generation to wiki publication. The entry point (`src/index.ts`) orchestrates all major components, while supporting modules handle configuration, repository analysis, wiki generation, and LLM provider abstraction.

**Key Responsibilities:**
- Application initialization and configuration loading
- Repository structure crawling and file discovery
- Orchestrating the multi-stage wiki generation process
- Managing LLM provider abstraction (Agent SDK, Claude CLI, Codex CLI)
- Persisting generated documentation to GitHub wikis
- Providing extensible prompt loading and debug logging

## Key Components

### Core Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Application entry point; orchestrates the complete documentation generation workflow |
| `src/wiki-generator.ts` | Core wiki generation logic; interfaces with LLM providers to produce documentation |
| `src/repo-crawler.ts` | Repository file tree crawler with `.gitignore` support |
| `src/config.ts` | Configuration schema and environment variable loading |
| `src/query-factory.ts` | Factory for creating LLM query functions across multiple providers |
| `src/prompt-loader.ts` | Prompt template loader with variable substitution |

### Supporting Classes

- **`WikiGenerator`**: Generates all wiki pages (Home, Architecture, area-specific docs) by loading prompts, querying LLMs, and normalizing responses
- **`RepoCrawler`**: Builds a `FileNode` tree representation of the repository, respecting `.gitignore` patterns
- **`DebugLogger`**: Conditional debug logging utility (enabled via `Config.debug`)
- **`GitHubWikiWriter`**: Handles git operations for publishing documentation (imported from `./github/`)

## How It Works

### Initialization Flow

1. **Configuration Loading** (`loadConfig()` in `src/config.ts:70`)
   - Reads environment variables: `ANTHROPIC_API_KEY`, `REPO_PATH`, `WIKI_REPO_URL`, etc.
   - Determines LLM provider (`agent-sdk`, `claude-cli`, `codex-cli`)
   - Validates required credentials based on provider choice
   - Supports test mode (`TEST_MODE=true`) for local development without API costs

2. **Repository Path Resolution** (`src/index.ts:23-24`)
   - Uses `config.repoPath` if provided, otherwise defaults to `process.cwd()`

3. **LLM Provider Setup** (`createQueryFunction()` in `src/query-factory.ts:16`)
   - Returns appropriate `QueryFunction` based on `config.llmProvider`
   - For `agent-sdk`: Sets `ANTHROPIC_API_KEY` and `ANTHROPIC_BASE_URL` environment variables
   - For CLI providers: Returns wrapper functions that spawn child processes

### Documentation Generation Pipeline

The main workflow in `src/index.ts:73-150` follows these stages:

```
Repository Crawl → Home Page → Architecture → Extract Areas → Area Docs → Persist
```

**Stage 1: Repository Crawl** (`src/index.ts:64-67`)
```typescript
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);
```
- Builds a `FileNode` tree respecting `.gitignore` and default ignore patterns
- Extracts flat list of file paths for later analysis

**Stage 2: Home Page Generation** (`src/index.ts:108-113`)
```typescript
const homePage = await wikiGenerator.generateHomePage(repoStructure, existingHome);
allDocs.set('Home', homePage);
await persistDocs('home page');
```
- Loads prompt from `src/prompts/generate-home-page.md` (or `update-home-page.md` if incremental)
- LLM generates high-level project overview with repository structure context
- Incremental mode: Reuses existing wiki content if `config.incrementalDocs` enabled

**Stage 3: Architectural Overview** (`src/index.ts:116-125`)
```typescript
const archOverview = await wikiGenerator.generateArchitecturalOverview(repoStructure, existingArchitecture);
allDocs.set('Architecture', archOverview);
```
- Generates structured architecture document with enforced sections:
  - Summary, Architectural Pattern, Key Directories, Architectural Areas, Component Interactions, Data Flow, Diagram
- Uses `ensureArchitectureOutline()` to normalize LLM output and inject default Mermaid diagram if missing

**Stage 4: Extract Architectural Areas** (`src/index.ts:128-129`)
```typescript
const areas = await wikiGenerator.extractArchitecturalAreas(archOverview);
```
- Parses architecture document to identify logical areas (e.g., "Git Integration", "LLM Providers")
- Returns JSON array of area names

**Stage 5: Area Documentation** (`src/index.ts:132-149`)
```typescript
for (const area of areas) {
  const relevantFiles = await wikiGenerator.identifyRelevantFiles(area, filePaths, repoStructure);
  const doc = await wikiGenerator.generateAreaDocumentation(area, relevantFiles, existingAreaDoc);
  allDocs.set(sanitizePageName(area), doc);
  await persistDocs(`area ${area}`);
}
```
- For each area:
  1. LLM identifies relevant files from the full file list
  2. Reads file contents (via `readFileContents()`)
  3. Generates comprehensive area documentation with file context
  4. Persists immediately (incremental wiki updates)

### LLM Query Abstraction

The `WikiGenerator` interacts with LLMs through a provider-agnostic `Query` interface:

**Agent SDK Flow** (`src/wiki-generator.ts:44-46`)
```typescript
return this._query({
  prompt,
  options: { apiKey, baseURL, systemPrompt: { type: 'preset', preset: 'claude_code' } }
});
```

**Claude CLI Flow** (`src/query-factory.ts:43-57`)
- Spawns `claude` process with `--add-dir` flag for repository context
- Appends custom system prompt for wiki generation
- Reads stdout as markdown response

**Response Collection** (`src/wiki-generator.ts:48-76`)
- Iterates over async `Query` iterator
- Handles three message types:
  1. Mock messages (`{ type: 'assistant', content: string }`)
  2. Stream events (`SDKPartialAssistantMessage` with text deltas)
  3. SDK assistant messages (`SDKAssistantMessage` with content blocks)
- Extracts and concatenates text content

### Response Normalization

Raw LLM responses undergo multiple transformations:

1. **Fence Stripping** (`stripFenceWrappers()` in `src/wiki-generator.ts:78-102`)
   - Removes outer markdown code fences (e.g., `` ```markdown ... ``` ``)
   - Strips leading commentary before first heading

2. **Heading Enforcement** (`ensureHeading()` in `src/wiki-generator.ts:104-127`)
   - Ensures document starts with `# {Title}` matching the page name
   - Promotes existing headings if they don't match expected title

3. **Architecture Outline Enforcement** (`ensureArchitectureOutline()` in `src/wiki-generator.ts:143-194`)
   - Guarantees required sections exist (Summary, Architectural Pattern, etc.)
   - Extracts and normalizes Mermaid diagrams into dedicated "Diagram" section
   - Removes stray diagram blocks from body content

## Important Functions/Classes

### `loadConfig()` (src/config.ts:70)

Parses environment variables into typed configuration object. Supports provider fallbacks and validation.

**Key Logic:**
```typescript
const requiresAnthropicKey = llmProvider === 'agent-sdk';
if (!apiKey && !testMode && requiresAnthropicKey) {
  throw new Error('ANTHROPIC_AUTH_TOKEN or ANTHROPIC_API_KEY environment variable is required');
}
```

### `RepoCrawler.crawl()` (src/repo-crawler.ts:23-26)

**Signature:**
```typescript
async crawl(repoPath: string): Promise<FileNode>
```

**Behavior:**
- Builds ignore filter from `.gitignore` + default patterns
- Recursively traverses directory tree
- Returns root `FileNode` with nested `children`

**Default Ignore Patterns:**
```typescript
['node_modules/', '.git/', 'dist/', 'build/', '.next/', 'coverage/', '.cache/', '.wiki/', '.wiki.ao/']
```

### `WikiGenerator.generateAreaDocumentation()` (src/wiki-generator.ts:390-428)

**Signature:**
```typescript
async generateAreaDocumentation(
  area: string,
  relevantFiles: string[],
  existingDoc?: string
): Promise<string>
```

**Implementation Details:**
1. Reads file contents for all `relevantFiles`
2. Formats as `--- path ---\ncontent\n` blocks
3. Loads `generate-area-documentation.md` or `update-area-documentation.md` prompt
4. Queries LLM with file context
5. Normalizes response with `stripFenceWrappers()` and `ensureHeading()`

**Incremental Mode:**
- If `config.incrementalDocs` and `existingDoc` provided, uses `update-area-documentation` prompt
- Passes existing content to LLM for delta-based updates

### `createQueryFunction()` (src/query-factory.ts:16)

Factory function returning appropriate `QueryFunction` implementation.

**Provider Dispatch:**
```typescript
switch (config.llmProvider) {
  case 'claude-cli': return createClaudeCliQuery(repoPath, logger);
  case 'codex-cli': return createCodexCliQuery(logger);
  case 'agent-sdk':
  default: return agentQuery;
}
```

**Claude CLI Invocation:**
```bash
claude -p --append-system-prompt "{SYSTEM_PROMPT}" --add-dir {repoPath}
```

**Codex CLI Invocation:**
```bash
codex exec --json -
```
- Expects newline-delimited JSON output
- Parses `{ msg: { type: 'agent_message', message: string } }` format

### `loadPrompt()` (src/prompt-loader.ts:11)

**Signature:**
```typescript
async loadPrompt(
  promptName: string,
  variables: Record<string, string> = {}
): Promise<string>
```

**Variable Substitution:**
```typescript
const placeholder = `{{${key}}}`;
prompt = prompt.replace(new RegExp(placeholder, 'g'), value);
```

**Prompt Location:**
- Prompts stored in `src/prompts/{promptName}.md`
- Examples: `generate-home-page.md`, `extract-architectural-areas.md`

## Developer Notes

### Configuration Best Practices

1. **Test Mode for Development:**
   ```bash
   TEST_MODE=true npm start
   ```
   - Skips LLM API calls (uses mock responses)
   - Avoids API costs during local testing

2. **Incremental Documentation:**
   ```bash
   INCREMENTAL_DOCS=true WIKI_REPO_MODE=incremental npm start
   ```
   - Reuses existing wiki content
   - LLM only updates changed sections
   - Significantly reduces token usage

3. **Debug Logging:**
   ```bash
   DEBUG=true npm start
   ```
   - Logs prompt previews, response previews, and internal decisions
   - Essential for diagnosing LLM output issues

### Common Gotchas

1. **Agent SDK Environment Variables** (`src/index.ts:36-45`)
   - The Agent SDK reads `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` from `process.env`
   - Code explicitly sets these if `config.apiKey` is provided
   - **Gotcha:** Setting these *after* importing the SDK may not work; always set before import or via `.env`

2. **Page Name Sanitization** (`src/index.ts:89-99`)
   - Converts area names to valid wiki page names
   - Replaces `/\` with spaces, strips special chars
   - **Gotcha:** "Home" is case-insensitive special case; always normalized to `"Home"`

3. **Response Text Extraction Priority** (`src/wiki-generator.ts:56-68`)
   - Prefers stream text > assistant message text > mock text
   - **Gotcha:** If stream events contain partial text, they take precedence over complete assistant messages

4. **Architecture Outline Enforcement** (`src/wiki-generator.ts:143-194`)
   - Mermaid diagrams are forcibly moved to "Diagram" section
   - Stray `graph TD` blocks without fences are wrapped in code blocks
   - **Gotcha:** Hand-written Mermaid in prompts may be relocated unexpectedly

5. **File Path Normalization** (`src/repo-crawler.ts:110-116`)
   - Always uses forward slashes (`/`) regardless of OS
   - **Gotcha:** Ignore patterns must use forward slashes even on Windows

### Error Handling

- **Missing API Keys:** `loadConfig()` throws immediately if `agent-sdk` provider lacks credentials
- **Invalid LLM Responses:** JSON parsing failures (e.g., in `extractArchitecturalAreas()`) log warnings and return empty arrays
- **Non-existent Files:** `identifyRelevantFiles()` filters out hallucinated paths and logs warnings
- **CLI Command Failures:** `runCommand()` rejects with descriptive error including stderr output

### Extension Points

1. **Adding New LLM Providers:**
   - Add provider to `LlmProvider` type in `src/config.ts:3`
   - Implement `createXxxQuery()` function in `src/query-factory.ts`
   - Return async iterator matching `Query` interface

2. **Custom Prompts:**
   - Add `.md` file to `src/prompts/`
   - Use `{{variableName}}` placeholders
   - Call `loadPrompt('your-prompt-name', { variableName: value })`

3. **Additional Wiki Stages:**
   - Follow pattern in `src/index.ts:108-149`
   - Generate content via `wikiGenerator` method
   - Store in `allDocs` Map
   - Call `persistDocs(stage)` for incremental updates

## Usage Examples

### Running with Agent SDK

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export REPO_PATH="/path/to/your/repo"
export WIKI_REPO_URL="https://github.com/user/repo.wiki.git"
export GITHUB_TOKEN="ghp_..."

npm start
```

### Running with Claude CLI

```bash
export LLM_PROVIDER="claude-cli"
export REPO_PATH="/path/to/your/repo"
export WIKI_REPO_URL="https://github.com/user/repo.wiki.git"
export GITHUB_TOKEN="ghp_..."

npm start
```
- Requires `claude` CLI installed and authenticated
- No `ANTHROPIC_API_KEY` needed (CLI handles auth)

### Test Mode (No API Calls)

```bash
export TEST_MODE="true"
export REPO_PATH="/path/to/your/repo"

npm start
```
- Uses mock responses from `src/mock-agent-sdk.ts`
- Skips wiki writing (no `WIKI_REPO_URL` configured)

### Incremental Updates

```bash
export INCREMENTAL_DOCS="true"
export WIKI_REPO_MODE="incremental"
export WIKI_REPO_URL="https://github.com/user/repo.wiki.git"
export GITHUB_TOKEN="ghp_..."

npm start
```
- Reads existing wiki pages
- Passes to LLM as context for delta updates
- Useful for iterative documentation improvement

### Adding a Custom Prompt

**File:** `src/prompts/custom-analysis.md`
```markdown
Analyze the following repository structure and identify potential performance bottlenecks:

{{structureText}}
```

**Usage:**
```typescript
const prompt = await loadPrompt('custom-analysis', { 
  structureText: formatRepoStructure(repoStructure) 
});
const query = wikiGenerator['createQuery'](prompt); // Access private method or refactor
const analysis = await wikiGenerator['collectResponseText'](query);
```

### Debugging LLM Responses

```bash
DEBUG=true npm start 2>&1 | tee debug.log
```
- Logs all prompt previews and response previews
- Useful for diagnosing unexpected LLM output
- Check `debug.log` for full trace
