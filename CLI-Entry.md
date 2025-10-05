# CLI Entry

## Incremental Documentation

When `INCREMENTAL_DOCS=true` (src/index.ts:93-101):

1. Load existing wiki page content if available
2. Pass to generator as `existingDoc` parameter
3. Generator uses "update" prompts instead of "generate" prompts
4. LLM preserves valid existing content while incorporating new information

## Important Functions/Classes

### loadConfig(): Config
**Location**: src/config.ts:40

Parses environment variables into typed configuration object. Handles provider normalization (e.g., "claude" → "claude-cli"), validates required credentials based on provider, and sets sensible defaults.

**Key validations**:
- Requires API key for Agent SDK (unless TEST_MODE enabled)
- Normalizes repository mode to type-safe enum
- Supports multiple API key environment variable names for flexibility

### WikiGenerator.generateAreaDocumentation(area, relevantFiles, existingDoc?)
**Location**: src/wiki-generator.ts:326

Generates comprehensive documentation for a specific architectural area.

**Process**:
1. Read contents of all relevant files
2. Format as delimited blocks for LLM context
3. Select appropriate prompt template (generate vs. update)
4. Execute query and collect response
5. Strip fences and ensure proper heading structure

### createQueryFunction(config): QueryFunction
**Location**: src/query-factory.ts:15

Factory that returns appropriate query function based on configuration.

**Returns**: Function matching signature `(params: { prompt: string; options?: any }) => Query`

**Provider-specific behavior**:
- **Agent SDK**: Returns `agentQuery` directly from SDK
- **CLI providers**: Returns async generator that spawns subprocess and yields single response

### sanitizePageName(name): string
**Location**: src/index.ts:66

Normalizes area names into valid wiki page identifiers.

**Transformations**:
- Preserves "Home" with capital H
- Converts path separators to spaces
- Removes special characters (keeps alphanumeric, spaces, hyphens, underscores)
- Collapses multiple spaces

## Developer Notes

### Adding New LLM Providers

To support additional CLI tools:

1. Add provider type to `LlmProvider` union (src/config.ts:3)
2. Handle normalization in `loadConfig()` (src/config.ts:48-56)
3. Create factory function in query-factory.ts following pattern:
   ```typescript
   function createMyCliQuery(): QueryFunction {
     return ({ prompt }) => {
       const iterator = (async function*() {
         const { stdout } = await runCommand('mycli', [...args], prompt);
         yield { type: 'assistant' as const, content: stdout };
       })();
       return iterator as Query;
     };
   }
   ```
4. Add case to switch statement in `createQueryFunction()`

### Error Handling

- **File read failures**: Logged as warnings, processing continues with available files
- **JSON parse failures**: Gracefully degrade to empty arrays with console warnings
- **CLI command failures**: Rejected promises with descriptive error messages including exit codes
- **Missing CLI binaries**: Explicit ENOENT detection with actionable error message

### Prompt Template System

Prompt files must:
- Be valid Markdown (for readability during development)
- Use `{{variableName}}` for runtime injection
- Be copied to `dist/prompts/` during build (see package.json:10)
- Handle both "generate" and "update" variants for incremental mode

Variables are replaced globally using regex: `/{{variableName}}/g`

### Test Mode

Set `TEST_MODE=true` to use mock query function (src/mock-agent-sdk.ts) that returns canned responses without API calls. Useful for:
- Integration testing without API costs
- Validating orchestration logic
- Development workflow iteration

## Usage Examples

### Basic Execution

```bash
# Set required environment
export ANTHROPIC_API_KEY="sk-ant-..."
export REPO_PATH="/path/to/codebase"

# Run documentation generation
npm run dev
```

### Using Claude CLI Provider

```bash
# Ensure claude CLI is authenticated
claude auth

# Configure provider
export LLM_PROVIDER=claude-cli
export REPO_PATH="/path/to/codebase"

# Run (no API key needed)
npm run dev
```

### Incremental Updates

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export INCREMENTAL_DOCS=true
export WIKI_REPO_URL="git@github.com:user/repo.wiki.git"

# First run: generates fresh documentation
npm run dev

# Subsequent runs: updates existing pages
npm run dev
```

### Programmatic Integration

```typescript
import { loadConfig } from './config.js';
import { createQueryFunction } from './query-factory.js';
import { WikiGenerator } from './wiki-generator.js';

const config = loadConfig();
const queryFn = createQueryFunction(config);
const generator = new WikiGenerator(queryFn, config);

// Generate specific documentation
const overview = await generator.generateArchitecturalOverview(repoStructure);
const areas = await generator.extractArchitecturalAreas(overview);
