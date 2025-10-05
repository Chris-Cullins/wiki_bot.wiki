### Write and Push Flow

```
writeDocumentation(pages)
       ↓
1. Prepare repository (clone/update)
       ↓
2. Check status for uncommitted changes
       ↓
3. Write all page files (*.md)
       ↓
4. Generate and write _Sidebar.md
       ↓
5. Stage all changes (git add .)
       ↓
6. Commit with message
       ↓
7. Push to remote (if changes exist)
```

### Authentication Mechanism

For HTTPS repositories with tokens:
1. Parse the remote URL
2. Inject token as `x-access-token:TOKEN@host`
3. Use modified URL for clone/push operations
4. Sanitize URLs in error messages to prevent token leakage

## Important Functions/Classes

### `GitRepositoryManager`

#### Constructor Options

```typescript
interface GitRepositoryManagerOptions {
  remoteUrl: string;        // Git repository URL
  localPath: string;        // Where to clone/manage repo
  token?: string;           // PAT for authentication
  branch?: string;          // Target branch (default: 'master')
  mode?: RepositoryMode;    // How to manage repo state
  shallow?: boolean;        // Use --depth 1 for faster clone
}
```

#### `prepare(): Promise<void>`

Main entry point for repository initialization. Behavior depends on `mode`:

- **`fresh`**: Always removes existing repo and clones fresh copy
- **`incremental`**: Updates existing repo or clones if not present
- **`reuse-or-clone`**: Uses existing repo as-is or clones if needed

**Use Cases:**
- `fresh`: CI environments where clean state is required
- `incremental`: Development workflows with ongoing updates
- `reuse-or-clone`: Maximum speed when local state is trusted

#### `status(): Promise<RepositoryStatus>`

Returns comprehensive repository state:

```typescript
interface RepositoryStatus {
  exists: boolean;              // Does .git directory exist?
  clean: boolean;               // Any uncommitted changes?
  branch: string;               // Current branch name
  ahead: number;                // Commits ahead of remote
  behind: number;               // Commits behind remote
  uncommittedChanges: string[]; // Output of git status --porcelain
}
```

**Important:** Used to prevent destructive operations when uncommitted changes exist.

#### `update(): Promise<void>`

Safely updates repository to latest remote state:

1. Checks for uncommitted changes (throws if found)
2. Fetches from origin
3. Switches to target branch if needed
4. Hard resets to `origin/branch`

**⚠️ Warning:** This performs a `git reset --hard` and will discard local commits not on remote.

#### `commit(message: string): Promise<boolean>`

Stages all changes and creates a commit. Returns `true` if commit created, `false` if nothing to commit.

**Pattern:**
```typescript
const hasChanges = await manager.commit('Update docs');
if (hasChanges) {
  await manager.push();
}
```

### `GitHubWikiWriter`

#### Constructor Options

```typescript
interface GitHubWikiWriterOptions {
  wikiRepoUrl: string;        // Git URL for wiki (e.g., repo.wiki.git)
  localPath: string;          // Local checkout path
  token?: string;             // GitHub PAT
  defaultBranch?: string;     // Default: 'master'
  commitMessage?: string;     // Custom commit message
  mode?: RepositoryMode;      // Repository mode
  shallow?: boolean;          // Use shallow clone
}
```

#### `writeDocumentation(pages: Map<string, string>): Promise<void>`

Main public API. Takes a map of page names to markdown content and persists to wiki.

**Process:**
1. Validates input (skips if empty)
2. Prepares repository
3. Warns if uncommitted changes exist
4. Writes all pages as `PageName.md` files
5. Generates `_Sidebar.md` with links
6. Commits and pushes if changes detected

#### `mapPageNameToFile(pageName: string): string`

Converts human-readable page names to filesystem-safe filenames:

- `"Home"` → `"Home"` (special case, required by GitHub)
- `"Storage Layer"` → `"Storage-Layer"`
- `"API & Config"` → `"API-Config"`
- Empty/whitespace → `"Page"`

**Rules:**
- Removes non-alphanumeric characters (except spaces, hyphens, underscores)
- Replaces spaces with hyphens
- Preserves case

#### `orderPagesForSidebar(pages: Map<string, string>): string[]`

Creates a sorted list for sidebar navigation:

1. "Home" (if exists) - always first
2. "Architecture" (if exists) - second
3. All other pages - alphabetically sorted

**Example Output:**
```markdown
* [[Home]]
* [[Architecture]]
* [[API-Layer]]
* [[Storage-Layer]]
* [[Testing-Guide]]
```

## Developer Notes

### Authentication Best Practices

1. **Always use tokens for HTTPS**: The token is automatically injected into URLs
2. **Never log raw URLs**: Use `sanitize: true` in `runGit()` calls that include URLs
3. **Set `GIT_TERMINAL_PROMPT=0`**: Prevents hanging on credential prompts (already configured)

### Repository State Management

**Critical Safety Feature:**
The `update()` method checks for uncommitted changes before performing destructive operations. This prevents accidental data loss:

```typescript
const status = await manager.status();
if (!status.clean) {
  throw new Error('Cannot update: repository has uncommitted changes');
}
```

**When to Use Each Mode:**

| Mode | Use Case | Safety | Speed |
|------|----------|--------|-------|
| `fresh` | CI, clean builds | Safest - always pristine | Slowest - full clone each time |
| `incremental` | Active development | Medium - checks for conflicts | Medium - pulls updates |
| `reuse-or-clone` | Trusted environments | Lowest - trusts local state | Fastest - no git operations |

### Common Gotchas

1. **GitHub Wiki Branch Names**: GitHub wikis use `master`, not `main`. Always check the actual branch name.

2. **Empty Commits**: The `commit()` method handles this gracefully, returning `false` instead of throwing. Always check the return value before pushing.

3. **Shallow Clones and History**: If using `shallow: true`, operations requiring full history (like `git log`) may fail or return incomplete data.

4. **File Path Absolute Requirement**: `localPath` must be absolute. Use `resolve()` to ensure this:
   ```typescript
   import { resolve } from 'path';
   const localPath = resolve(options.localPath);
   ```

5. **Token Permissions**: The GitHub token needs:
   - `repo` scope for private wikis
   - `public_repo` scope for public wikis
   - No special scope needed if wiki is public and you're only reading

### Error Handling Patterns

All git operations may throw. Wrap in try-catch for production:

```typescript
try {
  await wikiWriter.writeDocumentation(pages);
  console.log('✅ Wiki updated successfully');
} catch (error) {
  if (error.message.includes('uncommitted changes')) {
    console.error('⚠️  Local wiki has uncommitted changes');
    // Handle appropriately
  } else {
    console.error('❌ Failed to update wiki:', error);
    throw error;
  }
}
```

### Performance Considerations

**Large Repositories:**
- Use `shallow: true` to reduce clone time (70-90% faster for large repos)
- Use `mode: 'reuse-or-clone'` in development to avoid repeated network operations

**Many Pages:**
- File writes are sequential but I/O-bound. Consider batching if writing 100+ pages
- Commit and push are single operations regardless of file count

**Network Optimization:**
- `prepare()` does network operations (clone/fetch)
- `push()` does network operations
- Everything else is local and fast

## Usage Examples

### Basic Usage (from `index.ts`)

```typescript
import { GitHubWikiWriter } from './wiki-storage/github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/repo-wiki',
  token: process.env.GITHUB_TOKEN,
  commitMessage: 'Automated wiki update',
  mode: 'incremental',
});

const pages = new Map([
  ['Home', '# Welcome\n\nThis is the home page.'],
  ['Architecture', '# Architecture\n\nSystem design overview.'],
  ['API Reference', '# API\n\nEndpoint documentation.'],
]);

await writer.writeDocumentation(pages);
```

### Advanced: Manual Repository Management

```typescript
import { GitRepositoryManager } from './wiki-storage/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/custom-wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
});

// Prepare repository
await manager.prepare();

// Check status
const status = await manager.status();
console.log(`Branch: ${status.branch}`);
console.log(`Clean: ${status.clean}`);
console.log(`Ahead: ${status.ahead}, Behind: ${status.behind}`);

// Write custom content (manual file operations)
// ... your file writing logic ...

// Commit and push
const committed = await manager.commit('Custom update');
if (committed) {
  await manager.push();
}
```

### CI Integration Pattern

```typescript
// In CI environment - always use fresh mode
const writer = new GitHubWikiWriter({
  wikiRepoUrl: process.env.WIKI_URL,
  localPath: './temp-wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'fresh',          // Clean state guaranteed
  shallow: true,          // Fast clone
  commitMessage: `Update from CI - ${process.env.CI_COMMIT_SHA}`,
});

await writer.writeDocumentation(generatedPages);
```

### Development Mode (Fast Iteration)

```typescript
// During development - reuse local wiki
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.dev-wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'reuse-or-clone',  // No pulls, maximum speed
});

await writer.writeDocumentation(testPages);
```

### Incremental Page Updates

```typescript
const writer = new GitHubWikiWriter({ /* ... */ });

// First run: Create initial pages
await writer.writeDocumentation(new Map([
  ['Home', homeContent],
  ['Architecture', archContent],
]));

// Later: Add more pages (previous pages unchanged)
await writer.writeDocumentation(new Map([
  ['Home', homeContent],
  ['Architecture', archContent],
  ['API Reference', apiContent],  // New page
]));

// Note: All pages must be provided each time
// The system doesn't track "only changed pages"
