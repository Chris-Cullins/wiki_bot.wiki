### Prompt Design Pattern

All prompts follow a consistent structure:

1. **Role Definition**: "You are a [specific role]..." establishes the AI's persona
2. **Context Provision**: Input data is injected via template variables
3. **Task Description**: Clear instructions on what to generate
4. **Structured Output Requirements**: Bulleted list of required sections/content
5. **Output Format Constraints**: Explicit instructions to avoid meta-commentary, return only the finished artifact

## Important Functions/Classes

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`

**Purpose**: Load a prompt template and inject variables into it.

**Parameters**:
- `promptName` - The name of the prompt file without the `.md` extension (e.g., `'generate-home-page'`)
- `variables` - Key-value pairs where keys match `{{placeholder}}` names in the template (default: `{}`)

**Returns**: Promise resolving to the fully interpolated prompt string

**Implementation Details**:
- Uses `__dirname` derived from `import.meta.url` for reliable ES module path resolution
- Constructs the full file path: `join(__dirname, '${promptName}.md')`
- Reads the file synchronously (awaits the promise)
- Performs global regex replacement for each variable
- Throws an error if the prompt file doesn't exist (via `readFile` failure)

**Example Usage**:
```typescript
const prompt = await loadPrompt('generate-home-page', { 
  structureText: formattedRepoTree 
});

const query = this._query({ prompt, options: { ... } });
```

### Path Resolution Variables

```typescript
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

These module-level constants enable CommonJS-style `__dirname` behavior in ES modules, ensuring prompt files can be reliably located relative to the loader module regardless of where the application is executed from.

## Developer Notes

### Gotchas and Best Practices

1. **Variable Placeholder Format**: 
   - Always use double curly braces: `{{variableName}}`
   - Single braces, angle brackets, or other formats will NOT be replaced
   - Variable names are case-sensitive

2. **Global Replacement Behavior**:
   - All instances of `{{variableName}}` in a template are replaced with the same value
   - You cannot have different values for the same placeholder within a single template
   - This is intentional but important to understand when designing templates

3. **File Location Constraint**:
   - Prompt templates **must** reside in `src/prompts/` (same directory as `prompt-loader.ts`)
   - Moving the loader or templates requires updating the path resolution logic
   - Subdirectories are not currently supported

4. **No Validation or Safety Checks**:
   - Missing variables leave `{{variableName}}` in the output (not replaced)
   - Extra variables are silently ignored
   - No type checking on variable values (all treated as strings)
   - No validation that all placeholders were replaced

5. **Response Processing**:
   - The WikiGenerator uses `stripFenceWrappers()` to clean AI responses
   - Prompts explicitly instruct the AI to avoid wrapping output in code fences
   - Despite instructions, AI models may still add fences, hence the stripping logic

6. **Output Format Philosophy**:
   - Prompts include extensive "Output requirements" sections
   - Explicit instructions to avoid meta-commentary ("Do not include analysis notes...")
   - This reduces post-processing and improves output quality

7. **JSON Response Handling**:
   - Templates like `identify-relevant-files.md` and `extract-architectural-areas.md` expect JSON array responses
   - The WikiGenerator wraps JSON parsing in try-catch with fallbacks
   - Always test JSON-expecting prompts with various response formats

### Extending the Prompt System

To add a new prompt template:

1. **Create the template file**: `src/prompts/my-new-prompt.md`
2. **Design the template structure**:
   ```markdown
   You are a [role]. Given [input], perform [task].
   
   Input Data:
   {{inputVariable}}
   
   Output requirements:
   - Clear format expectations
   - Avoid commentary
   ```

3. **Add a method in WikiGenerator**:
   ```typescript
   async myNewFeature(data: SomeType): Promise<string> {
     const prompt = await loadPrompt('my-new-prompt', {
       inputVariable: formatData(data)
     });
     
     const query = this._query({ prompt, options: {...} });
     return this.stripFenceWrappers(await this.collectResponseText(query));
   }
   ```

4. **Test variable replacement** independently before full integration

### Testing Considerations

- **Unit Testing**: Call `loadPrompt()` directly to test variable replacement logic
- **Test Mode**: The system supports `testMode` in config to use mock Agent SDK responses
- **Edge Cases to Test**:
  - Special characters in variable values (quotes, newlines, etc.)
  - Empty string values
  - Very large variable content (repository structures)
  - Missing prompt files (error handling)

### Performance Notes

- Prompt files are read from disk on every call (not cached)
- For high-frequency usage, consider implementing a caching layer
- Variable replacement is O(n*m) where n = number of variables, m = template size
- This is acceptable for current use cases but could be optimized with single-pass replacement

## Usage Examples

### Basic Prompt Loading

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

// Load a simple prompt with one variable
const prompt = await loadPrompt('generate-home-page', {
  structureText: 'src/\n  index.ts\n  config.ts\n'
});

console.log(prompt); // Full prompt with structure injected
```

### Multi-Variable Prompt

```typescript
// Load a prompt with multiple variables
const allFiles = ['src/auth/login.ts', 'src/auth/middleware.ts'];
const prompt = await loadPrompt('identify-relevant-files', {
  area: 'Authentication',
  structureText: formattedRepoStructure,
  allFiles: allFiles.join('\n')
});
```

### Complete WikiGenerator Integration

```typescript
async generateAreaDocumentation(
  area: string,
  relevantFiles: string[],
): Promise<string> {
  // Step 1: Gather file contents
  const fileContents = await this.readFileContents(
    this._config.repoPath, 
    relevantFiles
  );

  // Step 2: Format for prompt
  let fileContentText = '';
  for (const [filePath, content] of fileContents) {
    fileContentText += `\n--- ${filePath} ---\n${content}\n`;
  }

  // Step 3: Load prompt template with variables
  const prompt = await loadPrompt('generate-area-documentation', {
    area,
    fileContentText,
  });

  // Step 4: Execute with Claude Agent SDK
  const query = this._query({
    prompt,
    options: {
      apiKey: this._config.apiKey,
      baseURL: this._config.baseURL,
    },
  });

  // Step 5: Process response
  const response = this.stripFenceWrappers(
    await this.collectResponseText(query)
  );

  return response || `# ${area}\n\nUnable to generate documentation.`;
}
```

### Creating a Custom Prompt Template

**File**: `src/prompts/summarize-changes.md`

```markdown
You are a technical writer analyzing code changes. Given the git diff below, summarize the changes in plain language.

Git Diff:
{{diffContent}}

Repository Context:
{{repoStructure}}

Please provide a bulleted summary of:
1. What changed (files affected)
2. Why it likely changed (inferred purpose)
3. Potential impact on other areas

Output requirements:
- Return only the bulleted markdown summary
- Keep it concise (3-5 bullets)
- Avoid technical jargon where possible
```

**Usage**:

```typescript
async summarizeChanges(diff: string, structure: FileNode): Promise<string> {
  const prompt = await loadPrompt('summarize-changes', {
    diffContent: diff,
    repoStructure: this.formatRepoStructure(structure)
  });

  const query = this._query({ prompt, options: {...} });
  return this.stripFenceWrappers(await this.collectResponseText(query));
}
```

### Error Handling Pattern

```typescript
try {
  const prompt = await loadPrompt('my-prompt', { data: myData });
  const query = this._query({ prompt, options: {...} });
  const result = await this.collectResponseText(query);
  
  // For JSON responses, add parsing with fallback
  const parsed = JSON.parse(this.stripFenceWrappers(result));
  return parsed;
} catch (error) {
  console.warn('Failed to load or process prompt:', error);
  return defaultFallbackValue;
}
```

### Testing Variable Replacement

```typescript
// Test file: prompt-loader.test.ts
import { loadPrompt } from '../src/prompts/prompt-loader.js';
import { writeFile, unlink } from 'fs/promises';
import { join, dirname } from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

// Create a temporary test prompt
const testPromptPath = join(__dirname, '../src/prompts/test-prompt.md');
await writeFile(testPromptPath, 'Hello {{name}}, you are {{age}} years old.');

// Test the replacement
const result = await loadPrompt('test-prompt', {
  name: 'Alice',
  age: '30'
});

console.assert(result === 'Hello Alice, you are 30 years old.');

// Cleanup
await unlink(testPromptPath);
