# CLI Entry

## Build Step Requirement

The TypeScript build process (`npm run build`) must copy prompt templates to `dist/prompts/` since `prompt-loader.ts` reads from `__dirname`:

```json
"build": "tsc && mkdir -p dist/prompts && cp src/prompts/*.md dist/prompts/"
```

### Page Name Normalization

The "Home" page requires special case-insensitive handling to ensure consistent naming across different sources:

```typescript
if (/^home$/i.test(trimmed)) {
  return 'Home';
}
```

### Test Mode vs Production

Always verify `TEST_MODE` is disabled in production environments. Test mode bypasses actual LLM calls and returns mock data, which would generate meaningless documentation.

### Incremental Documentation Caveats

- Incremental mode assumes the wiki repository is accessible and readable
- Read failures log warnings but don't halt execution (falls back to fresh generation)
- Incremental prompts must be carefully crafted to merge rather than replace content

### Error Handling Philosophy

The CLI entry uses fail-fast error handling: unhandled promise rejections in `main()` trigger immediate exit with logged error details. This prevents partial documentation states and makes failures obvious in CI environments.

### TODO Items

Two planned features are marked but not implemented:

```typescript
// TODO: Implement CI integration mode
// TODO: Implement documentation review mode
```

These likely relate to `WikiGenerator.updateDocumentationFromDiff()` and `WikiGenerator.reviewDocumentation()`, which are stubbed but not functional.

## Usage Examples

### Basic Local Execution

```bash
# Set required environment variables
export ANTHROPIC_API_KEY=sk-ant-...
export REPO_PATH=/path/to/your/repo

# Run the wiki bot
npm run dev
```

### Production Build and Execution

```bash
# Build TypeScript and copy prompts
npm run build

# Run compiled version
npm start
```

### GitHub Wiki Integration

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export REPO_PATH=/path/to/repo
export WIKI_REPO_URL=https://github.com/user/repo.wiki.git
export GITHUB_TOKEN=ghp_...
export WIKI_REPO_MODE=incremental

npm run dev
```

### Test Mode (No API Calls)

```bash
export TEST_MODE=true
export REPO_PATH=/path/to/repo

npm run dev
```

### Incremental Documentation Updates

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export INCREMENTAL_DOCS=true
export WIKI_REPO_URL=https://github.com/user/repo.wiki.git
export WIKI_REPO_MODE=incremental

npm run dev
```

### Using Claude CLI Provider

```bash
export LLM_PROVIDER=claude-cli
export REPO_PATH=/path/to/repo

npm run dev
