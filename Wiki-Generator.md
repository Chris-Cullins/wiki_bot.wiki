### Documentation Generation Pipeline

**Stage 1: Home Page**
```typescript
const homePage = await wikiGenerator.generateHomePage(repoStructure);
```
Analyzes the repository structure tree and generates a welcoming Home page with project overview, features, and navigation.

**Stage 2: Architectural Overview**
```typescript
const archOverview = await wikiGenerator.generateArchitecturalOverview(repoStructure);
```
Identifies architectural patterns, key directories, and main system components. This serves as the foundation for area extraction.

**Stage 3: Area Extraction**
```typescript
const areas = await wikiGenerator.extractArchitecturalAreas(archOverview);
```
Parses the architectural overview to extract a structured list of architectural areas (e.g., "Authentication", "Data Layer", "API Services").

**Stage 4: File Identification**
```typescript
const relevantFiles = await wikiGenerator.identifyRelevantFiles(area, filePaths, repoStructure);
```
For each area, determines which files in the repository are most relevant for documentation (typically limited to 10-15 files per area).

**Stage 5: Area Documentation**
```typescript
const doc = await wikiGenerator.generateAreaDocumentation(area, relevantFiles);
```
Reads the content of relevant files and generates comprehensive developer documentation including overview, key components, implementation details, and usage examples.

### Response Processing

The `WikiGenerator` handles three types of responses from the query function:

1. **Stream Events**: Real-time text deltas from the Claude Agent SDK
2. **SDK Assistant Messages**: Complete message objects with content blocks
3. **Mock Messages**: Simplified test responses

The `collectResponseText()` method unifies these formats into a single string output.

### Content Normalization

Generated documentation often includes markdown code fences or leading commentary. The `stripFenceWrappers()` and `stripLeadingCommentary()` methods clean up responses to extract only the relevant markdown content.

## Important Functions/Classes

### `WikiGenerator`

**Constructor**
```typescript
constructor(
  private _query: (params: { prompt: string; options?: any }) => Query,
  private _config: Config
)
```
Accepts a query function and configuration. The query function abstraction enables both production (real API) and test modes (mock responses).

**`generateHomePage(repoStructure: FileNode): Promise<string>`**

Generates the wiki's main landing page. Returns markdown content suitable for a `Home.md` page.

**`generateArchitecturalOverview(repoStructure: FileNode): Promise<string>`**

Analyzes repository structure and creates an `Architecture.md` page documenting patterns, areas, and component interactions.

**`extractArchitecturalAreas(architecturalOverview: string): Promise<string[]>`**

Parses the architectural overview to extract a JSON array of area names. Includes error handling for parse failures.

**`identifyRelevantFiles(area: string, allFiles: string[], repoStructure: FileNode): Promise<string[]>`**

Returns a filtered list of file paths most relevant to a given architectural area. Uses AI to intelligently map files to domains.

**`generateAreaDocumentation(area: string, relevantFiles: string[]): Promise<string>`**

Reads file contents and generates comprehensive documentation for a specific architectural area. This is the most detailed documentation type.

**`formatRepoStructure(node: FileNode, indent = ''): string`**

Recursively converts a `FileNode` tree into a human-readable indented structure. Used in prompts to give the AI context about repository layout.

**`collectResponseText(query: Query): Promise<string>`**

Iterates through query response messages and extracts text content. Handles multiple message formats with graceful fallbacks.

**`stripFenceWrappers(content: string): string`**

Removes markdown code fences (`` ``` ``) that sometimes wrap AI-generated documentation. Also strips language identifiers like `markdown` or `md`.

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`

Loads a prompt template from the `src/prompts/` directory and injects variables using `{{variableName}}` placeholders. This pattern separates prompt engineering from code logic.

## Developer Notes

### Prompt Engineering

All prompts follow a consistent structure:
1. Context setting (role definition)
2. Input data (repository structure, file contents, etc.)
3. Task description with specific deliverables
4. Output requirements (format, tone, restrictions)

The output requirements section is critical—it instructs the AI to return only finished markdown without meta-commentary or process descriptions.

### Error Handling

- JSON parsing operations (area extraction, file identification) include try-catch blocks with fallback to empty arrays
- File reading operations log warnings but don't fail the overall process
- The query response collection prioritizes stream events > SDK messages > mock messages

### Test Mode

When `config.testMode` is enabled, the application uses a mock query function instead of the real Claude Agent SDK. This enables:
- Local testing without API costs
- CI/CD integration without live API keys
- Faster development iteration

### Performance Considerations

- **Sequential Processing**: Areas are documented one at a time to avoid overwhelming the API with concurrent requests
- **File Limits**: `identifyRelevantFiles` is prompted to return only 10-15 files per area to control token usage
- **Incremental Persistence**: Documentation is written to the wiki after each major stage, providing checkpoints in long-running operations

### Response Format Handling

The WikiGenerator must handle three different response formats because:
1. **Production** uses Claude Agent SDK with streaming events
2. **Mock mode** uses simplified message objects
3. **Future SDK versions** might use different message formats

The type guards (`isMockAssistantMessage`, `isSDKAssistantMessage`, `isStreamEventMessage`) ensure correct handling across all scenarios.

### Content Cleaning

AI-generated content often includes:
- Markdown code fences for formatting
- Leading explanatory text before the actual content
- Inconsistent heading placement

The `stripFenceWrappers` and `stripLeadingCommentary` methods normalize output to ensure clean, consistent wiki pages.

## Usage Examples

### Basic Usage in Main Pipeline

```typescript
// Initialize
const wikiGenerator = new WikiGenerator(query, config);

// Generate home page
const homePage = await wikiGenerator.generateHomePage(repoStructure);
allDocs.set('Home', homePage);

// Generate architectural overview
const archOverview = await wikiGenerator.generateArchitecturalOverview(repoStructure);
allDocs.set('Architecture', archOverview);

// Extract and document areas
const areas = await wikiGenerator.extractArchitecturalAreas(archOverview);
for (const area of areas) {
  const relevantFiles = await wikiGenerator.identifyRelevantFiles(area, filePaths, repoStructure);
  const doc = await wikiGenerator.generateAreaDocumentation(area, relevantFiles);
  allDocs.set(area, doc);
}
```

### Using Test Mode

```typescript
import { createMockQuery } from './mock-agent-sdk.js';

const config = { ...baseConfig, testMode: true };
const mockQuery = createMockQuery();
const wikiGenerator = new WikiGenerator(mockQuery, config);

// All methods work the same, but use mock responses
const homePage = await wikiGenerator.generateHomePage(repoStructure);
```

### Custom Prompt Loading

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

const prompt = await loadPrompt('generate-home-page', {
  structureText: formatRepoStructure(repoStructure)
});

// Prompt now contains the template with variables injected
```

### Handling Repository Structure

```typescript
// Convert FileNode tree to readable format
const structureText = wikiGenerator['formatRepoStructure'](repoStructure);
// Output:
// root/
//   src/
//     index.ts
//     config.ts
//   package.json
