# Configuration & Runtime

## Overview

The Configuration & Runtime area manages application initialization, environment-based configuration, and the main execution flow of the wiki bot. This system handles LLM provider selection, repository targeting, wiki publishing settings, and orchestrates the complete documentation generation pipeline from repository crawling through wiki publication.

## Key Components

### src/config.ts

Central configuration management that loads and validates all environment variables. Defines the `Config` interface and `LlmProvider` type, supporting three provider options: `agent-sdk` (Anthropic Agent SDK), `claude-cli`, and `codex-cli`. The `loadConfig()` function normalizes environment variables and performs validation based on the selected provider.

### src/index.ts

Main application entry point that orchestrates the complete documentation generation workflow. Sequences repository crawling, wiki page generation (Home, Architecture, and area-specific pages), and publication to GitHub wikis.

### src/wiki-generator.ts

Core documentation generation engine that interfaces with LLM providers to create wiki content. Implements intelligent response parsing, markdown normalization, and incremental documentation updates.

### src/prompt-loader.ts

Template system for loading markdown prompts from `src/prompts/` with variable interpolation using `{{variableName}}` syntax.

### .env.example

Comprehensive template documenting all supported environment variables with explanatory comments.

### package.json & tsconfig.json

Node.js package configuration using ES modules (`"type": "module"`) and TypeScript compiler settings enforcing strict type checking with ES2022 target.

### test-mode.sh

Development script for testing documentation generation without consuming API credits.

## How It Works

### Initialization Flow

1. **Configuration Loading** (`index.ts:14-16`): Loads environment variables via `loadConfig()`, which normalizes provider names and validates required credentials based on the selected `llmProvider`
2. **Path Resolution** (`index.ts:19`): Determines repository path from `REPO_PATH` or defaults to current working directory
3. **Query Function Creation** (`index.ts:21`): Instantiates appropriate LLM provider interface via `createQueryFunction()` from `query-factory.ts`
4. **Environment Setup** (`index.ts:28-38`): Ensures Anthropic API credentials are available to the Agent SDK when `llmProvider === 'agent-sdk'`

### Documentation Generation Pipeline

1. **Repository Crawling** (`index.ts:45-48`): `RepoCrawler` scans the target repository to build a file tree structure
2. **Home Page Generation** (`index.ts:92-97`): Creates or updates the wiki Home page with repository overview
3. **Architectural Overview** (`index.ts:100-108`): Generates architecture documentation with normalized section structure and Mermaid diagrams
4. **Area Extraction** (`index.ts:111-112`): Parses architectural areas from the overview document
5. **Area Documentation** (`index.ts:115-136`): For each area, identifies relevant files and generates detailed documentation
6. **Incremental Persistence** (`index.ts:63-72`): After each generation step, writes documentation to the wiki repository if configured

### LLM Provider Abstraction

The system supports multiple LLM providers through a unified query interface:

- **agent-sdk**: Uses Anthropic's Claude Agent SDK with streaming responses
- **claude-cli**: Invokes the Claude CLI tool via shell commands
- **codex-cli**: Invokes the Codex CLI tool via shell commands

Provider selection is controlled by `LLM_PROVIDER` environment variable with intelligent normalization (e.g., "claude" → "claude-cli", "anthropic" → "agent-sdk").

### Response Processing

`WikiGenerator.collectResponseText()` (`wiki-generator.ts:46-77`) handles different response formats:

1. **Stream Events**: Extracts text from `content_block_delta` and `content_block_start` events for Agent SDK streaming
2. **Assistant Messages**: Extracts text from SDK message content blocks
3. **Mock Messages**: Returns mock content for test mode

### Content Normalization

Several normalization functions ensure consistent markdown output:

- `stripFenceWrappers()` (`wiki-generator.ts:79-103`): Removes code fence wrappers that LLMs sometimes add
- `ensureHeading()` (`wiki-generator.ts:117-140`): Guarantees proper heading structure with title normalization
- `ensureArchitectureOutline()` (`wiki-generator.ts:176-216`): Enforces required sections (Summary, Architectural Pattern, Key Directories, Architectural Areas, Component Interactions, Data Flow, Diagram) and ensures Mermaid diagrams are properly fenced

## Important Functions/Classes

### loadConfig(): Config (`config.ts:32-76`)

Loads and validates all configuration from environment variables. Key behaviors:

- Normalizes `LLM_PROVIDER` values (claude/codex/anthropic aliases → canonical names)
- Allows test mode to bypass API key requirements
- Only requires Anthropic credentials when `llmProvider === 'agent-sdk'`
- Parses `WIKI_REPO_MODE` from strings to typed `RepositoryMode` values
- Falls back to alternative environment variable names (e.g., `GH_TOKEN` → `GITHUB_TOKEN`)

### WikiGenerator.generateHomePage() (`wiki-generator.ts:226-241`)

Creates the repository Home page. When `incrementalDocs` is enabled and existing content is provided, uses the `update-home-page` prompt instead of `generate-home-page` to preserve manual edits while incorporating new information.

### WikiGenerator.generateArchitecturalOverview() (`wiki-generator.ts:246-271`)

Generates the Architecture page with comprehensive normalization. Always enforces the standard outline structure and ensures Mermaid diagrams are properly formatted and positioned in a dedicated "Diagram" section.

### WikiGenerator.extractArchitecturalAreas() (`wiki-generator.ts:276-293`)

Parses the Architecture page to extract a JSON array of architectural area names. Includes error handling with fallback to empty array if JSON parsing fails.

### WikiGenerator.identifyRelevantFiles() (`wiki-generator.ts:298-342`)

For a given architectural area, analyzes the repository structure to identify relevant files. Validates that returned file paths exist in the repository and deduplicates results.

### WikiGenerator.generateAreaDocumentation() (`wiki-generator.ts:368-398`)

Creates detailed documentation for a specific architectural area. Reads file contents for all relevant files and provides them to the LLM prompt. Supports incremental updates when existing documentation is available.

### main() (`index.ts:10-152`)

Orchestrates the complete workflow with intelligent page name sanitization (`sanitizePageName()` at `index.ts:74-87`) that normalizes special characters, handles path separators, and ensures "home" becomes "Home". Implements incremental documentation via `loadExistingDoc()` (`index.ts:89-99`) and persists after each generation stage via `persistDocs()` (`index.ts:101-109`).

## Developer Notes

### Environment Variable Handling

- Always check both primary and alternative variable names (e.g., `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`)
- Provider names are case-insensitive and support aliases for developer convenience
- API key validation is conditional on the selected provider—CLI providers don't require Anthropic credentials

### Test Mode

Setting `TEST_MODE=true` bypasses all LLM API calls and uses mock responses. This is crucial for:

- Development without consuming API credits
- CI/CD pipeline testing
- Validating repository crawling and file identification logic

The test mode uses a fallback API key (`'test-mode-key'`) to satisfy SDK initialization requirements.

### Incremental Documentation

When `INCREMENTAL_DOCS=true`:

1. Existing wiki pages are loaded via `wikiWriter.readPage()`
2. Different prompts are selected (`update-*` instead of `generate-*`)
3. LLM preserves manual edits while incorporating new information
4. If page loading fails, generation falls back to creating new documentation

### Content Sanitization

- **Page Names**: Slashes become spaces, special characters are removed, whitespace is normalized
- **Headings**: Top-level heading is enforced to match the page title; existing headings are demoted to `##` if they don't match
- **Architecture Outline**: Missing sections are automatically added with TODO placeholders to ensure consistent structure

### Response Format Flexibility

The `WikiGenerator` handles three response formats to support different LLM providers:

1. **Mock messages** (`{ type: 'assistant', content: string }`) for test mode
2. **Stream events** for Agent SDK streaming responses
3. **Assistant messages** for complete SDK responses

Always use `collectResponseText()` rather than accessing response data directly.

## Usage Examples

### Basic Configuration (Agent SDK)

```bash
export ANTHROPIC_API_KEY=sk-ant-xxxxx
export LLM_PROVIDER=agent-sdk
export REPO_PATH=/path/to/repo
export GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
export GITHUB_TOKEN=ghp_xxxxx
npm start
```

### Using Claude CLI Instead

```bash
export LLM_PROVIDER=claude-cli
export REPO_PATH=/path/to/repo
npm start
```

Note: No `ANTHROPIC_API_KEY` required when using CLI providers.

### Test Mode for Development

```bash
export TEST_MODE=true
export WIKI_REPO_URL=https://github.com/user/repo.wiki.git
export WIKI_REPO_MODE=fresh
npm start
```

### Incremental Updates

```bash
export INCREMENTAL_DOCS=true
export WIKI_REPO_MODE=incremental
npm start
```

This will read existing wiki pages and update them rather than regenerating from scratch.

### Loading Custom Prompts

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-home-page', {
  structureText: treeStructure,
  repoRoot: '/path/to/repo'
});
```

Variables in the markdown template (`{{structureText}}`, `{{repoRoot}}`) are replaced with provided values.
