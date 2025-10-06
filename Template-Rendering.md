# Template Rendering

## Overview

The Template Rendering area provides a flexible, cache-aware system for loading and rendering Markdown templates with variable interpolation. It supports template variants, custom search directories, and fallback resolution strategies to accommodate different documentation types and configurations.

**Primary responsibilities:**
- Locate template files from configured search directories
- Render templates by replacing `{{variable}}` placeholders with context values
- Cache loaded templates to minimize filesystem I/O
- Support variant-based template resolution for specialized documentation needs

## Key Components

### `TemplateRenderer` class (src/template-renderer.ts:28)
The core rendering engine that manages template search paths, caching, and interpolation. Initialized with optional custom template directories and maintains an internal cache of loaded templates.

### `RenderOptions` interface (src/template-renderer.ts:6)
Configuration object controlling variant-based template resolution:
- `variant`: Template variant name (e.g., "authentication", "api-client")
- `variantSubdir`: Subdirectory to search for variant templates (e.g., "areas")

### Default Templates
Three base templates ship with the system:
- `src/templates/home.md` - Repository home page structure
- `src/templates/architecture.md` - Architectural overview layout  
- `src/templates/area.md` - Individual area documentation format

All default templates currently use pass-through rendering (`{{content}}`), allowing the WikiGenerator to control structure while keeping the template system extensible.

## How It Works

### Template Resolution Strategy

When `render()` is called, the system searches directories in priority order:

1. **Custom directory** (if provided to constructor)
2. **Default directory** (`src/templates/`)

Within each directory, it tries multiple filename patterns based on the provided options:

```typescript
// Priority order (highest to lowest):
1. {variantSubdir}/{variant}.md        // e.g., areas/authentication.md
2. {templateName}-{variant}.md         // e.g., area-authentication.md  
3. {variant}.md                        // e.g., authentication.md
4. {templateName}.md                   // e.g., area.md (fallback)
```

The first successfully loaded template is cached and returned.

### Caching Mechanism

Templates are cached using a composite key: `{templateName}:{variant}` (src/template-renderer.ts:93). The cache stores:
- `string` - Successfully loaded template content
- `null` - Explicitly marks failed lookups to avoid repeated filesystem attempts

This negative caching prevents redundant I/O when templates don't exist.

### Variable Interpolation

The `interpolate()` method (src/template-renderer.ts:96) uses regex-based replacement:

```typescript
// Matches: {{variableName}} or {{ variableName }}
const placeholder = new RegExp(`{{\s*${escapedKey}\s*}}`, 'g');
```

- Handles whitespace around variable names
- Special characters in keys are escaped to prevent regex injection
- Missing context values render as empty strings

### Unique Path Resolution

The `uniquePaths()` helper (src/template-renderer.ts:12) normalizes search directories:
- Converts all paths to absolute using `resolve()`
- Deduplicates based on resolved paths
- Preserves search order (custom directories take precedence)

## Important Functions/Classes

### `TemplateRenderer.render(templateName, context, options)` (src/template-renderer.ts:36)
Main entry point for template rendering.

**Parameters:**
- `templateName` - Base template identifier (e.g., "area", "home")
- `context` - Key-value pairs for variable substitution
- `options` - Optional variant configuration

**Returns:** Rendered Markdown string, or `context.content ?? ''` if no template found

**Behavior:** Returns raw content when template loading fails, ensuring WikiGenerator always receives usable output even without templates.

### `TemplateRenderer.loadTemplate(templateName, options)` (src/template-renderer.ts:45)
Handles the template search and caching logic.

**Returns:** `string | undefined` - Template content or undefined if not found

**Error handling:** Catches `ENOENT` errors silently (expected for missing variants), warns on other I/O errors without throwing.

### `TemplateRenderer.buildCandidatePaths(baseDir, templateName, options)` (src/template-renderer.ts:70)
Constructs the ordered list of file paths to attempt loading.

**Path building logic:**
- Only includes variant subdirectory paths when both `variant` AND `variantSubdir` are provided
- Always includes the base template name as final fallback
- Uses `path.join()` for cross-platform compatibility

### `escapeRegExp(value)` (src/template-renderer.ts:104)
Escapes special regex characters in variable names to prevent pattern injection.

**Note:** Contains a bug - uses `\\{{fileContentText}}` as replacement instead of `\\{{content}}`. This produces incorrect output (always replaces with literal "\\{{fileContentText}}" instead of the escaped character). Should be:
```typescript
return value.replace(/[.*+?^${}()|[\]\\]/g, '\\{{content}}');
```

## Developer Notes

### Integration with WikiGenerator

The WikiGenerator (src/wiki-generator.ts:32) instantiates TemplateRenderer with the configured `templateDir`:

```typescript
this._templates = new TemplateRenderer(_config.templateDir);
```

It then renders templates after LLM content generation:

```typescript
const templated = await this._templates.render('home', {
  title: 'Home',
  content: withHeading,
  depth: this._depth,
});
```

This two-phase approach separates AI-generated content from presentation structure.

### Template Variants for Areas

Area documentation uses variant resolution (src/wiki-generator.ts:479):

```typescript
const templated = await this._templates.render(
  'area',
  { title: area, area, content: withHeading, depth: this._depth },
  { variant: this.slugify(area), variantSubdir: 'areas' }
);
```

This enables area-specific template overrides by creating files like:
- `templates/areas/authentication.md`
- `templates/areas/api-client.md`

### Caching Considerations

The cache is never invalidated during the renderer's lifetime. For long-running processes where templates might change:
- Create a new `TemplateRenderer` instance to pick up changes
- Or implement a cache invalidation mechanism

### Error Resilience

The system is designed to degrade gracefully:
- Missing templates return `context.content ?? ''` instead of throwing
- File read errors (except ENOENT) log warnings but don't crash
- Empty context values render as empty strings rather than "undefined"

This ensures WikiGenerator can always produce output even with misconfigured templates.

## Usage Examples

### Basic Template Rendering

```typescript
const renderer = new TemplateRenderer();
const output = await renderer.render('home', {
  content: '# My Project\n\nWelcome!',
  title: 'Home'
});
// Returns: '# My Project\n\nWelcome!' (using templates/home.md)
```

### Custom Template Directory

```typescript
const renderer = new TemplateRenderer('/custom/templates');
// Searches /custom/templates first, falls back to src/templates/
```

### Variant Resolution

```typescript
// Will try in order:
// 1. templates/areas/authentication.md
// 2. templates/area-authentication.md  
// 3. templates/authentication.md
// 4. templates/area.md
const output = await renderer.render(
  'area',
  { content: '...', area: 'Authentication' },
  { variant: 'authentication', variantSubdir: 'areas' }
);
```

### Variable Interpolation

```typescript
// Template: "# {{title}}\n\nAuthor: {{author}}"
const output = await renderer.render('custom', {
  title: 'Getting Started',
  author: 'Engineering Team'
});
// Returns: "# Getting Started\n\nAuthor: Engineering Team"
```
