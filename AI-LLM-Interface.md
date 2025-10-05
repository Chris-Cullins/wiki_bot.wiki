### Query Function Abstraction

The system uses dependency injection to support both real and mock query functions:

```typescript
constructor(
  private _query: (params: { prompt: string; options?: any }) => Query,
  private _config: Config
)
```

This pattern allows:
- **Production**: Use actual Claude Agent SDK via `query` from SDK
- **Testing**: Use `createMockQuery()` for zero-cost development
- **Flexibility**: Easy to add other AI providers in the future

### Response Handling Strategy

The `collectResponseText()` method implements a waterfall approach to handle multiple response formats:

1. **Stream Events** (`type: 'stream_event'`) - Real-time text deltas from SDK
2. **SDK Assistant Messages** (`type: 'assistant'` with `message` object) - Complete responses
3. **Mock Messages** (`type: 'assistant'` with `content` string) - Test mode responses

This ensures compatibility with both streaming and non-streaming response patterns.

### Content Extraction

The system handles two main content types:

**Text Content** (Markdown documentation):
- Extracted from `content_block_delta` or `text` blocks
- Stripped of markdown code fences
- Leading commentary removed to find first heading

**JSON Content** (Structured data):
- Architectural areas list
- File path arrays
- Parsed with error handling and fallback to empty arrays

## Important Functions/Classes

### WikiGenerator Core Methods

#### `generateHomePage(repoStructure: FileNode): Promise<string>`

Generates the wiki home page with project overview and navigation.

- Formats repository structure into readable text tree
- Loads `generate-home-page` prompt template
- Returns markdown with title, features, and architecture summary

#### `generateArchitecturalOverview(repoStructure: FileNode): Promise<string>`

Analyzes the codebase to identify architectural patterns and key areas.

- Examines directory structure and file organization
- Identifies 3-7 major architectural "slices" (e.g., "Configuration Management", "Storage Layer")
- Documents design patterns and technology stack

#### `extractArchitecturalAreas(architecturalOverview: string): Promise<string[]>`

Parses the architectural overview to extract a structured list of area names.

- Sends overview markdown to Claude
- Expects JSON array response
- Returns empty array on parse failure (safe fallback)

#### `identifyRelevantFiles(area: string, allFiles: string[], repoStructure: FileNode): Promise<string[]>`

Determines which files belong to a specific architectural area.

- Provides area name, full file list, and structure to Claude
- Returns 10-15 most relevant file paths
- Uses JSON array format for structured response

#### `generateAreaDocumentation(area: string, relevantFiles: string[]): Promise<string>`

Creates comprehensive developer documentation for a specific architectural area.

- Reads actual file contents from disk
- Formats files with `--- filename ---` separators
- Generates detailed markdown covering purpose, components, flow, and usage

### Response Processing Methods

#### `collectResponseText(query: Query): Promise<string>`

Aggregates text from async iterator, handling multiple message formats.

**Returns in priority order:**
1. Stream text (if any content present)
2. Assistant message text (if any content present)
3. Mock text (fallback)

#### `stripFenceWrappers(content: string): string`

Removes markdown code fences that Claude sometimes wraps around responses.

**Handles:**
- Language identifiers (e.g., ` ```markdown`, ` ```json`)
- Opening and closing fence detection
- Preserves inner content integrity

#### `stripLeadingCommentary(content: string): string`

Removes explanatory text before the first markdown heading.

**Use case:** Claude sometimes prefaces responses with "Here's the documentation..." before the actual markdown. This method strips that preamble.

### Mock SDK Functions

#### `createMockQuery(): (params) => Query`

Factory function that returns a mock query function matching the SDK interface.

#### `generateMockResponse(prompt: string): string`

Pattern-matches prompt content to return appropriate mock data.

**Detection Strategy:**
- Most specific patterns first (JSON array extraction)
- Content-based detection (keywords like "home page", "architectural")
- Area-specific file lists based on extracted area name
- Fallback to generic documentation template

## Developer Notes

### Gotchas and Best Practices

**1. Response Format Variability**

The Claude Agent SDK can return responses in multiple formats depending on configuration:
- Streaming events with deltas
- Complete assistant messages with content blocks
- Mixed formats in same session

**Solution:** The `collectResponseText()` waterfall approach handles all variants.

**2. JSON Parsing Failures**

When Claude returns JSON (areas, file lists), parsing can fail if response includes commentary or invalid JSON.

**Best Practice:** Always wrap `JSON.parse()` in try-catch and provide sensible fallbacks (empty arrays, etc.)

**3. Code Fence Wrapper Detection**

Claude may wrap responses in triple backticks with or without language identifiers.

**Solution:** `stripFenceWrappers()` uses regex to detect language labels and properly extract inner content.

**4. Prompt Specificity Matters**

Generic prompts produce generic documentation. The prompt templates are carefully crafted to:
- Request specific output formats (JSON arrays, markdown sections)
- Avoid asking for permission or tool usage descriptions
- Specify "ONLY return X" to minimize commentary

**5. Test Mode Configuration**

The `testMode` flag must be set early in the application lifecycle:

```typescript
const queryFn = config.testMode ? createMockQuery() : query;
```

Once set, it cannot be changed without restarting the application.

**6. File Reading and Path Resolution**

`generateAreaDocumentation()` reads files from disk using `repoPath` from config. Ensure:
- Paths are absolute or properly resolved
- File permissions allow reading
- Large binary files are excluded by the crawler

**7. Mock Response Pattern Matching**

The mock implementation uses case-insensitive substring matching. When adding new prompts:
- Check existing patterns to avoid conflicts
- Place most specific patterns first
- Test both real and mock modes

### Type Safety Considerations

The module uses TypeScript type guards extensively:

```typescript
private isMockAssistantMessage(message: unknown): message is { type: 'assistant'; content: string }
private isSDKAssistantMessage(message: unknown): message is SDKAssistantMessage
private isStreamEventMessage(message: unknown): message is SDKPartialAssistantMessage
```

These ensure safe property access on dynamically-typed message objects from the SDK.

### Error Handling Philosophy

The system prefers **graceful degradation** over throwing errors:

- Failed JSON parsing → Return empty array
- Failed file reading → Log warning, skip file
- No response text → Return fallback message with heading

This ensures the documentation generation workflow continues even if individual steps encounter issues.

## Usage Examples

### Basic Setup and Home Page Generation

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { query } from '@anthropic-ai/claude-agent-sdk';
import { loadConfig } from './config.js';

const config = loadConfig();
const wikiGenerator = new WikiGenerator(query, config);

// Generate home page
const repoStructure = await crawler.crawl('/path/to/repo');
const homePage = await wikiGenerator.generateHomePage(repoStructure);

console.log(homePage); // Markdown content
```

### Test Mode Usage

```typescript
import { createMockQuery } from './mock-agent-sdk.js';

// Enable test mode to avoid API costs
const mockQuery = createMockQuery();
const wikiGenerator = new WikiGenerator(mockQuery, config);

// All methods work the same, but use mock responses
const homePage = await wikiGenerator.generateHomePage(repoStructure);
```

### Complete Documentation Workflow

```typescript
// 1. Generate architectural overview
const archOverview = await wikiGenerator.generateArchitecturalOverview(repoStructure);

// 2. Extract areas
const areas = await wikiGenerator.extractArchitecturalAreas(archOverview);
// Returns: ["Configuration Management", "Storage Layer", ...]

// 3. Document each area
for (const area of areas) {
  // Find relevant files
  const files = await wikiGenerator.identifyRelevantFiles(
    area, 
    allFilePaths, 
    repoStructure
  );
  
  // Generate documentation
  const doc = await wikiGenerator.generateAreaDocumentation(area, files);
  
  // Save or publish doc
  await saveToWiki(area, doc);
}
```

### Custom Prompt Loading

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication Layer',
  fileContentText: '--- src/auth.ts ---\n...',
});

// prompt now contains the template with variables injected
```

### Extending with New Prompts

1. Create new template file: `src/prompts/my-new-prompt.md`
2. Add method to `WikiGenerator`:

```typescript
async myNewOperation(params: string): Promise<string> {
  const prompt = await loadPrompt('my-new-prompt', { params });
  
  const query = this._query({
    prompt,
    options: {
      apiKey: this._config.apiKey,
      baseURL: this._config.baseURL,
    },
  });
  
  return this.stripFenceWrappers(await this.collectResponseText(query));
}
