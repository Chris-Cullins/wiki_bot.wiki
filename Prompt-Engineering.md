# Prompt Engineering

## Overview

The prompt engineering system provides a template-based approach for generating and maintaining wiki documentation using Large Language Models. It separates concerns by storing prompts as markdown files with variable placeholders, loading them dynamically, and injecting context-specific data at runtime. This architecture enables the wiki generator to orchestrate different documentation workflows (generation vs. updates, different page types) while keeping prompt logic maintainable and version-controlled.

## Key Components

### Prompt Templates (`src/prompts/*.md`)

- **`generate-home-page.md`** / **`update-home-page.md`**: Templates for creating or refreshing the repository Home page with project overview, features, and setup instructions
- **`generate-architectural-overview.md`** / **`update-architectural-overview.md`**: Templates for documenting system architecture, patterns, and component relationships
- **`generate-area-documentation.md`** / **`update-area-documentation.md`**: Templates for detailed documentation of specific architectural areas
- **`extract-architectural-areas.md`**: Extracts structured JSON list of architectural areas from overview content
- **`identify-relevant-files.md`**: Maps architectural areas to relevant source files using repository structure analysis

### Prompt Loader (`src/prompt-loader.ts`)

- **`loadPrompt(promptName, variables)`**: Core function that loads markdown templates and performs variable substitution using `{{variableName}}` syntax

### Integration Layer (`src/wiki-generator.ts`)

- **`WikiGenerator`**: Orchestrates prompt loading, LLM querying, and response processing
- **Response Processing Pipeline**: Strips fence wrappers, ensures proper heading structure, and normalizes output format
- **Query Factory Integration**: Works with multiple LLM providers via `src/query-factory.ts`

## How It Works

### 1. Prompt Loading & Variable Injection

The `loadPrompt` function reads markdown files from `src/prompts/` and replaces `{{placeholder}}` tokens with runtime values:

```typescript
const prompt = await loadPrompt('generate-home-page', {
  structureText: formatRepoStructure(repoStructure),
  repoRoot: '/path/to/repo'
});
```

### 2. Prompt Categories

**Generation Prompts** (`generate-*.md`): Create documentation from scratch with explicit structural requirements and comprehensive outlines.

**Update Prompts** (`update-*.md`): Refresh existing documentation by comparing current repository state with existing content, preserving accurate sections.

**Extraction Prompts** (`extract-*.md`, `identify-*.md`): Return structured JSON for data extraction tasks.

### 3. Response Processing

The `WikiGenerator` implements a multi-stage normalization pipeline:

1. **Fence Stripping** (`stripFenceWrappers`): Removes markdown code fences and language identifiers
2. **Heading Enforcement** (`ensureHeading`): Guarantees proper H1 heading matching page title
3. **Section Validation** (`ensureArchitectureOutline`): For Architecture pages, validates required sections and Mermaid diagrams
4. **Commentary Removal** (`stripLeadingCommentary`): Strips LLM meta-commentary before first heading

### 4. Multi-Provider Support

Prompts work across three LLM providers configured via `query-factory.ts`:

- **agent-sdk**: Default Anthropic SDK
- **claude-cli**: CLI with custom system prompt appended
- **codex-cli**: JSON output parsing with agent_message extraction

## Important Functions/Classes

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`

Located in `src/prompt-loader.ts:11-24`. Loads templates from `src/prompts/` directory and performs global regex replacement of `{{key}}` patterns with corresponding variable values.

### `WikiGenerator.createQuery(prompt: string): Query`

Located in `src/wiki-generator.ts:28-36`. Creates LLM query with provider-specific configuration, injecting API credentials and system prompts from config.

### `WikiGenerator.collectResponseText(query: Query): Promise<string>`

Located in `src/wiki-generator.ts:38-65`. Handles heterogeneous response formats from different providers (stream events, SDK messages, mock responses) and consolidates into plain text.

### `WikiGenerator.ensureArchitectureOutline(content: string): string`

Located in `src/wiki-generator.ts:133-177`. Validates Architecture.md structure by ensuring all required sections exist (Summary, Architectural Pattern, Key Directories, etc.) and properly formats Mermaid diagram blocks.

### `WikiGenerator.stripFenceWrappers(content: string): string`

Located in `src/wiki-generator.ts:67-95`. Removes outermost markdown code fences (` ```language ... ``` `) from LLM responses, handling edge cases like missing language identifiers and nested fences.

## Developer Notes

### Variable Naming Conventions

- Use camelCase for variable names in code
- Prompt placeholders must exactly match: `{{camelCaseName}}`
- All placeholders must be provided or they remain as literal text in output

### Incremental Documentation

The `update-*.md` prompts enable incremental updates controlled by `config.incrementalDocs`:
- When `true` and existing content provided: Uses update prompts that preserve accurate sections
- When `false` or no existing content: Uses generation prompts that create from scratch

### Mermaid Diagram Handling

Architecture prompts require valid Mermaid diagrams. The system:
- Extracts existing diagrams from both fenced and unfenced blocks
- Falls back to `DEFAULT_MERMAID_BODY` (ComponentA → ComponentB → ComponentC) if none found
- Normalizes placement under `## Diagram` section
- Validates `graph TD` syntax requirement

### Response Format Expectations

Prompts explicitly instruct LLMs to:
- Return **only** finished Markdown (no meta-commentary)
- Follow exact outline structures provided in templates
- Avoid tool usage descriptions or permission requests
- Maintain technical, developer-focused tone

### Common Pitfalls

1. **Placeholder Typos**: `{{repoRoot}}` vs `{{repoPath}}` - must match exactly
2. **Section Regex**: `ensureSection` uses escaped regex - special chars in headings need handling
3. **Empty Responses**: Always validate `collectResponseText` returns non-empty content
4. **Provider Differences**: CLI providers return plain text, SDK returns structured messages - handle both

## Usage Examples

### Adding a New Prompt Template

1. Create `src/prompts/generate-custom-page.md`:
```markdown
Generate documentation for {{featureName}}.

Repository: {{repoRoot}}

Include these sections: Overview, Implementation, Examples.
```

2. Load and use in `WikiGenerator`:
```typescript
async generateCustomPage(featureName: string): Promise<string> {
  const prompt = await loadPrompt('generate-custom-page', {
    featureName,
    repoRoot: this._config.repoPath
  });
  
  const query = this.createQuery(prompt);
  const response = await this.collectResponseText(query);
  return this.stripFenceWrappers(response);
}
```

### Creating Extraction Prompts

For structured data extraction, return JSON and parse in caller:

```markdown
<!-- src/prompts/extract-dependencies.md -->
List all dependencies from: {{packageJson}}

Return ONLY JSON array: ["dependency1", "dependency2"]
```

```typescript
const prompt = await loadPrompt('extract-dependencies', { packageJson });
const response = this.stripFenceWrappers(await this.collectResponseText(...));
const deps = JSON.parse(response); // Handle parse errors appropriately
```

### Conditional Prompt Selection

Choose prompts based on configuration flags:

```typescript
const promptName = this._config.incrementalDocs && existingDoc 
  ? 'update-architectural-overview'
  : 'generate-architectural-overview';
  
const prompt = await loadPrompt(promptName, {
  structureText,
  existingDoc: existingDoc ?? ''
});
```
