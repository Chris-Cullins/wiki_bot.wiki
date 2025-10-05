### 2. Multi-Phase Documentation Workflow

**Phase 1: Home Page Generation**
- Analyzes repository structure
- Generates a comprehensive overview with project description, features, and architecture summary
- Uses `generate-home-page.md` prompt template

**Phase 2: Architectural Overview**
- Identifies architectural patterns (MVC, microservices, layered, etc.)
- Documents key directories and system boundaries
- Lists 3-7 main architectural areas
- Uses `generate-architectural-overview.md` prompt template

**Phase 3: Area Extraction**
- Parses the architectural overview to extract area names
- Returns a JSON array of architectural areas
- Uses `extract-architectural-areas.md` prompt template

**Phase 4: File Mapping**
- For each area, identifies 10-15 most relevant files
- Uses repository structure and file paths to map components
- Uses `identify-relevant-files.md` prompt template

**Phase 5: Detailed Documentation**
- Reads actual file contents for each area
- Generates comprehensive developer documentation
- Covers overview, components, flow, functions, gotchas, and examples
- Uses `generate-area-documentation.md` prompt template

### 3. Response Processing

The `WikiGenerator` handles three types of response formats from the Agent SDK:

**Stream Events** (Primary Mode)
```typescript
if (this.isStreamEventMessage(message)) {
  streamText += this.extractTextFromStreamEvent(message.event);
}
```
Processes `content_block_delta` events with incremental text chunks.

**SDK Assistant Messages**
```typescript
if (this.isSDKAssistantMessage(message)) {
  assistantText += this.extractTextFromContentBlocks(message.message?.content);
}
```
Extracts text from structured content blocks.

**Mock Messages** (Test Mode)
```typescript
if (this.isMockAssistantMessage(message)) {
  mockText += message.content;
}
```
Handles simplified mock responses during testing.

### 4. Response Post-Processing

Generated content undergoes two cleanup stages:

**Fence Wrapper Removal**
```typescript
stripFenceWrappers(content: string): string
```
Removes markdown code fences (` ```markdown ... ``` `) that Claude sometimes wraps responses in, extracting the inner content.

**Leading Commentary Removal**
```typescript
stripLeadingCommentary(content: string): string
```
Strips any preamble text before the first markdown heading, ensuring clean documentation output.

### 5. Prompt Template System

The prompt loader implements a simple but effective variable injection system:

```typescript
export async function loadPrompt(
  promptName: string,
  variables: Record<string, string> = {},
): Promise<string> {
  const promptPath = join(__dirname, `${promptName}.md`);
  let prompt = await readFile(promptPath, 'utf-8');

  for (const [key, value] of Object.entries(variables)) {
    const placeholder = `{{${key}}}`;
    prompt = prompt.replace(new RegExp(placeholder, 'g'), value);
  }

  return prompt;
}
```

Variables are injected using regex replacement, enabling dynamic prompt customization at runtime.

## Important Functions/Classes

### `WikiGenerator` Class

**Constructor**
```typescript
constructor(
  private _query: (params: { prompt: string; options?: any }) => Query,
  private _config: Config
)
```
Accepts a query function (either real Agent SDK or mock) and configuration object. This dependency injection pattern enables testing and flexibility.

**`collectResponseText(query: Query): Promise<string>`**
Iterates through streaming responses and aggregates text content. Prioritizes stream events, falls back to SDK messages, then mock messages.

**`generateHomePage(repoStructure: FileNode): Promise<string>`**
Creates the repository overview page by formatting the file tree and sending it to Claude with the home page prompt.

**`generateArchitecturalOverview(repoStructure: FileNode): Promise<string>`**
Analyzes repository structure to identify architectural patterns, key directories, and system boundaries.

**`extractArchitecturalAreas(architecturalOverview: string): Promise<string[]>`**
Parses architecture documentation to extract a JSON array of area names. Includes error handling for malformed JSON responses.

**`identifyRelevantFiles(area: string, allFiles: string[], repoStructure: FileNode): Promise<string[]>`**
Maps files to architectural areas using AI-powered analysis. Returns a curated list of 10-15 most relevant files per area.

**`generateAreaDocumentation(area: string, relevantFiles: string[]): Promise<string>`**
The most detailed generation phase. Reads actual file contents, sends them to Claude with area-specific context, and generates comprehensive developer documentation.

**`formatRepoStructure(node: FileNode, indent = ''): string`**
Recursively converts the file tree into a human-readable hierarchical string format for inclusion in prompts.

### Type Guards

The generator includes several TypeScript type guards for runtime type safety:

- `isMockAssistantMessage()` - Identifies mock response format
- `isSDKAssistantMessage()` - Identifies SDK assistant message format
- `isStreamEventMessage()` - Identifies stream event format
- `isTextBlock()` - Identifies text content blocks
- `isTextDelta()` - Identifies incremental text deltas

These enable safe extraction of text from dynamically-typed Agent SDK responses.

## Developer Notes

### Prompt Engineering Best Practices

1. **Be Explicit About Output Format**: Always specify "Return only the finished Markdown" to avoid commentary
2. **Provide Context**: Include repository structure, file contents, and area names for better results
3. **Request JSON for Parsing**: When extracting structured data, explicitly request JSON-only output
4. **Set Expectations**: Clarify tone (professional, developer-focused) and length requirements

### Response Processing Gotchas

1. **Multiple Response Formats**: The Agent SDK may return different message types (stream events, SDK messages) depending on configuration. The collector handles all formats but prioritizes stream events.

2. **Fence Wrapper Handling**: Claude occasionally wraps markdown responses in code fences. The `stripFenceWrappers()` function removes these, but the regex assumes well-formed fences. Malformed responses may pass through unmodified.

3. **JSON Parsing Failures**: `extractArchitecturalAreas()` and `identifyRelevantFiles()` parse JSON responses. If Claude returns invalid JSON (common with conversational responses), these methods return empty arrays rather than throwing errors.

4. **File Read Errors**: `readFileContents()` includes error handling for missing/unreadable files. Failed reads log warnings but don't abort the generation process.

### Performance Considerations

- **Sequential Area Processing**: Areas are documented sequentially, not in parallel. This is intentional to manage API rate limits and token usage.
- **File Content Loading**: All relevant files for an area are loaded into memory simultaneously. For areas with many large files, this could consume significant memory.
- **Streaming Response Collection**: The entire streamed response is collected before processing. For very long responses, consider implementing incremental processing.

### Configuration and Testing

**Test Mode**
```typescript
const queryFn = config.testMode ? createMockQuery() : query;
```
Test mode bypasses Agent SDK calls entirely, using mock responses instead. This is invaluable for:
- Developing prompt templates without API costs
- Testing error handling and edge cases
- CI/CD pipeline validation

**API Configuration**
The system respects standard Anthropic environment variables:
- `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` - Authentication
- `ANTHROPIC_BASE_URL` - Custom API endpoint (for testing or private deployments)

### Future Expansion Hooks

The `WikiGenerator` includes stub methods for planned Phase 3 functionality:

**`updateDocumentationFromDiff(diff: string, existingDocs: Map<string, string>)`**
Placeholder for incremental documentation updates based on git diffs. Will analyze code changes and update only affected documentation sections.

**`reviewDocumentation(diff: string, docChanges: Map<string, string>)`**
Placeholder for PR documentation quality gates. Will assess documentation completeness and provide pass/fail feedback.

## Usage Examples

### Basic Documentation Generation

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { query } from '@anthropic-ai/claude-agent-sdk';
import { loadConfig } from './config.js';

const config = loadConfig();
const generator = new WikiGenerator(query, config);

// Generate home page
const repoStructure = await crawler.crawl(repoPath);
const homePage = await generator.generateHomePage(repoStructure);
```

### Multi-Phase Documentation Workflow

```typescript
// Phase 1: Home page
const homePage = await generator.generateHomePage(repoStructure);

// Phase 2: Architecture overview
const archOverview = await generator.generateArchitecturalOverview(repoStructure);

// Phase 3: Extract areas
const areas = await generator.extractArchitecturalAreas(archOverview);

// Phase 4-5: Document each area
for (const area of areas) {
  const relevantFiles = await generator.identifyRelevantFiles(
    area, 
    allFilePaths, 
    repoStructure
  );
  const doc = await generator.generateAreaDocumentation(area, relevantFiles);
}
```

### Custom Prompt Variables

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication',
  fileContentText: '--- src/auth/login.ts ---\n...',
});
```

### Test Mode for Development

```typescript
// In .env
TEST_MODE=true

// The system automatically uses mock responses
const config = loadConfig();
const queryFn = config.testMode ? createMockQuery() : query;
const generator = new WikiGenerator(queryFn, config);

// No API calls made, instant responses for testing
const homePage = await generator.generateHomePage(repoStructure);
