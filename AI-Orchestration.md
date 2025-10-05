# AI Orchestration

## Overview

The AI Orchestration area is the core intelligence layer of the wiki bot, responsible for interfacing with large language models to generate, analyze, and refine documentation. This area orchestrates all LLM interactions, manages response streaming, formats prompts with template variables, and provides flexible provider support for different Claude-based execution environments.

**Primary Responsibilities:**
- Execute LLM queries through multiple provider backends (Agent SDK, Claude CLI, Codex CLI)
- Stream and collect responses from asynchronous LLM interactions
- Load and inject variables into prompt templates
- Parse and normalize LLM outputs for downstream consumption
- Provide mock implementations for testing without API costs

## Key Components

### `WikiGenerator` (src/wiki-generator.ts)
The orchestration engine that coordinates all documentation generation tasks. It manages LLM query execution, response collection, content normalization, and structural enforcement for wiki pages.

### `QueryFactory` (src/query-factory.ts)
Factory module that creates appropriate query functions based on the configured LLM provider. Handles provider-specific invocation patterns and response normalization.

### `PromptLoader` (src/prompt-loader.ts)
Template engine for loading markdown-based prompts and injecting runtime variables.

### `MockAgentSDK` (src/mock-agent-sdk.ts)
Test mode implementation that generates realistic responses without making actual API calls, enabling cost-free development and testing.

## How It Works

### Query Function Creation

The system supports three LLM providers configured via `LLM_PROVIDER`:

**1. Agent SDK (`agent-sdk`, default)**
- Uses `@anthropic-ai/claude-agent-sdk` directly
- Requires `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`
- Returns native SDK query iterators

**2. Claude CLI (`claude-cli`)**
```typescript
// Spawns: claude -p --append-system-prompt <system> --add-dir <repo>
// Feeds prompt via stdin, collects stdout as response
```

**3. Codex CLI (`codex-cli`)**
```typescript
// Spawns: codex exec --json -
// Feeds prompt via stdin, parses JSON lines for agent_message types
```

**4. Test Mode (`testMode: true`)**
- Returns mock responses based on prompt content analysis
- No API calls or external process execution

### LLM Query Lifecycle

```typescript
// 1. Create query with injected configuration
const query = this.createQuery(prompt);

// 2. Stream response chunks
for await (const message of query) {
  // Handle different message types:
  // - Mock messages: { type: 'assistant', content: string }
  // - SDK messages: { type: 'assistant', message: { content: [...] } }
  // - Stream events: { type: 'stream_event', event: { ... } }
}

// 3. Collect complete text
const fullResponse = await this.collectResponseText(query);

// 4. Normalize output
const cleaned = this.stripFenceWrappers(fullResponse);
const withHeading = this.ensureHeading(cleaned, title);
```

### Response Processing Pipeline

**Stream Collection** (src/wiki-generator.ts:42-67)
- Prioritizes different message types in order: stream events → SDK messages → mock messages
- Extracts text from `content_block_delta` and `content_block_start` events
- Returns first non-empty text variant found

**Fence Stripping** (src/wiki-generator.ts:69-91)
- Removes markdown code fence wrappers (`` ```markdown `` / `` ``` ``)
- Validates language identifiers with `/^[a-zA-Z0-9+-]*$/`
- Strips leading commentary before first heading

**Heading Normalization** (src/wiki-generator.ts:93-117)
- Ensures pages start with `# Title` format
- Demotes existing top-level headings to `## Heading`
- Normalizes whitespace for comparison

**Section Enforcement** (src/wiki-generator.ts:148-172)
- Ensures Architecture pages contain required sections (Summary, Pattern, Directories, etc.)
- Relocates and normalizes Mermaid diagrams into dedicated `## Diagram` sections
- Applies fallback content for missing sections

### Prompt Template System

Prompts live in `src/prompts/*.md` with `{{variableName}}` placeholders:

```typescript
const prompt = await loadPrompt('generate-home-page', {
  structureText,    // Repository file tree
  existingDoc,      // Current wiki content (for updates)
  repoRoot,         // Absolute repository path
});
```

Template variables are replaced globally via regex: `/{{key}}/g`

### Provider-Specific Execution

**Claude CLI Implementation** (src/query-factory.ts:28-42)
```typescript
// System prompt injection
const CLAUDE_CLI_SYSTEM_PROMPT = 'You are an expert technical writer...';

// Execution with repository context
const { stdout } = await runCommand(
  'claude',
  ['-p', '--append-system-prompt', CLAUDE_CLI_SYSTEM_PROMPT, '--add-dir', repoPath],
  prompt
);
```

**Codex CLI Implementation** (src/query-factory.ts:44-56)
```typescript
// JSON-based communication
const { stdout } = await runCommand('codex', ['exec', '--json', '-'], prompt);

// Parse NDJSON output, extract agent_message types
const messages = lines
  .map(line => JSON.parse(line))
  .filter(msg => msg.msg?.type === 'agent_message')
  .map(msg => msg.msg.message);
```

## Important Functions/Classes

### `WikiGenerator.collectResponseText(query: Query): Promise<string>`
**Location:** src/wiki-generator.ts:42-67

Handles three distinct message formats from different providers:

1. **Mock messages**: Direct content strings from test mode
2. **Stream events**: Delta-based text chunks (`content_block_delta`)
3. **SDK messages**: Structured content blocks with type guards

Returns the first non-empty text variant, prioritizing real-time stream data.

### `WikiGenerator.stripFenceWrappers(content: string): string`
**Location:** src/wiki-generator.ts:69-91

Critical for cleaning LLM outputs that may wrap content in code fences:

```markdown
```markdown
# Actual Content
```

Detects opening fence, validates language identifier, extracts inner content, and removes closing fence. Falls back to leading commentary removal if no fences detected.

### `WikiGenerator.ensureArchitectureOutline(content: string): string`
**Location:** src/wiki-generator.ts:148-172

Enforces strict Architecture page structure:
- Adds `# Architecture` heading if missing
- Ensures sections: Summary, Architectural Pattern, Key Directories, Architectural Areas, Component Interactions, Data Flow
- Extracts and normalizes Mermaid diagrams (fenced or stray)
- Removes old `## Diagram` sections and re-adds with normalized diagram

### `createQueryFunction(config: Config, repoPath: string): QueryFunction`
**Location:** src/query-factory.ts:14-27

Factory function that returns provider-specific query implementations. Key decisions:
- Test mode bypasses all providers
- Claude CLI receives repository path context via `--add-dir`
- Codex CLI uses JSON communication protocol
- Agent SDK gets standard configuration passthrough

### `runCommand(command: string, args: string[], input: string): Promise<{stdout, stderr}>`
**Location:** src/query-factory.ts:58-91

Promisified `child_process.spawn` wrapper with:
- UTF-8 encoding for stdin/stdout/stderr
- ENOENT detection for missing CLI tools
- Stdin writing with proper ending
- Exit code validation

### `extractCodexResponse(output: string): string`
**Location:** src/query-factory.ts:93-123

Parses Codex CLI's NDJSON output format:
```json
{"msg":{"type":"agent_message","message":"Response text"}}
```

Filters for `agent_message` types, extracts text, joins multiple messages with double newlines.

## Developer Notes

### Type Guards and Message Detection

The system uses TypeScript type guards extensively to handle different message formats safely:

```typescript
private isTextBlock(block: unknown): block is { type: 'text'; text: string }
private isTextDelta(delta: unknown): delta is { type: 'text_delta'; text: string }
private isMockAssistantMessage(message: unknown): message is { type: 'assistant'; content: string }
```

**Best Practice:** Always use type guards when processing LLM responses. Never assume structure without validation.

### Content Normalization Edge Cases

**Gotcha:** LLMs may return content with varying fence styles:
- `` ```markdown `` with language identifier
- `` ``` `` without identifier  
- Bare content without fences

The `stripFenceWrappers` function handles all three cases, but only removes fences when inner content is non-empty.

**Gotcha:** Heading normalization compares titles case-insensitively with normalized whitespace, but preserves original casing in output.

### Provider Selection Strategy

**When to use each provider:**

- **Agent SDK**: Production use with full streaming support and rich message types
- **Claude CLI**: Development/testing with repository context, simpler setup than SDK
- **Codex CLI**: Integration with existing Codex workflows
- **Test Mode**: Development, CI testing, avoiding API costs during development

### Error Handling Patterns

CLI providers throw on non-zero exit codes with stderr included:
```typescript
if (code !== 0) {
  throw new Error(`${command} exited with code ${code}: ${stderr.trim()}`);
}
```

Missing commands are detected via `ENOENT` and produce helpful error messages:
```typescript
if (error.code === 'ENOENT') {
  throw new Error(`Command "${command}" not found. Ensure it is installed and on the PATH.`);
}
```

### Incremental Documentation Support

When `config.incrementalDocs` is enabled and `existingDoc` is provided:
- Prompt selection switches to `update-*` variants (`update-home-page`, `update-architectural-overview`)
- Existing content is injected into prompts for context-aware updates
- LLM receives both old and new state for intelligent merging

## Usage Examples

### Basic Query Execution

```typescript
import { WikiGenerator } from './wiki-generator.js';
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const queryFn = createQueryFunction(config, '/path/to/repo');
const generator = new WikiGenerator(queryFn, config);

// Generate home page
const repoStructure = await crawler.crawl('/path/to/repo');
const homePage = await generator.generateHomePage(repoStructure);
```

### Using Different Providers

```bash
# Agent SDK (default)
npm start

# Claude CLI
LLM_PROVIDER=claude-cli npm start

# Codex CLI  
LLM_PROVIDER=codex-cli npm start

# Test mode (no API calls)
TEST_MODE=true npm start
```

### Loading and Using Prompts

```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-home-page', {
  structureText: fileTree,
  existingDoc: currentContent,
  repoRoot: '/absolute/path',
});

const query = createQuery(prompt);
const response = await collectResponseText(query);
```

### Mock Testing

```typescript
// Enable test mode in config
const config = { ...loadConfig(), testMode: true };

// Generator will use mock responses
const generator = new WikiGenerator(createQueryFunction(config, repo), config);

// No API calls made, returns realistic fake data
const areas = await generator.extractArchitecturalAreas(overview);
// Returns: ['Configuration Management', 'Data Processing', ...]
```

### Custom Query Options

```typescript
private createQuery(prompt: string): Query {
  return this._query({
    prompt,
    options: {
      apiKey: this._config.apiKey,
      baseURL: this._config.baseURL,
      systemPrompt: { type: 'preset', preset: 'claude_code' },
    },
  });
}
```
