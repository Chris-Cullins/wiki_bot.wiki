### Write and Push Flow

```
writeDocumentation(pages)
    ↓
1. Validate input (skip if empty)
    ↓
2. Ensure repository prepared
    ↓
3. Check for uncommitted changes (warn only)
    ↓
4. Write page files
    ├─ Normalize content (trailing newlines, CRLF)
    ├─ Diff against existing files
    └─ Write only changed files
    ↓
5. Generate _Sidebar.md
    ├─ Order: Home → Architecture → Others (sorted)
    └─ Write if changed
    ↓
6. Stage all changes (git add .)
    ↓
7. Commit (skip if nothing to commit)
    ↓
8. Push to remote (if commit created)
```

### Authentication Flow

For HTTPS repositories with personal access tokens:

1. Parse the `remoteUrl` into URL components
2. Inject credentials as `x-access-token:TOKEN` in the URL authority
3. Use authenticated URL for `clone` and `push` operations
4. Sanitize URLs in error messages to prevent token leakage

**Example Transformation:**
```
Input:  https://github.com/user/repo.wiki.git
Output: https://x-access-token:ghp_xxx@github.com/user/repo.wiki.git
```

## Important Functions/Classes

### `GitRepositoryManager`

#### Constructor Options

```typescript
interface GitRepositoryManagerOptions {
  remoteUrl: string;        // Git repository URL
  localPath: string;        // Where to clone/manage repo
  token?: string;           // Personal access token for auth
  branch?: string;          // Target branch (default: 'master')
  mode?: RepositoryMode;    // 'fresh' | 'incremental' | 'reuse-or-clone'
  shallow?: boolean;        // Use --depth 1 for faster clone
}
```

#### `prepare(): Promise<void>`

Main entry point for repository initialization. Behavior depends on configured `mode`:

- **`fresh`**: Always removes existing repo and clones a fresh copy. Use in CI or when pristine state is required.
- **`incremental`**: Updates existing repo via `fetch` + `reset --hard`, or clones if not present. Default mode for active development.
- **`reuse-or-clone`**: Uses existing repo without any git operations, or clones if missing. Fastest option when local state is trusted.

#### `status(): Promise<RepositoryStatus>`

Returns comprehensive repository state information:

```typescript
interface RepositoryStatus {
  exists: boolean;              // Does .git directory exist?
  clean: boolean;               // Any uncommitted changes?
  branch: string;               // Current branch name
  ahead: number;                // Commits ahead of remote
  behind: number;               // Commits behind remote
  uncommittedChanges: string[]; // Lines from git status --porcelain
}
```

**Used by:** `update()` to prevent destructive operations, `writeDocumentation()` to warn about dirty state.

#### `update(): Promise<void>`

Safely synchronizes local repository with remote state:

1. Checks for uncommitted changes (throws if found)
2. Fetches latest changes from origin
3. Switches to target branch if needed
4. Hard resets to `origin/<branch>`

**⚠️ Warning:** Performs `git reset --hard` which discards local commits not on remote. Only safe because uncommitted changes are checked first.

#### `commit(message: string): Promise<boolean>`

Stages all changes and creates a commit. Returns `true` if commit was created, `false` if there was nothing to commit.

**Implementation Detail:** Catches "nothing to commit" errors and returns `false` instead of throwing, enabling clean conditional push logic.

**Typical Pattern:**
```typescript
const hasChanges = await manager.commit('Update documentation');
if (hasChanges) {
  await manager.push();
}
```

#### `clone(): Promise<void>`

Clones the remote repository to the local path.

**Flags Applied:**
- `--branch <branch>`: Clone specific branch
- `--depth 1`: Shallow clone if `shallow: true`
- Authenticated URL injected automatically if token provided

#### `push(): Promise<void>`

Pushes local commits to remote repository using `git push origin HEAD:<branch>`.

**Security:** Uses authenticated URL with sanitized error messages.

### `GitHubWikiWriter`

#### Constructor Options

```typescript
interface GitHubWikiWriterOptions {
  wikiRepoUrl: string;        // Git URL for wiki (e.g., repo.wiki.git)
  localPath: string;          // Local checkout directory
  token?: string;             // GitHub personal access token
  defaultBranch?: string;     // Branch to push to (default: 'master')
  commitMessage?: string;     // Custom commit message
  mode?: RepositoryMode;      // Repository management mode
  shallow?: boolean;          // Use shallow clone
}
```

#### `writeDocumentation(pages: Map<string, string>): Promise<void>`

Main public API. Persists a map of page names to markdown content as wiki pages.

**Process:**
1. Validates input (skips if `pages.size === 0`)
2. Ensures repository is prepared (calls `prepare()` once)
3. Checks repository status (warns if uncommitted changes exist)
4. Writes all page files as `PageName.md` (only if content changed)
5. Generates `_Sidebar.md` with navigation links (only if changed)
6. Commits changes if any files were updated
7. Pushes to remote if commit was created

**Content Normalization:**
- Ensures trailing newline on all files
- Normalizes CRLF to LF
- Performs byte-level comparison to avoid spurious updates

#### `readPage(pageName: string): Promise<string | undefined>`

Reads an existing wiki page from the local repository. Returns `undefined` if page doesn't exist.

**Use Case:** Incremental documentation updates where existing content needs to be preserved or augmented.

#### `mapPageNameToFile(pageName: string): string`

Converts human-readable page names to filesystem-safe filenames following GitHub wiki conventions.

**Transformation Rules:**
- `"Home"` → `"Home"` (special case, required by GitHub wikis)
- Empty/whitespace → `"Page"`
- Remove all non-alphanumeric characters except spaces, hyphens, underscores
- Replace spaces with hyphens
- Preserve original casing

**Examples:**
```typescript
mapPageNameToFile("Storage Layer")    // → "Storage-Layer"
mapPageNameToFile("API & Services")   // → "API-Services"
mapPageNameToFile("home")             // → "Home"
mapPageNameToFile("  ")               // → "Page"
```

#### `orderPagesForSidebar(pages: Map<string, string>): string[]`

Creates a sorted list of page names for sidebar navigation with intelligent ordering:

1. **"Home"** (if exists) - Always first
2. **"Architecture"** (if exists) - Always second
3. **All other pages** - Alphabetically sorted

**Generated Sidebar Format:**
```markdown
* [[Home]]
* [[Architecture]]
* [[API-Layer]]
* [[Storage-Layer]]
* [[Testing]]
```

#### `hasContentChanged(filePath: string, newContent: string): Promise<boolean>`

Performs normalized content comparison to determine if a file needs updating.

**Normalization:**
- Ensures trailing newline
- Converts CRLF to LF
- Byte-level comparison after normalization

**Returns `true` if:**
- File doesn't exist (ENOENT)
- File read fails for other reasons (warns and assumes changed)
- Normalized content differs

## Developer Notes

### Authentication and Security

**Token Injection:**
GitHub personal access tokens are injected into HTTPS URLs as `x-access-token:TOKEN@host`. This is the recommended method for automated tools and avoids credential prompts.

**Required Token Scopes:**
- `repo` - For private repository wikis
- `public_repo` - For public repository wikis (if writing)
- No scope needed for read-only access to public wikis

**Security Best Practices:**
1. **Always use `sanitize: true`** in `runGit()` calls that include URLs
2. **Never log raw authenticated URLs** - use `sanitizeGitArgs()`
3. **Set `GIT_TERMINAL_PROMPT=0`** to prevent interactive credential prompts (already configured in `runGit()`)

### Repository Mode Selection

| Mode | Use Case | Safety | Speed | Network I/O |
|------|----------|--------|-------|-------------|
| `fresh` | CI pipelines, automated builds | Highest - always pristine | Slowest - full clone every time | High - full clone |
| `incremental` | Active development, iterative updates | Medium - checks conflicts | Medium - fetch + reset | Medium - fetch only |
| `reuse-or-clone` | Trusted environments, maximum speed | Lowest - trusts local state | Fastest - no git ops if exists | Low - clone once only |

**Recommendations:**
- **CI/CD:** Use `fresh` to guarantee clean state
- **Development:** Use `incremental` for safety with reasonable performance
- **Local Testing:** Use `reuse-or-clone` for rapid iteration

### Common Gotchas

#### 1. GitHub Wiki Branch Names

GitHub wikis use `master` by default, **not** `main`. Always verify the actual branch name:

```bash
git ls-remote --symref https://github.com/user/repo.wiki.git HEAD
```

#### 2. Empty Commits

The `commit()` method returns `false` when there's nothing to commit, rather than throwing an error. Always check the return value before pushing:

```typescript
const committed = await manager.commit('Update docs');
if (committed) {
  await manager.push();
} else {
  console.log('No changes to push');
}
```

#### 3. Shallow Clones and History

When using `shallow: true`, operations requiring full history may fail or return incomplete results:

- `git log` - Only shows commits in shallow history
- `git blame` - Limited to available commits
- `git rev-list` - May produce incorrect ahead/behind counts

**Trade-off:** Shallow clones are 70-90% faster for large repos, but sacrifice full history access.

#### 4. Path Requirements

Both `localPath` and file paths must be **absolute**. Always use `resolve()`:

```typescript
import { resolve } from 'path';

const manager = new GitRepositoryManager({
  localPath: resolve(options.localPath),
  // ...
});
```

#### 5. Uncommitted Changes Handling

`GitHubWikiWriter.writeDocumentation()` **warns** about uncommitted changes but continues. `GitRepositoryManager.update()` **throws** and aborts.

**Design Rationale:** Writing documentation is additive (safe to proceed with uncommitted changes), but updating is destructive (requires clean state).

### Error Handling Patterns

All git operations may throw errors. Wrap in try-catch for production use:

```typescript
try {
  await wikiWriter.writeDocumentation(pages);
  console.log('✅ Wiki updated successfully');
} catch (error) {
  if (error.message.includes('uncommitted changes')) {
    console.error('⚠️  Repository has uncommitted changes - cannot update');
    // Decide whether to stash, reset, or abort
  } else if (error.message.includes('Authentication failed')) {
    console.error('❌ Invalid GitHub token or insufficient permissions');
  } else {
    console.error('❌ Failed to update wiki:', error);
    throw error;
  }
}
```

### Performance Considerations

**Large Repositories:**
- Use `shallow: true` to reduce clone time (70-90% faster)
- Use `mode: 'reuse-or-clone'` in development to avoid repeated network I/O

**Many Pages:**
- File writes are sequential but I/O-bound
- Consider batching if writing 100+ pages (future optimization)
- Commit and push are single operations regardless of file count

**Network Operations:**
- `prepare()` - Network I/O for clone/fetch
- `push()` - Network I/O for push
- All other operations are local filesystem only

**Optimization Example:**
```typescript
// Fast mode for local development
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.local-wiki',
  mode: 'reuse-or-clone',  // No fetch/pull
  shallow: true,           // Fast initial clone
});
```

## Usage Examples

### Basic Usage (Production)

```typescript
import { GitHubWikiWriter } from './wiki-storage/github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/repo-wiki',
  token: process.env.GITHUB_TOKEN,
  commitMessage: 'Update documentation',
  mode: 'incremental',
});

const pages = new Map([
  ['Home', '# Welcome\n\nRepository overview.'],
  ['Architecture', '# Architecture\n\nSystem design.'],
  ['API Reference', '# API\n\nEndpoints and usage.'],
]);

await writer.writeDocumentation(pages);
```

### CI/CD Integration

```typescript
// Always use fresh mode in CI for guaranteed clean state
const writer = new GitHubWikiWriter({
  wikiRepoUrl: process.env.WIKI_URL,
  localPath: './temp-wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'fresh',          // Clean slate every run
  shallow: true,          // Faster clone
  commitMessage: `CI: Update docs from ${process.env.CI_COMMIT_SHA}`,
});

try {
  await writer.writeDocumentation(generatedPages);
  console.log('✅ Wiki updated in CI');
} catch (error) {
  console.error('❌ CI wiki update failed:', error);
  process.exit(1);
}
```

### Local Development (Fast Iteration)

```typescript
// Maximum speed for local testing
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.dev-wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'reuse-or-clone',  // No pulls, reuse local state
});

// Rapid iteration without network overhead
await writer.writeDocumentation(testPages);
```

### Manual Repository Management

```typescript
import { GitRepositoryManager } from './wiki-storage/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/custom-wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
});

// Initialize
await manager.prepare();

// Check state
const status = await manager.status();
console.log(`Branch: ${status.branch}`);
console.log(`Clean: ${status.clean}`);
console.log(`Ahead/Behind: ${status.ahead}/${status.behind}`);

// Perform custom file operations
// ... your logic here ...

// Commit and push
const committed = await manager.commit('Custom update');
if (committed) {
  await manager.push();
  console.log('✅ Changes pushed');
} else {
  console.log('ℹ️  No changes to push');
}
```

### Incremental Page Updates

```typescript
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

// First run: Create initial documentation
await writer.writeDocumentation(new Map([
  ['Home', homeContent],
  ['Architecture', archContent],
]));

// Later: Add new page (all existing pages must be included)
await writer.writeDocumentation(new Map([
  ['Home', homeContent],
  ['Architecture', archContent],
  ['API Reference', apiContent],  // New page
]));

// Note: Must provide complete page set each time
// System doesn't track deltas, only diffs file content
```

### Reading Existing Pages

```typescript
const writer = new GitHubWikiWriter({ /* ... */ });

// Read existing page content
const existingHome = await writer.readPage('Home');

if (existingHome) {
  console.log('Existing home page:', existingHome);
  // Augment or merge with new content
} else {
  console.log('Home page does not exist yet');
}
```

### Error Recovery Pattern

```typescript
const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

await manager.prepare();

const status = await manager.status();

if (!status.clean) {
  console.warn('⚠️  Repository has uncommitted changes:');
  console.warn(status.uncommittedChanges.join('\n'));
  
  // Option 1: Stash changes
  // await manager.runGit(['stash']);
  
  // Option 2: Reset hard (destructive!)
  // await manager.clean();
  // await manager.clone();
  
  // Option 3: Abort and let user decide
  throw new Error('Cannot proceed with uncommitted changes');
}

// Safe to proceed
await manager.update();
