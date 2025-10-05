### Incremental Persistence Strategy

After each major documentation stage completes, the orchestrator calls `persistDocs()` to write changes to the wiki. This incremental approach ensures:

- Progress is saved even if later stages fail
- Users can see partial results during long-running generations
- Resource cleanup is minimized if the process is interrupted

### Configuration System

The `Config` interface provides a comprehensive configuration model:

```typescript
interface Config {
  apiKey: string;           // Anthropic API authentication
  baseURL?: string;         // Optional API base URL override
  repoUrl?: string;         // Target GitHub repository
  repoPath?: string;        // Local repository path
  githubToken?: string;     // Wiki write authentication
  wikiRepoUrl?: string;     // Wiki repository Git URL
  wikiRepoPath?: string;    // Local wiki checkout path
  wikiRepoBranch?: string;  // Target wiki branch
  wikiCommitMessage?: string;
  wikiRepoMode?: RepositoryMode;
  wikiRepoShallow?: boolean;
  testMode?: boolean;       // Enable mock SDK
}
```

Environment variable mapping is flexible, supporting multiple naming conventions (e.g., `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`).

## Important Functions/Classes

### `main()` - Application Entry Point

The main orchestration function that executes the complete documentation generation workflow.

**Key Responsibilities:**
- Initialize configuration and query function
- Coordinate repository crawling
- Execute multi-stage documentation generation
- Manage wiki persistence with incremental saves

**Error Handling:**
Wrapped in a try-catch that logs fatal errors and exits with code 1 on failure.

### `WikiGenerator` Class

The AI-powered documentation generation engine.

**Constructor:**
```typescript
constructor(
  private _query: (params: { prompt: string; options?: any }) => Query,
  private _config: Config
)
```

Takes a query function (real or mock) and configuration, enabling dependency injection for testing.

**Core Methods:**

- **`generateHomePage(repoStructure: FileNode): Promise<string>`**
  - Creates the wiki home page from repository structure
  - Loads the `generate-home-page` prompt template
  - Returns formatted markdown content

- **`generateArchitecturalOverview(repoStructure: FileNode): Promise<string>`**
  - Analyzes codebase structure to identify major architectural patterns
  - Generates high-level system documentation
  - Returns markdown architectural overview

- **`extractArchitecturalAreas(architecturalOverview: string): Promise<string[]>`**
  - Parses the architectural overview to extract distinct areas
  - Returns JSON array of area names
  - Includes fallback handling for parse failures

- **`identifyRelevantFiles(area: string, allFiles: string[], repoStructure: FileNode): Promise<string[]>`**
  - Uses AI to determine which files belong to a specific architectural area
  - Returns filtered file path array
  - Handles parse failures gracefully

- **`generateAreaDocumentation(area: string, relevantFiles: string[]): Promise<string>`**
  - Reads actual file contents for relevant files
  - Generates comprehensive documentation for the architectural area
  - Returns markdown documentation page

**Response Parsing:**

The `WikiGenerator` includes sophisticated response handling to support multiple SDK formats:

- **Mock responses**: Plain text content from test mode
- **Stream events**: Real-time text deltas from Agent SDK streaming
- **SDK messages**: Complete message blocks with content arrays

The `stripFenceWrappers()` method removes markdown code fences that the AI might add around responses, ensuring clean markdown output.

### `RepoCrawler` Class

File system analyzer that builds a hierarchical repository representation.

**Constructor:**
Initializes with a predefined set of ignored paths (`node_modules`, `.git`, `dist`, `build`, `.next`, `coverage`, `.cache`).

**Key Methods:**

- **`crawl(repoPath: string): Promise<FileNode>`**
  - Entry point for repository analysis
  - Returns complete file tree starting from root

- **`crawlDirectory(dirPath: string, rootPath: string): Promise<FileNode>`**
  - Recursive directory traversal implementation
  - Filters ignored paths automatically
  - Builds `FileNode` tree with relative paths

- **`getFilePaths(tree: FileNode): string[]`**
  - Flattens the tree structure into a simple file path array
  - Used for file identification during area documentation

**FileNode Structure:**
```typescript
interface FileNode {
  name: string;
  path: string;  // Relative to repository root
  type: 'file' | 'directory';
  children?: FileNode[];
}
```

### `loadConfig()` - Configuration Loader

Loads and validates application configuration from environment variables.

**Validation:**
- Requires API key unless `TEST_MODE=true`
- Throws error if API key is missing in production mode
- Validates repository mode enum values

**Environment Variables:**
- `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`
- `ANTHROPIC_BASE_URL`
- `REPO_URL`, `REPO_PATH`
- `GITHUB_TOKEN` or `GH_TOKEN`
- `GITHUB_WIKI_URL` or `WIKI_REPO_URL`
- `GITHUB_WIKI_PATH` or `WIKI_REPO_PATH`
- `GITHUB_WIKI_BRANCH`
- `GITHUB_WIKI_COMMIT_MESSAGE`
- `WIKI_REPO_MODE` (fresh, incremental, reuse-or-clone)
- `WIKI_REPO_SHALLOW`
- `TEST_MODE`

### `createMockQuery()` - Test Mode Implementation

Creates a mock Agent SDK query function for testing without API costs.

**How It Works:**
1. Analyzes prompt content to determine response type
2. Generates contextually appropriate mock responses
3. Returns an async generator matching the Agent SDK interface

**Mock Response Types:**
- **JSON Arrays**: For area extraction and file identification
- **Markdown Documentation**: For home pages, architectural overviews, and area docs
- **Contextual Content**: Attempts to extract context (e.g., area names) from prompts

**Usage:**
```typescript
const queryFn = config.testMode ? createMockQuery() : query;
```

### `loadPrompt()` - Prompt Template Loader

Loads markdown prompt templates and injects variables.

**Template Syntax:**
Uses `{{variableName}}` for variable interpolation.

**Example:**
```typescript
const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Configuration Management',
  fileContentText: '--- src/config.ts ---\n...'
});
```

## Developer Notes

### Configuration Flexibility

The system supports multiple environment variable names for the same setting (e.g., `GITHUB_TOKEN` vs `GH_TOKEN`). This provides flexibility when integrating with different CI/CD systems or existing configurations.

### Test Mode Benefits

Always use `TEST_MODE=true` during development:
- No API costs incurred
- Instant responses (no network latency)
- Predictable mock data for debugging
- Full workflow testing without authentication

The provided `test-mode.sh` script demonstrates proper test mode usage.

### API Key Setup

The orchestrator explicitly sets API keys in environment variables before Agent SDK calls:
```typescript
process.env.ANTHROPIC_API_KEY = config.apiKey;
process.env.ANTHROPIC_AUTH_TOKEN = config.apiKey;
```

This ensures the Agent SDK can authenticate even if the keys were loaded from `dotenv` rather than the shell environment.

### Incremental Persistence Pattern

The `persistDocs()` function is called after each major stage:
```typescript
await persistDocs('home page');
await persistDocs('architectural overview');
await persistDocs(`area ${area}`);
```

This pattern ensures progress is saved incrementally. If generating documentation for 10 areas and area 7 fails, areas 1-6 are already persisted to the wiki.

### Error Handling Considerations

- File read errors during area documentation are logged but don't stop processing
- JSON parse failures for area extraction return empty arrays with warnings
- Missing wiki configuration is handled gracefully (logs message, doesn't throw)
- Fatal errors in `main()` are caught at the top level and exit with code 1

### Prompt Template Organization

Prompt templates are stored as markdown files in `src/prompts/`:
- `generate-home-page.md`
- `generate-architectural-overview.md`
- `extract-architectural-areas.md`
- `identify-relevant-files.md`
- `generate-area-documentation.md`

The build process copies these to `dist/prompts/` to ensure they're available at runtime.

### Response Parsing Robustness

The `WikiGenerator` includes multiple type guards to handle different Agent SDK response formats:
- `isMockAssistantMessage()`: Detects test mode responses
- `isSDKAssistantMessage()`: Handles complete SDK messages
- `isStreamEventMessage()`: Processes streaming responses
- `isTextBlock()`, `isTextDelta()`: Extract text from different content structures

This multi-format support ensures compatibility across SDK versions and test/production modes.

### Repository Mode Strategy

Three modes provide different tradeoffs:
- **`fresh`**: Always clean slate, slower but guaranteed consistency
- **`incremental`**: Reuses existing clone with updates, fast but requires clean state
- **`reuse-or-clone`**: Maximum speed, no updates pulled (useful for read-only analysis)

Choose based on your use case:
- CI/CD: Use `fresh` for reproducibility
- Development: Use `incremental` for speed
- Analysis: Use `reuse-or-clone` when you don't need latest changes

## Usage Examples

### Basic Execution

```bash
# With real Agent SDK
ANTHROPIC_API_KEY=sk-ant-... \
REPO_PATH=/path/to/repo \
WIKI_REPO_URL=https://github.com/user/project.wiki.git \
npm start

# In test mode (no API calls)
TEST_MODE=true \
WIKI_REPO_URL=https://github.com/user/project.wiki.git \
WIKI_REPO_MODE=fresh \
npm start
```

### Using Custom Configuration

```bash
ANTHROPIC_API_KEY=sk-ant-... \
REPO_PATH=/path/to/my-project \
WIKI_REPO_URL=https://github.com/user/my-project.wiki.git \
WIKI_REPO_PATH=/tmp/my-wiki \
WIKI_REPO_BRANCH=main \
WIKI_REPO_MODE=incremental \
GITHUB_TOKEN=ghp_... \
npm start
```

### Development Workflow

```bash
# 1. Test the full workflow without API costs
TEST_MODE=true npm start

# 2. Verify generated structure and content
cd .wiki && cat Home.md

# 3. Once satisfied, run with real Agent SDK
ANTHROPIC_API_KEY=sk-ant-... npm start
```

### Extending the Orchestrator

To add a new documentation stage:

```typescript
// In main() function
const newDoc = await wikiGenerator.generateNewDocType(repoStructure);
allDocs.set('NewDocPage', newDoc);
console.log('✓ New documentation generated');
await persistDocs('new doc type');
