# GitHub Integration

## Overview

The GitHub Integration area manages all Git repository operations and wiki publishing for the automated documentation system. It provides a safe, mode-aware repository manager that handles cloning, updating, and pushing changes, along with a specialized wiki writer that generates and publishes documentation pages to GitHub wikis.

**Key Responsibilities:**
- Clone and manage local Git repositories with configurable strategies
- Handle authentication for GitHub operations using personal access tokens
- Persist generated documentation to GitHub wiki repositories
- Detect content changes and create atomic commits
- Generate navigation sidebars automatically

## Key Components

### git-repository-manager.ts
Core Git operations manager providing three repository modes (`fresh`, `incremental`, `reuse-or-clone`) with safety checks for uncommitted changes.

### github-wiki-writer.ts
High-level wiki publishing interface that orchestrates page generation, change detection, and Git operations.

### config.ts
Configuration management extracting GitHub-related settings from environment variables, including repository modes, tokens, and URLs.

## How It Works

### Repository Management Flow

1. **Initialization**: `GitRepositoryManager` is constructed with remote URL, local path, token, branch, and mode
2. **Preparation**: The `prepare()` method executes mode-specific logic:
   - `fresh`: Cleans existing repo and clones fresh copy
   - `incremental`: Updates existing repo or clones if missing
   - `reuse-or-clone`: Clones only if repo doesn't exist locally
3. **Operations**: Standard Git operations (commit, push, status) are executed via `execFileAsync`
4. **Safety**: All destructive operations check repository status first

### Wiki Publishing Flow

1. **Preparation**: Wiki repository is cloned/updated on first use
2. **Change Detection**: Each page's content is normalized and compared against existing files
3. **Page Writing**: Modified pages are written to `.md` files with slugified names
4. **Sidebar Generation**: `_Sidebar.md` is generated with ordered page links (Home first, Architecture second, rest alphabetical)
5. **Commit & Push**: Changes are staged, committed with configured message, and pushed to remote

### Authentication

Authentication uses GitHub personal access tokens embedded in HTTPS URLs:
```typescript
// Token is injected as username with 'x-access-token' pattern
url.username = 'x-access-token';
url.password = this._token;
// Results in: https://x-access-token:TOKEN@github.com/user/repo.wiki.git
```

## Important Functions/Classes

### GitRepositoryManager

**Constructor Options:**
- `remoteUrl`: GitHub repository URL (HTTPS or SSH)
- `localPath`: Filesystem path for local clone
- `token`: GitHub personal access token for authentication
- `branch`: Target branch (defaults to `master` for wikis)
- `mode`: Repository management strategy
- `shallow`: Use `--depth 1` for faster cloning

**Key Methods:**

**`prepare(): Promise<void>`**  
Executes mode-specific repository preparation. Must be called before other operations.

**`status(): Promise<RepositoryStatus>`**  
Returns comprehensive repository state including:
- `exists`: Whether local repository exists
- `clean`: No uncommitted changes
- `branch`: Current branch name
- `ahead`/`behind`: Commit counts vs origin
- `uncommittedChanges`: Array of modified file paths

**`update(): Promise<void>`**  
Safely updates repository to match remote state. Throws if uncommitted changes exist. Performs `fetch`, `checkout`, and `reset --hard` sequence.

**`commit(message: string): Promise<boolean>`**  
Stages all changes and creates commit. Returns `false` if nothing to commit, `true` if commit created.

**`push(): Promise<void>`**  
Pushes current branch to remote. Uses authenticated URL if token provided.

### GitHubWikiWriter

**Constructor Options:**
- `wikiRepoUrl`: GitHub wiki repository URL (typically `https://github.com/user/repo.wiki.git`)
- `localPath`: Local checkout path
- `token`: GitHub personal access token
- `defaultBranch`: Branch for commits (default: `master`)
- `commitMessage`: Message for documentation commits
- `mode`: Repository mode (default: `incremental`)
- `shallow`: Use shallow clone (default: `false`)

**Key Methods:**

**`writeDocumentation(pages: Map<string, string>): Promise<void>`**  
Main entry point. Writes all pages, generates sidebar, commits, and pushes if changes detected.

**`readPage(pageName: string): Promise<string | undefined>`**  
Reads existing page content from local wiki repository. Used for incremental documentation updates. Returns `undefined` if page doesn't exist.

**Private: `mapPageNameToFile(pageName: string): string`**  
Converts page names to filesystem-safe filenames:
- `"Home"` → `"Home"`
- `"GitHub Integration"` → `"GitHub-Integration"`
- Strips non-alphanumeric characters except spaces, hyphens, underscores

**Private: `hasContentChanged(filePath: string, newContent: string): Promise<boolean>`**  
Normalizes line endings and trailing newlines before comparing content. Prevents unnecessary commits for whitespace-only changes.

## Developer Notes

### Security Considerations

- **Token Sanitization**: Git commands are sanitized in error messages using `sanitizeGitArgs()` to prevent token leakage in logs
- **URL Redaction**: URLs containing credentials are replaced with `<redacted-url>` in output
- **Environment Isolation**: `GIT_TERMINAL_PROMPT=0` prevents interactive password prompts

### Important Gotchas

1. **Uncommitted Changes**: `update()` will throw if uncommitted changes exist. Always check `status().clean` first if uncertain.

2. **GitHub Wiki URL Format**: GitHub wikis use a different URL pattern:
   ```
   Repo:  https://github.com/user/repo.git
   Wiki:  https://github.com/user/repo.wiki.git
   ```

3. **Page Name Normalization**: The wiki writer normalizes page names to ensure valid filenames. `"API / Reference"` becomes `"API--Reference.md"`.

4. **Sidebar Ordering**: Home always appears first, Architecture second, remaining pages alphabetically. Modify `orderPagesForSidebar()` to customize.

5. **Trailing Newlines**: All content is normalized to end with exactly one newline via `ensureTrailingNewline()`.

6. **Lazy Preparation**: `GitHubWikiWriter` uses `ensurePrepared()` to delay repository operations until first use.

### Configuration Best Practices

**Environment Variables (from config.ts:61-97):**
```bash
# Required for wiki publishing
GITHUB_WIKI_URL=https://github.com/user/repo.wiki.git
GITHUB_TOKEN=ghp_xxxxxxxxxxxx

# Optional configuration
WIKI_REPO_PATH=./.wiki                    # Local clone path
WIKI_REPO_MODE=incremental                # fresh|incremental|reuse-or-clone
WIKI_REPO_SHALLOW=true                    # Faster cloning
GITHUB_WIKI_BRANCH=master                 # Target branch
GITHUB_WIKI_COMMIT_MESSAGE="Custom msg"   # Commit message
```

**Mode Selection:**
- **`fresh`**: CI/CD environments requiring clean state each run
- **`incremental`**: Development workflow with frequent updates
- **`reuse-or-clone`**: Local development when manual repo management preferred

### Testing Considerations

When writing tests for this area:
- Mock `execFileAsync` to avoid actual Git operations
- Test authentication URL building separately from Git execution
- Verify content normalization handles CRLF, LF, and missing trailing newlines
- Test page name sanitization with edge cases (special characters, empty strings, "home" variations)

## Usage Examples

### Basic Wiki Publishing

```typescript
import { GitHubWikiWriter } from './github/github-wiki-writer.js';

const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: './.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

const pages = new Map([
  ['Home', '# Home\n\nWelcome to the wiki!'],
  ['Architecture', '# Architecture\n\n## Overview\n...'],
]);

await writer.writeDocumentation(pages);
// Clones/updates wiki, writes pages, commits, and pushes
```

### Direct Repository Management

```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.git',
  localPath: './my-repo',
  token: process.env.GITHUB_TOKEN,
  branch: 'main',
  mode: 'incremental',
});

await manager.prepare();
const status = await manager.status();

if (status.clean) {
  await manager.update();
  console.log(`Updated to ${status.branch}, ${status.behind} commits behind`);
} else {
  console.warn('Uncommitted changes:', status.uncommittedChanges);
}
```

### Fresh Clone for CI

```typescript
const manager = new GitRepositoryManager({
  remoteUrl: process.env.WIKI_URL,
  localPath: './temp-wiki',
  token: process.env.CI_TOKEN,
  mode: 'fresh',      // Always start clean
  shallow: true,      // Faster in CI
});

await manager.prepare();  // Removes old clone, creates new shallow clone
await manager.commit('CI documentation update');
await manager.push();
await manager.clean();    // Cleanup after push
```

### Incremental Documentation Updates

```typescript
const writer = new GitHubWikiWriter({
  wikiRepoUrl: process.env.WIKI_URL,
  localPath: './.wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'incremental',
});

// Read existing page for incremental updates
const existingHome = await writer.readPage('Home');

// Generate updated content preserving existing sections
const updatedHome = await generateUpdatedContent(existingHome);

await writer.writeDocumentation(new Map([
  ['Home', updatedHome],
]));
```
