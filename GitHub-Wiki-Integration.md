# GitHub Wiki Integration

## Overview

The GitHub Wiki Integration area manages the complete lifecycle of synchronizing generated documentation to GitHub wiki repositories. It provides robust git repository management with support for cloning, updating, committing, and pushing changes, along with intelligent content diffing to avoid unnecessary commits. This subsystem handles authentication, branch management, and multiple repository operation modes to support different workflows (fresh, incremental, reuse).

**Core Responsibilities:**
- Git repository lifecycle management (clone, update, commit, push)
- Wiki page persistence with content change detection
- Sidebar generation for navigation
- Authentication handling via personal access tokens
- Support for multiple repository operation modes
- Integration with the wiki generation pipeline

## Key Components

### `GitRepositoryManager` (`src/github/git-repository-manager.ts`)
Low-level git operations manager that wraps the git CLI and provides a clean TypeScript API for repository operations.

**Responsibilities:**
- Execute git commands with proper error handling
- Manage repository state (exists, status, branch tracking)
- Handle authentication via URL manipulation
- Support multiple repository modes (fresh, incremental, reuse-or-clone)
- Provide shallow cloning for performance optimization

### `GitHubWikiWriter` (`src/github/github-wiki-writer.ts`)
High-level orchestrator for wiki documentation persistence that uses `GitRepositoryManager` under the hood.

**Responsibilities:**
- Write generated documentation pages to disk
- Generate and maintain wiki sidebar (`_Sidebar.md`)
- Detect content changes to avoid empty commits
- Coordinate commit and push operations
- Read existing wiki pages for incremental updates

### Configuration Integration (`src/config.ts`)
Defines wiki-related configuration options loaded from environment variables.

**Key Configuration Fields:**
- `wikiRepoUrl`: Git URL for the target wiki repository
- `wikiRepoPath`: Local checkout path
- `githubToken`: Personal access token for authentication
- `wikiRepoBranch`: Target branch (defaults to `master`)
- `wikiRepoMode`: Repository management strategy
- `wikiRepoShallow`: Enable shallow cloning

## How It Works

### Repository Initialization Flow

The wiki writer follows a lazy initialization pattern:

1. **First Access**: When `writeDocumentation()` or `readPage()` is called, `ensurePrepared()` triggers repository preparation
2. **Mode-Based Setup**: `GitRepositoryManager.prepare()` executes the appropriate workflow based on the configured mode:
   - **fresh**: Deletes existing repository and clones fresh copy
   - **incremental**: Updates existing repository or clones if missing
   - **reuse-or-clone**: Uses existing repository as-is or clones if missing
3. **Preparation Complete**: Sets `_prepared = true` to skip subsequent initialization

### Write Documentation Workflow

```typescript
async writeDocumentation(pages: Map<string, string>): Promise<void>
```

1. **Pre-flight Checks**: Ensures repository is prepared and checks for uncommitted changes
2. **Page Writing**: Iterates through provided pages, normalizing content and detecting changes
3. **Sidebar Update**: Generates navigation sidebar with ordered page links (Home → Architecture → Others)
4. **Commit & Push**: If changes detected, stages all files, commits with configured message, and pushes to remote

### Content Change Detection

The system normalizes content before comparison to avoid spurious updates:

```typescript
private normalizeContent(content: string): string {
  return ensureTrailingNewline(content).replace(/\r\n/g, '\n');
}
```

**Normalization Steps:**
1. Ensure trailing newline (GitHub wikis expect this)
2. Convert CRLF to LF for cross-platform consistency
3. Compare normalized existing content with normalized new content
4. Only write if content differs

### Page Name Mapping

Wiki page names are converted to filesystem-safe filenames:

```typescript
private mapPageNameToFile(pageName: string): string {
  // "Home" → "Home"
  // "GitHub Integration" → "GitHub-Integration"
  // "API/Auth Layer" → "APIAuth-Layer"
}
```

Special case: `"home"` (case-insensitive) always maps to `"Home"` to match GitHub wiki conventions.

### Sidebar Ordering

The sidebar follows a specific page order to improve navigation:

1. **Home** (if exists)
2. **Architecture** (if exists)
3. **All other pages** (alphabetically sorted)

## Important Functions/Classes

### `GitRepositoryManager`

#### Constructor Options
```typescript
interface GitRepositoryManagerOptions {
  remoteUrl: string;      // GitHub wiki git URL
  localPath: string;      // Where to clone/manage repo
  token?: string;         // PAT for authentication
  branch?: string;        // Target branch (default: 'master')
  mode?: RepositoryMode;  // 'fresh' | 'incremental' | 'reuse-or-clone'
  shallow?: boolean;      // Use --depth 1 for faster clones
}
```

#### `prepare(): Promise<void>`
Prepares repository based on configured mode. Safe to call multiple times (idempotent for incremental/reuse modes).

#### `status(): Promise<RepositoryStatus>`
Returns comprehensive repository state:
```typescript
interface RepositoryStatus {
  exists: boolean;              // Does .git directory exist?
  clean: boolean;               // No uncommitted changes?
  branch: string;               // Current branch name
  ahead: number;                // Commits ahead of origin
  behind: number;               // Commits behind origin
  uncommittedChanges: string[]; // Porcelain status lines
}
```

#### `update(): Promise<void>`
Updates repository to match remote state. **Critical**: Throws error if uncommitted changes exist (safety check to prevent data loss).

Workflow:
1. Check repository is clean
2. Fetch from origin
3. Checkout target branch if needed
4. Hard reset to `origin/<branch>`

#### `commit(message: string): Promise<boolean>`
Stages all changes and creates commit. Returns `false` if nothing to commit (useful for avoiding empty commits).

### `GitHubWikiWriter`

#### `writeDocumentation(pages: Map<string, string>): Promise<void>`
Main entry point for persisting documentation. Coordinates the entire write-commit-push workflow.

**Safety Features:**
- Warns if uncommitted changes exist before writing
- Skips commit/push if no changes detected
- Normalizes all content for consistent comparison

#### `readPage(pageName: string): Promise<string | undefined>`
Reads existing wiki page content. Used by the main application when `INCREMENTAL_DOCS=true` to support incremental documentation updates.

Returns `undefined` if page doesn't exist (ENOENT error).

#### Private: `writePages(pages: Map<string, string>): Promise<boolean>`
Writes individual wiki pages, logging each update. Returns `true` if any pages were modified.

#### Private: `writeSidebar(pages: Map<string, string>): Promise<boolean>`
Generates `_Sidebar.md` with format:
```markdown
* [[Home]]
* [[Architecture]]
* [[Area-Name]]
* [[Other-Area]]
```

Returns `true` if sidebar content changed.

## Developer Notes

### Authentication

GitHub wiki repositories use the same authentication as regular git repositories. The `GitRepositoryManager` injects credentials into the HTTPS URL:

```typescript
private buildAuthUrl(): string {
  const url = new URL(this._remoteUrl);
  url.username = 'x-access-token';
  url.password = this._token;  // GitHub PAT
  return url.toString();
}
```

**Important**: The token is redacted in error messages via `sanitizeGitArgs()` to prevent credential leaks in logs.

### Repository Modes

**fresh**: Best for CI/CD pipelines where you want a clean slate every run. Deletes and reclones the repository.

**incremental**: Recommended for development workflows. Reuses existing repository and pulls latest changes. Fails fast if uncommitted changes exist.

**reuse-or-clone**: Useful for local development with manual git management. Doesn't update existing repositories, only clones if missing.

### Error Handling

The git wrapper throws descriptive errors with sanitized command text:

```typescript
throw new Error(`git ${commandText} failed: ${error.message}`);
// Example: "git clone <redacted-url> /path/to/.wiki failed: ..."
```

### Content Normalization Gotchas

1. **Trailing Newlines**: GitHub wikis expect files to end with `\n`. The writer enforces this via `ensureTrailingNewline()`.
2. **Line Endings**: Always normalizes to LF (`\n`), even on Windows systems.
3. **Empty Content**: An empty page is treated as needing update if the existing file has content.

### Performance Considerations

- **Shallow Cloning**: Set `shallow: true` to use `--depth 1` for faster initial clones (useful for large wikis)
- **Lazy Preparation**: Repository is only prepared on first write/read operation
- **Change Detection**: Reads existing files to avoid unnecessary writes and commits

### Integration with Main Application

From `src/index.ts:179-186`:
```typescript
const wikiWriter = config.wikiRepoUrl
  ? new GitHubWikiWriter({
      wikiRepoUrl: config.wikiRepoUrl,
      localPath: config.wikiRepoPath || join(repoPath, '.wiki'),
      token: config.githubToken,
      defaultBranch: config.wikiRepoBranch,
      commitMessage: config.wikiCommitMessage,
      mode: config.wikiRepoMode,
      shallow: config.wikiRepoShallow,
    })
  : undefined;
```

The writer is conditionally created only if `GITHUB_WIKI_URL` or `WIKI_REPO_URL` is configured. If undefined, documentation is generated but not persisted.

## Usage Examples

### Basic Setup

```typescript
import { GitHubWikiWriter } from './github/github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/wiki-checkout',
  token: process.env.GITHUB_TOKEN,
  defaultBranch: 'master',
  commitMessage: 'Update wiki documentation',
  mode: 'incremental',
  shallow: true,
});

const pages = new Map([
  ['Home', '# Home\n\nWelcome to the wiki.'],
  ['Architecture', '# Architecture\n\n## Overview\n...'],
]);

await writer.writeDocumentation(pages);
```

### Reading Existing Pages (Incremental Updates)

```typescript
const existingHome = await writer.readPage('Home');
if (existingHome) {
  console.log('Found existing home page, updating...');
  // Pass to wiki generator for incremental update
} else {
  console.log('No existing home page, generating fresh...');
}
```

### Manual Repository Management

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const repo = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '/tmp/manual-wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'reuse-or-clone',
});

// Manual workflow
await repo.prepare();
const status = await repo.status();

if (!status.clean) {
  console.warn('Uncommitted changes:', status.uncommittedChanges);
}

// Make changes to files...

if (await repo.commit('Manual update')) {
  await repo.push();
}
```

### Environment Configuration

```bash
# Required for wiki writing
GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
GITHUB_TOKEN=ghp_xxxxxxxxxxxxx

# Optional customization
GITHUB_WIKI_PATH=.wiki
GITHUB_WIKI_BRANCH=master
GITHUB_WIKI_COMMIT_MESSAGE="Automated documentation update"
WIKI_REPO_MODE=incremental
WIKI_REPO_SHALLOW=true
```
