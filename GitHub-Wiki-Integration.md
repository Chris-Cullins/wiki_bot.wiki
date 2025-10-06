# GitHub Wiki Integration

## Overview

The GitHub Wiki Integration area manages the persistence layer between generated documentation and GitHub's wiki repositories. It provides a complete git workflow abstraction that handles repository cloning, incremental updates, change detection, and pushing documentation to remote wiki repositories.

**Core Responsibilities:**
- Clone and manage local copies of GitHub wiki repositories
- Detect and track changes in documentation content
- Stage, commit, and push wiki updates with proper git hygiene
- Support multiple operational modes (fresh, incremental, reuse-or-clone)
- Handle authentication for private wiki repositories
- Prevent unnecessary writes when content hasn't changed

## Key Components

### `GitRepositoryManager` (src/github/git-repository-manager.ts:47)

Core git operations manager providing low-level repository lifecycle control.

**Key Features:**
- Manages clone/fetch/pull/push operations
- Tracks repository status (uncommitted changes, branch state, ahead/behind counts)
- Supports shallow clones for performance
- Handles authenticated HTTPS URLs with token injection
- Sanitizes git commands in error messages to prevent credential leaks

**Primary Methods:**
- `prepare()`: Initializes repository based on configured mode
- `status()`: Returns detailed repository state
- `commit(message)`: Creates commits only when changes exist
- `push()`: Pushes to remote with proper branch tracking

### `GitHubWikiWriter` (src/github/github-wiki-writer.ts:26)

High-level wiki persistence manager that translates documentation maps into git operations.

**Key Features:**
- Writes documentation pages as markdown files
- Auto-generates `_Sidebar.md` for wiki navigation
- Detects content changes to avoid no-op commits
- Normalizes content (trailing newlines, line endings)
- Supports cleanup of existing markdown files in fresh mode
- Orders sidebar entries (Home first, Architecture second, rest alphabetically)

**Primary Methods:**
- `writeDocumentation(pages)`: Main entry point for persisting wiki pages
- `readPage(pageName)`: Reads existing wiki content for incremental updates
- `writePages(pages)`: Persists individual page files
- `writeSidebar(pages)`: Generates navigation sidebar

## How It Works

### Repository Initialization Flow

```
1. GitHubWikiWriter constructor creates GitRepositoryManager
2. First writeDocumentation() call triggers ensurePrepared()
3. GitRepositoryManager.prepare() executes mode-specific logic:
   - fresh: Delete existing → Clone fresh copy
   - incremental: Update if exists, otherwise clone
   - reuse-or-clone: Use existing or clone if missing
4. Optional cleanup removes existing .md files (fresh mode only)
```

### Write and Commit Flow

```
1. writeDocumentation() receives Map<pageName, content>
2. For each page:
   - Convert page name to filesystem-safe filename
   - Normalize content (line endings, trailing newline)
   - Check if content differs from existing file
   - Write only changed pages
3. Generate/update _Sidebar.md with ordered page links
4. If any changes detected:
   - Stage all changes (git add .)
   - Create commit with configured message
   - Push to remote wiki repository
```

### Change Detection Logic (src/github/github-wiki-writer.ts:173)

The `hasContentChanged()` method prevents unnecessary commits:

```typescript
1. Read existing file content
2. Normalize both existing and new content:
   - Ensure trailing newline
   - Convert CRLF → LF
3. Compare normalized strings
4. Return true if different or file doesn't exist
```

This ensures that whitespace-only differences don't trigger commits.

## Important Functions/Classes

### `GitRepositoryManager.prepare()` (src/github/git-repository-manager.ts:65)

**Purpose:** Ensures repository is in correct state before operations.

**Mode Behaviors:**
- `fresh`: Always starts clean (removes existing directory if present)
- `incremental`: Updates existing repo or clones if missing; fails if uncommitted changes exist
- `reuse-or-clone`: Uses existing repo as-is without updates; clones only if missing

**Usage:** Called automatically by `GitHubWikiWriter.ensurePrepared()` before first write operation.

### `GitRepositoryManager.status()` (src/github/git-repository-manager.ts:92)

**Purpose:** Comprehensive repository state inspection.

**Returns `RepositoryStatus`:**
```typescript
{
  exists: boolean;          // Does .git directory exist?
  clean: boolean;           // Any uncommitted changes?
  branch: string;           // Current branch name
  ahead: number;            // Commits ahead of remote
  behind: number;           // Commits behind remote
  uncommittedChanges: string[]; // Porcelain status lines
}
```

**Implementation Notes:**
- Uses `git status --porcelain` for uncommitted changes
- Uses `git rev-list --left-right --count` for ahead/behind tracking
- Allows failure for tracking command (returns 0,0 if not tracking remote)

### `GitHubWikiWriter.mapPageNameToFile()` (src/github/github-wiki-writer.ts:152)

**Purpose:** Converts human-readable page names to filesystem-safe filenames.

**Transformation Rules:**
1. Trim whitespace
2. Empty string → "Page"
3. "home" (case-insensitive) → "Home"
4. Remove non-alphanumeric chars (except spaces, hyphens, underscores)
5. Replace spaces with hyphens

**Examples:**
- "GitHub Integration" → "GitHub-Integration"
- "home" → "Home"
- "API / Endpoints!" → "API-Endpoints"

### `GitRepositoryManager.buildAuthUrl()` (src/github/git-repository-manager.ts:247)

**Purpose:** Injects authentication token into HTTPS URLs for git operations.

**Behavior:**
- Returns original URL if no token provided or not HTTP(S)
- Sets username to `x-access-token` (GitHub convention)
- Sets password to the PAT token value
- Handles malformed URLs gracefully

**Security:** Combined with `sanitizeGitArgs()` to prevent credential leaks in error messages.

## Developer Notes

### Important Gotchas

**1. Repository State Management**

The `incremental` mode will **fail** if uncommitted changes exist in the local wiki directory. This is intentional to prevent data loss. The status check in `update()` (src/github/git-repository-manager.ts:152) throws an error listing uncommitted files.

**Workaround:** Use `fresh` mode to force clean slate, or manually commit/stash changes in the wiki directory.

**2. Shallow Clones and Branch Switching**

When `shallow: true` is enabled, only the target branch history is cloned. Attempting to checkout other branches will fail. This is a performance optimization suitable for automated workflows that only write to a single branch.

**3. Content Normalization**

All content is normalized in two places:
- `ensureTrailingNewline()`: Adds final newline if missing
- `normalizeContent()`: Converts CRLR → LF and ensures trailing newline

**Why:** Git on different platforms treats line endings and EOF newlines differently. Normalization prevents spurious diffs.

**4. Page Name Sanitization**

Special case: The `GitHubWikiWriter.sanitizePageName()` helper in `src/index.ts:234` preserves slashes and other characters that `mapPageNameToFile()` removes. Always use `sanitizePageName()` for user-facing page names before passing to `writeDocumentation()`.

**5. Sidebar Ordering**

The sidebar order is hardcoded in `orderPagesForSidebar()` (src/github/github-wiki-writer.ts:165):
1. Home (if exists)
2. Architecture (if exists)  
3. All other pages alphabetically

**To customize:** Modify the ordering logic or introduce a configuration option.

### Best Practices

**1. Use Incremental Mode for Regular Updates**

The `incremental` mode is ideal for CI/CD workflows:
```typescript
{
  mode: 'incremental',
  cleanupOnFresh: false
}
```

This updates existing content and avoids deleting pages not managed by the bot.

**2. Use Fresh Mode for Complete Regeneration**

When restructuring documentation:
```typescript
{
  mode: 'fresh',
  cleanupOnFresh: true
}
```

This removes all existing markdown files and starts clean. Useful for removing obsolete pages.

**3. Leverage Shallow Clones in Automation**

For CI pipelines that only write (never read history):
```typescript
{
  shallow: true,
  mode: 'incremental'
}
```

This reduces clone time and disk usage significantly for large wikis.

**4. Always Handle Token Security**

Never log or expose the raw token. The `sanitizeGitArgs()` method redacts URLs in error messages, but ensure tokens aren't passed through console output or stored in logs.

## Usage Examples

### Basic Wiki Writer Setup

```typescript
import { GitHubWikiWriter } from './github/github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  defaultBranch: 'master',
  commitMessage: 'Update wiki documentation',
  mode: 'incremental',
  shallow: true,
  cleanupOnFresh: false
});

// Generate documentation
const docs = new Map([
  ['Home', '# Home\n\nWelcome to the wiki!'],
  ['Architecture', '# Architecture\n\n...']
]);

// Write to wiki repository
await writer.writeDocumentation(docs);
```

### Reading Existing Content for Incremental Updates

```typescript
const existingHome = await writer.readPage('Home');

if (existingHome) {
  // Merge new content with existing
  const updated = mergeContent(existingHome, newContent);
  docs.set('Home', updated);
} else {
  // Fresh page
  docs.set('Home', newContent);
}

await writer.writeDocumentation(docs);
```

### Repository Status Inspection

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental'
});

await manager.prepare();

const status = await manager.status();

if (!status.clean) {
  console.warn('Uncommitted changes:', status.uncommittedChanges);
}

if (status.behind > 0) {
  console.log(`Behind remote by ${status.behind} commits`);
  await manager.update();
}
```

### Fresh Mode with Cleanup

```typescript
// Remove all existing markdown and regenerate from scratch
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'fresh',
  cleanupOnFresh: true
});

// All .md files will be deleted before writing new docs
await writer.writeDocumentation(newDocs);
```

### Integration with Main Bot (src/index.ts:96)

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
      cleanupOnFresh: config.wikiFreshClean,
    })
  : undefined;

// Later in workflow...
if (wikiWriter) {
  await wikiWriter.writeDocumentation(allDocs);
}
```
