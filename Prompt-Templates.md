## Important Functions/Classes

### `loadPrompt(promptName: string, variables: Record<string, string>): Promise<string>`

**Purpose**: Load a prompt template and inject variables into it.

**Parameters**:
- `promptName` - The name of the prompt file without extension (e.g., `'generate-home-page'`)
- `variables` - Key-value pairs to inject into the template (default: `{}`)

**Returns**: Promise resolving to the fully interpolated prompt string

**Implementation Details**:
- Uses ES modules `import.meta.url` for reliable path resolution
- Performs global replacement of all variable occurrences using `RegExp` with the `g` flag
- Reads files with UTF-8 encoding
- Throws if the prompt file doesn't exist

**Example Usage**:
```typescript
const prompt = await loadPrompt('generate-home-page', { 
  structureText: formattedRepoTree 
});
```

## Developer Notes

### Gotchas and Best Practices

1. **Variable Placeholder Format**: Always use double curly braces: `{{variableName}}`. Single braces or other formats will not be replaced.

2. **Global Replacement**: The regex uses the global flag, so all instances of a variable placeholder are replaced. This is intentional but means you can't have the same placeholder with different values.

3. **File Path Resolution**: The prompt loader uses `__dirname` derived from `import.meta.url`. This means prompt files must always be in the same directory as `prompt-loader.ts`.

4. **No Validation**: The system doesn't validate that all variables were provided or that all placeholders were replaced. Missing variables will leave `{{variableName}}` in the output.

5. **Output Format Requirements**: 
   - JSON-expecting prompts must be clear about format expectations
   - The WikiGenerator uses `stripFenceWrappers()` to handle markdown code fences in responses
   - Prompts include explicit instructions to avoid commentary or meta-text

6. **Prompt Design Philosophy**: Each prompt includes:
   - Clear role definition ("You are a technical documentation expert...")
   - Explicit output requirements section
   - Instructions to avoid meta-commentary
   - Structured output format guidance

### Extending the System

To add a new prompt template:

1. Create a new `.md` file in `src/prompts/`
2. Use `{{variableName}}` syntax for dynamic content
3. Include clear output requirements in the prompt
4. Add a method in `WikiGenerator` that calls `loadPrompt()` with your template name
5. Pass required variables as the second parameter

### Testing Considerations

- The system works with the mock Agent SDK in test mode
- Prompt templates can be tested independently by calling `loadPrompt()` directly
- Consider testing variable replacement edge cases (special characters, empty strings, etc.)

## Usage Examples

### Basic Prompt Loading

```typescript
import { loadPrompt } from './prompts/prompt-loader.js';

// Load a simple prompt with one variable
const prompt = await loadPrompt('generate-home-page', {
  structureText: 'src/\n  index.ts\n  config.ts'
});
```

### Multi-Variable Prompt

```typescript
// Load a prompt with multiple variables
const prompt = await loadPrompt('identify-relevant-files', {
  area: 'Authentication',
  structureText: formattedRepoStructure,
  allFiles: filePaths.join('\n')
});
```

### Integration with WikiGenerator

```typescript
async generateHomePage(repoStructure: FileNode): Promise<string> {
  const structureText = this.formatRepoStructure(repoStructure);
  
  // Load the prompt template
  const prompt = await loadPrompt('generate-home-page', { structureText });
  
  // Execute with Claude Agent SDK
  const query = this._query({
    prompt,
    options: {
      apiKey: this._config.apiKey,
      baseURL: this._config.baseURL,
    },
  });
  
  // Collect and process response
  const response = this.stripFenceWrappers(
    await this.collectResponseText(query)
  );
  
  return response;
}
```

### Creating Custom Prompts

Example of a well-structured prompt template (`my-custom-prompt.md`):

```markdown
You are a [role description]. Given [input description], perform [task description].

Input Data:
{{inputVariable}}

Please provide [output description].

Output requirements:
- Return only the finished [format]
- Do not include any commentary
- [Specific format instructions]
```

Then use it:

```typescript
const result = await loadPrompt('my-custom-prompt', {
  inputVariable: someData
});
