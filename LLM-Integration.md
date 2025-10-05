# LLM Integration

## CLI Provider Integration

**Claude CLI** (`src/query-factory.ts:68-81`):
```typescript
// Spawns: claude -p --append-system-prompt <system> < prompt
// Returns plain text output as assistant message
```

**Codex CLI** (`src/query-factory.ts:83-96`):
```typescript
// Spawns: codex exec --json - < prompt
// Parses JSON lines, extracts agent_message types
// Concatenates multiple messages with double newlines
```

Both CLI providers use `runCommand()` (`src/query-factory.ts:98-135`) which:
- Spawns child process with piped stdio
- Writes prompt to stdin
- Collects stdout/stderr
- Throws descriptive errors on ENOENT (command not found) or non-zero exit codes

### Documentation Generation Workflow

1. **Home Page** (`generateHomePage()`): Formats repo structure tree, loads generate/update prompt, strips fences, ensures heading
2. **Architecture** (`generateArchitecturalOverview()`): Same pattern but with architectural analysis prompt
3. **Area Extraction** (`extractArchitectualAreas()`): Parses JSON array from LLM response, handles malformed JSON gracefully
4. **File Identification** (`identifyRelevantFiles()`): Validates returned files exist in `allFiles`, deduplicates, warns on hallucinated paths
5. **Area Documentation** (`generateAreaDocumentation()`): Reads file contents via `readFileContents()`, formats as `--- path ---` blocks, generates comprehensive docs

## Important Functions/Classes

### WikiGenerator class

**Constructor** (`src/wiki-generator.ts:17-21`)
```typescript
constructor(
  private _query: (params: { prompt: string; options?: any }) => Query,
  private _config: Config
)
```
Dependency injection of query function and configuration.

**createQuery(prompt: string): Query** (`src/wiki-generator.ts:23-31`)
Wraps the injected query function with API credentials and system prompt configuration. Sets `systemPrompt: { type: 'preset', preset: 'claude_code' }` for agent-sdk provider.

**collectResponseText(query: Query): Promise<string>** (`src/wiki-generator.ts:33-62`)
Core response handling. Iterates through async message stream, distinguishing between:
- Mock messages: `{ type: 'assistant', content: string }`
- SDK messages: `{ type: 'assistant', message: { content: TextBlock[] } }`
- Stream events: `{ type: 'stream_event', event: { type: 'content_block_delta', delta: { text } } }`

**stripFenceWrappers(content: string): string** (`src/wiki-generator.ts:64-87`)
Intelligent fence removal that:
- Finds opening ``` and extracts language identifier
- Validates language is alphanumeric (prevents false positives)
- Finds matching closing ```
- Falls back to original content if malformed

**ensureHeading(content: string, title: string): string** (`src/wiki-generator.ts:89-110`)
Critical for wiki consistency:
- Normalizes title and first line for case-insensitive comparison
- If first line is matching H1, preserves it
- If first line is different heading, demotes it to H2 and adds H1 title
- If no heading, adds H1 title

**formatRepoStructure(node: FileNode, indent = ''): string** (`src/wiki-generator.ts:175-185`)
Recursive tree formatter that appends `/` to directories.

**readFileContents(repoPath: string, filePaths: string[]): Promise<Map<string, string>>** (`src/wiki-generator.ts:302-318`)
Reads multiple files in sequence, swallowing errors per-file with warnings. Returns map of path to content.

### createQueryFunction(config: Config): QueryFunction

**Location**: `src/query-factory.ts:21-33`

Factory pattern implementation that selects provider based on `config.llmProvider`:
- `'claude-cli'` → spawns claude CLI process
- `'codex-cli'` → spawns codex CLI process  
- `'agent-sdk'` (default) → returns official SDK query function

### loadPrompt(promptName: string, variables?: Record<string, string>): Promise<string>

**Location**: `src/prompt-loader.ts:11-25`

Simple but essential utility:
- Constructs path: `src/prompts/${promptName}.md`
- Reads file contents
- Replaces `{{key}}` placeholders with variable values using RegExp
- Returns interpolated prompt string

## Developer Notes

### Provider Selection Logic

The LLM provider is determined in `config.ts:31-43`:
```typescript
const rawProvider = process.env.LLM_PROVIDER?.toLowerCase();
// Accepts: 'claude-cli'/'claude', 'codex-cli'/'codex', 'agent-sdk'/'anthropic'
// Defaults to 'agent-sdk'
```

**When to use each provider:**
- **agent-sdk**: Production use with streaming support, requires `ANTHROPIC_API_KEY`
- **claude-cli**: Local development with Claude Desktop, custom system prompts work well
- **codex-cli**: Alternative CLI that outputs JSON, good for structured responses
- **test mode**: Set `TEST_MODE=true` to bypass all providers and use mocks

### System Prompt Configuration

The system prompt differs by provider:

**Agent SDK** (`src/wiki-generator.ts:28`):
```typescript
systemPrompt: { type: 'preset', preset: 'claude_code' }
```

**Claude CLI** (`src/query-factory.ts:9-12`):
```typescript
--append-system-prompt "You are an expert technical writer generating polished GitHub wiki pages..."
```

This ensures consistent documentation quality regardless of provider.

### Incremental Documentation Mode

When `INCREMENTAL_DOCS=true` and `existingDoc` is provided:
- Uses `update-*` prompts instead of `generate-*` prompts
- Passes existing content to LLM for intelligent merging
- Preserves accurate sections while updating outdated information
- Significantly reduces token usage for large wikis

**Example** (`src/wiki-generator.ts:193-196`):
```typescript
const useIncremental = this._config.incrementalDocs && existingDoc !== undefined;
const promptName = useIncremental ? 'update-home-page' : 'generate-home-page';
```

### Error Handling Gotchas

1. **CLI Command Not Found** (`query-factory.ts:119-121`):
   - Catches `ENOENT` error code
   - Throws descriptive message suggesting installation
   - Common when `claude` or `codex` not in PATH

2. **JSON Parsing Failures** (`wiki-generator.ts:252-257, 279-283`):
   - Always wrapped in try/catch
   - Logs warning with partial response for debugging
   - Returns empty array as safe fallback
   - Critical for `extractArchitecturalAreas()` and `identifyRelevantFiles()`

3. **File Read Failures** (`wiki-generator.ts:309-313`):
   - Catches per-file errors to avoid failing entire batch
   - Logs warning but continues processing
   - Missing files won't appear in documentation

4. **Hallucinated File Paths** (`wiki-generator.ts:271-276`):
   - LLM may return non-existent paths in JSON arrays
   - Validates against `knownFiles` set
   - Logs warnings for debugging prompt quality
   - Filters out invalid entries

### Type Guard Pattern

Extensive use of type guards for message handling (`src/wiki-generator.ts:112-162`):

```typescript
private isMockAssistantMessage(message: unknown): message is { type: 'assistant'; content: string }
private isSDKAssistantMessage(message: unknown): message is SDKAssistantMessage
private isStreamEventMessage(message: unknown): message is SDKPartialAssistantMessage
private isTextBlock(block: unknown): block is { type: 'text'; text: string }
private isTextDelta(delta: unknown): delta is { type: 'text_delta'; text: string }
```

These enable safe property access and proper TypeScript narrowing when handling untyped async iterator messages.

### Mock Response Logic

`mock-agent-sdk.ts:generateMockResponse()` uses string matching to detect prompt type:
- **Order matters**: Check for specific patterns first (JSON array extraction)
- **Fallback strategy**: Generic response if no pattern matches
- **Realistic data**: Mock architectural areas and file paths to simulate real workflow

This enables full application testing without API costs.

## Usage Examples

### Basic Setup

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const queryFn = createQueryFunction(config);
const generator = new WikiGenerator(queryFn, config);
```

### Generate Home Page

```typescript
const repoStructure: FileNode = {
  name: 'my-app',
  type: 'directory',
  children: [/* ... */]
};

const homePage = await generator.generateHomePage(repoStructure);
console.log(homePage); // "# Home\n\n## About This Project..."
```

### Extract and Document Architecture

```typescript
const architecture = await generator.generateArchitecturalOverview(repoStructure);
const areas = await generator.extractArchitecturalAreas(architecture);

for (const area of areas) {
  const allFiles = ['src/config.ts', 'src/index.ts', /* ... */];
  const relevantFiles = await generator.identifyRelevantFiles(area, allFiles, repoStructure);
  const areaDoc = await generator.generateAreaDocumentation(area, relevantFiles);
  
  console.log(`Generated ${area}.md with ${relevantFiles.length} files`);
}
```

### Incremental Update

```typescript
const config = loadConfig(); // INCREMENTAL_DOCS=true
const existingHome = await fs.readFile('.wiki/Home.md', 'utf-8');

const updatedHome = await generator.generateHomePage(
  repoStructure,
  existingHome  // Passes existing content to update prompt
);
```

### CLI Provider Configuration

```bash
# Use Claude CLI
export LLM_PROVIDER=claude-cli
# No API key needed when using local Claude

# Use Codex CLI
export LLM_PROVIDER=codex-cli

# Use Agent SDK (default)
export LLM_PROVIDER=agent-sdk
export ANTHROPIC_API_KEY=sk-ant-...

# Test mode (no API calls)
export TEST_MODE=true
```

### Custom Prompt Loading

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication',
  fileContentText: '--- src/auth.ts ---\nexport class Auth { ... }'
});

// Prompt now has {{area}} and {{fileContentText}} replaced
