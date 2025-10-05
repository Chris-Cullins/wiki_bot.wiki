# CLI Entry

## Important Functions/Classes

### `main()` (src/index.ts:11)
The primary orchestrator function that executes the complete wiki generation workflow. Key responsibilities:
- Initializes all components with validated configuration
- Manages the four-stage generation pipeline
- Handles page name sanitization via `sanitizePageName()` 
- Coordinates incremental updates and persistence

### `loadConfig()` (src/config.ts:48)
Parses environment variables into strongly-typed `Config` object. Critical logic:
- Provider selection: Maps aliases (`claude`, `codex`, `anthropic`) to canonical types
- API key resolution: Checks `ANTHROPIC_AUTH_TOKEN` then `ANTHROPIC_API_KEY`
- Mode parsing: Validates `WIKI_REPO_MODE` against allowed values
- Throws error if Agent SDK is selected without credentials (unless `TEST_MODE=true`)

### `createQueryFunction()` (src/query-factory.ts:13)
Factory that returns the appropriate query function. Returns mock implementation in test mode to avoid API costs.

### `sanitizePageName()` (src/index.ts:76)
Normalizes architectural area names into valid wiki page names:
- Forces "Home" capitalization for home page
- Converts slashes to spaces
- Removes special characters except `_` and `-`
- Collapses multiple spaces

### `runCommand()` (src/query-factory.ts:70)
Spawns CLI process and captures stdout/stderr. Handles:
- `ENOENT` errors with helpful "command not found" message
- Non-zero exit codes with stderr context
- Proper stdin/stdout encoding (UTF-8)

### `extractCodexResponse()` (src/query-factory.ts:108)
Parses Codex CLI's JSONL output stream:
- Filters for `agent_message` type events
- Extracts `message.message` text content
- Joins multiple messages with double newlines
- Throws if no valid agent messages found

## Developer Notes

### Configuration Priority
- Agent SDK requires `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY` unless `TEST_MODE=true`
- Claude/Codex CLI providers don't require Anthropic credentials
- Environment variable aliases are supported for convenience (e.g., `GH_TOKEN` → `GITHUB_TOKEN`)

### Provider Selection Best Practices
- **Agent SDK**: Best for programmatic use, requires API key
- **Claude CLI**: Best for local development with Claude Code installed
- **Codex CLI**: Alternative CLI option with different feature set
- **Test Mode**: Use during development to avoid API costs

### Page Name Sanitization Gotchas
- Input `"Data Layer / Models"` becomes `"Data Layer Models"`
- Input `"home"` (any case) always becomes `"Home"`
- Empty or whitespace-only names default to `"Page"`
- Special characters like `@`, `#`, `!` are stripped

### Incremental Documentation Behavior
When `INCREMENTAL_DOCS=true`:
- Existing wiki pages are fetched before generation
- Generators receive `existingContent` parameter
- Failed reads (e.g., new pages) are logged but don't crash
- Persistence happens after each stage to save progress

### Error Handling
- Fatal errors in `main()` are caught and exit with code 1
- CLI command failures include stderr output in error message
- Missing CLI tools produce clear "not found" messages
- Configuration errors throw immediately during `loadConfig()`

## Usage Examples

### Running with Different Providers

```bash
# Using Agent SDK (default)
ANTHROPIC_API_KEY=sk-ant-xxx \
REPO_PATH=/path/to/repo \
WIKI_REPO_URL=https://github.com/user/repo.wiki.git \
npm start

# Using Claude CLI
LLM_PROVIDER=claude-cli \
REPO_PATH=/path/to/repo \
WIKI_REPO_URL=https://github.com/user/repo.wiki.git \
npm start

# Using Codex CLI
LLM_PROVIDER=codex-cli \
REPO_PATH=/path/to/repo \
npm start
```

### Test Mode Development

```bash
# Run without API calls (see test-mode.sh)
TEST_MODE=true \
WIKI_REPO_URL=https://github.com/user/repo.wiki.git \
WIKI_REPO_MODE=fresh \
npm start
```

### Incremental Updates

```bash
# Update existing wiki with new content
INCREMENTAL_DOCS=true \
WIKI_REPO_MODE=incremental \
ANTHROPIC_API_KEY=sk-ant-xxx \
npm start
```

### Build and Deploy

```bash
# TypeScript compilation with prompt copying
npm run build

# Type checking without build
npm run type-check

# Development with tsx (no build step)
npm run dev
