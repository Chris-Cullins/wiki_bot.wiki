# Prompt Management

## Creating a Query Function

```typescript
import { createQueryFunction } from './query-factory.js';
import { loadConfig } from './config.js';

const config = loadConfig();
const queryFn = createQueryFunction(config);

const query = queryFn({ 
  prompt: 'Explain this code...',
  options: { apiKey: config.apiKey }
});

for await (const message of query) {
  console.log(message);
}
```

### Generating Area Documentation

```typescript
const generator = new WikiGenerator(queryFn, config);

const markdown = await generator.generateAreaDocumentation(
  'Authentication',
  ['src/auth/login.ts', 'src/auth/middleware.ts']
);

console.log(markdown);
// # Authentication
// 
// ## Overview
// ...
```

### Switching Providers

```bash
# Use Claude CLI
export LLM_PROVIDER=claude-cli

# Use Codex CLI  
export LLM_PROVIDER=codex-cli

# Use Agent SDK (default)
export LLM_PROVIDER=agent-sdk
