### Documentation Generation Stages

Each stage uses a specific prompt and processing approach:

| Stage | Method | Prompt File | Output Format |
|-------|--------|-------------|---------------|
| Home Page | `generateHomePage()` | `generate-home-page.md` | Markdown |
| Architecture Overview | `generateArchitecturalOverview()` | `generate-architectural-overview.md` | Markdown |
| Extract Areas | `extractArchitecturalAreas()` | `extract-architectural-areas.md` | JSON array |
| Identify Files | `identifyRelevantFiles()` | `identify-relevant-files.md` | JSON array |
| Area Docs | `generateAreaDocumentation()` | `generate-area-documentation.md` | Markdown |

### Mock Response Strategy

The mock implementation uses pattern matching on prompt content to determine appropriate responses:

```typescript
// Most specific patterns checked first
if (promptLower.includes('please provide only a json array')) {
  return JSON.stringify([...areas]);
}
if (promptLower.includes('home page')) {
  return '# Repository Overview\n...';
}
// Fallback for unmatched prompts
return '# Generated Documentation\n...';
```

This allows realistic testing of the entire pipeline without API costs.

## Important Functions/Classes

### `WikiGenerator.collectResponseText(query: Query): Promise<string>`
**Purpose:** Normalize responses from different message formats into plain text.

**Logic:**
1. Iterates through async query results
2. Type-checks each message using guard functions
3. Accumulates text from the appropriate source
4. Returns the most complete text available (stream > SDK > mock)

**Critical Detail:** Uses type guards (`isMockAssistantMessage`, `isSDKAssistantMessage`, `isStreamEventMessage`) to safely narrow TypeScript types before accessing properties.

---

### `WikiGenerator.stripFenceWrappers(content: string): string`
**Purpose:** Remove markdown code fences that Claude sometimes adds around responses.

**Logic:**
1. Finds first ` ``` ` fence and optional language identifier
2. Finds last closing ` ``` ` fence
3. Extracts inner content between fences
4. Falls back to stripping leading commentary if no valid fences found

**Why It Exists:** Claude may wrap JSON or markdown in code blocks; this ensures clean output for both JSON parsing and markdown files.

---

### `WikiGenerator.generateAreaDocumentation(area: string, relevantFiles: string[]): Promise<string>`
**Purpose:** Create comprehensive documentation for a specific architectural area.

**Flow:**
1. Read file contents from disk using `readFileContents()`
2. Format contents as `--- filename ---\ncontent` blocks
3. Load and interpolate the area documentation prompt
4. Query Claude with file contents and area name
5. Strip fences and return formatted markdown

**Performance Consideration:** Reads multiple files synchronously in sequence; could be optimized with `Promise.all()`.

---

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`
**Purpose:** Load prompt templates and inject runtime variables.

**Implementation:**
```typescript
// Simple regex-based replacement
for (const [key, value] of Object.entries(variables)) {
  const placeholder = `{{${key}}}`;
  prompt = prompt.replace(new RegExp(placeholder, 'g'), value);
}
```

**Important:** Uses global replacement (`/g` flag) to handle multiple occurrences of the same variable.

---

### `createMockQuery(): (params) => Query`
**Purpose:** Factory function that returns a mock query function matching the Agent SDK signature.

**Returns:** An async generator that yields mock assistant messages:
```typescript
return (async function* () {
  yield { type: 'assistant' as const, content: response };
})() as Query;
```

**Type Safety:** Casts to `Query` type to satisfy TypeScript's type checking while providing test implementation.

## Developer Notes

### Gotchas

1. **Response Format Variability**: The Agent SDK may return different message structures depending on streaming settings and API responses. Always use the type guard functions rather than assuming a specific format.

2. **Fence Stripping Order Matters**: The `stripFenceWrappers` function is critical for JSON parsing. If JSON responses are wrapped in code fences, `JSON.parse()` will fail. Always call this before parsing.

3. **Mock Pattern Matching Sequence**: In `mock-agent-sdk.ts`, check the most specific patterns first. The "JSON array" check must come before more general checks like "home page" to avoid incorrect responses.

4. **Environment Variable Precedence**: The entry point sets multiple environment variables (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL`) to ensure the Agent SDK can authenticate regardless of which variable names are used.

5. **Test Mode Activation**: Test mode is enabled via `TEST_MODE=true` environment variable. When active, API keys are optional (defaults to `'test-mode-key'`).

### Best Practices

- **Always use dependency injection** for the query function. This makes testing easier and allows runtime switching between real and mock implementations.

- **Validate JSON responses** in try-catch blocks with fallback behavior:
  ```typescript
  try {
    const areas = JSON.parse(response);
    return Array.isArray(areas) ? areas : [];
  } catch {
    console.warn('Failed to parse, using fallback');
    return [];
  }
  ```

- **Log prompt excerpts** when debugging, but avoid logging full file contents (can be massive):
  ```typescript
  console.warn('Response was:', response.substring(0, 200));
  ```

- **Separate concerns** by keeping prompt engineering in `.md` files rather than hardcoding prompts in TypeScript. This allows non-developers to refine prompts.

### Extension Points

**Planned but Not Implemented:**

- `updateDocumentationFromDiff()`: Will analyze git diffs and update relevant wiki pages
- `reviewDocumentation()`: Will provide pass/fail gates for PRs based on documentation quality

Both methods have placeholder implementations returning mock data. Implementing these will require:
1. New prompt templates for diff analysis and review criteria
2. Enhanced response parsing for structured feedback
3. Integration with git diff generation (see `git-repository-manager.ts`)

## Usage Examples

### Basic Documentation Generation

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { query } from '@anthropic-ai/claude-agent-sdk';
import { loadConfig } from './config.js';

const config = loadConfig();
const generator = new WikiGenerator(query, config);

// Generate home page
const repoStructure = /* ... from RepoCrawler ... */;
const homePage = await generator.generateHomePage(repoStructure);
console.log(homePage); // Markdown string
```

### Test Mode Usage

```typescript
import { createMockQuery } from './mock-agent-sdk.js';
import { WikiGenerator } from './wiki-generator.js';

// Enable test mode in config
process.env.TEST_MODE = 'true';
const config = loadConfig();

// Use mock query function
const mockQuery = createMockQuery();
const generator = new WikiGenerator(mockQuery, config);

// All operations use mock responses (no API calls)
const areas = await generator.extractArchitecturalAreas(overview);
// Returns: ["Configuration Management", "Data Processing", ...]
```

### Custom Prompt Loading

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication',
  fileContentText: '--- src/auth.ts ---\n...'
});

// prompt now contains the template with variables replaced
```

### Adding New Documentation Stages

To add a new documentation generation stage:

1. **Create prompt template**: `src/prompts/my-new-stage.md`
   ```markdown
   Analyze {{inputData}} and produce {{outputType}}.
   ```

2. **Add method to WikiGenerator**:
   ```typescript
   async generateMyStage(input: string): Promise<string> {
     const prompt = await loadPrompt('my-new-stage', { 
       inputData: input,
       outputType: 'detailed analysis'
     });
     
     const query = this._query({
       prompt,
       options: {
         apiKey: this._config.apiKey,
         baseURL: this._config.baseURL,
       },
     });
     
     return this.stripFenceWrappers(
       await this.collectResponseText(query)
     );
   }
   ```

3. **Add mock response** in `mock-agent-sdk.ts`:
   ```typescript
   if (promptLower.includes('my new stage')) {
     return '# My Stage Output\n...';
   }
   ```

4. **Integrate into main workflow** in `src/index.ts`:
   ```typescript
   const result = await wikiGenerator.generateMyStage(someInput);
   allDocs.set('MyStage', result);
   await persistDocs('my stage');
   ```

### Testing Response Processing

```typescript
// Test handling of different message formats
const generator = new WikiGenerator(mockQuery, config);

// The generator automatically handles:
// - Stream events with delta text
// - Complete SDK messages with content blocks
// - Simple mock messages

const text = await generator['collectResponseText'](query);
// Returns normalized string regardless of source format
