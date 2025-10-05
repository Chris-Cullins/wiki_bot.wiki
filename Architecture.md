# Architecture

## System Topology
┌──────────────────────┐
│ CLI Entry Point      │
│ (`src/index.ts`)     │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Configuration Manager│
│ (`src/config.ts`)    │
└──────────┬───────────┘
           ▼
┌─────────────────────────────────────────────┐
│ Query Factory & LLM Adapters                │
│ (`src/llm/query-factory.ts`)                │
│  └─ Agent SDK / Claude CLI / Codex CLI /    │
│     Mock Query (`src/mock-agent-sdk.ts`)    │
└──────────┬──────────────────────────────────┘
           ▼
┌──────────────────────┐
│ Repository Crawler   │
│ (`src/repo-crawler.ts`)│
└──────────┬───────────┘
           ▼
┌──────────────────────────────────────────────┐
│ Wiki Generator (`src/wiki-generator.ts`)     │
│  ├─ Prompt Loader & Templates                │
│  │   (`src/prompts/prompt-loader.ts`,        │
│  │    `src/prompts/*.md`)                    │
│  └─ Wiki Storage                             │
│      (`src/wiki-storage/github-wiki-writer.ts`│
│       + `src/wiki-storage/git-repository-manager.ts`)│
└──────────────────────────────────────────────┘

## Execution Flow
1. The CLI in `src/index.ts` loads configuration, prepares Anthropic credentials for the selected provider, and resolves the repository path plus optional GitHub wiki destination.
2. `RepoCrawler` scans the repository, building a hierarchical `FileNode` tree and a flat file list while skipping generated directories such as `node_modules`, `dist`, and `.git`.
3. `WikiGenerator` coordinates documentation: generate the home page, architectural overview, extract architectural areas, map relevant files, and produce per-area documentation. Each stage reuses the accumulated `Map<string, string>` of pages.
4. `createQueryFunction` selects the LLM transport. It returns Agent SDK streaming by default, or wraps CLI commands (`claude -p`, `codex exec --json -`) and the deterministic mock when `TEST_MODE=true`.
5. After each major stage, the CLI invokes `GitHubWikiWriter.writeDocumentation` (if configured) to persist new content. `GitHubWikiWriter` updates pages, rewrites `_Sidebar.md`, and delegates staging/commits/pushes to `GitRepositoryManager`.

## Core Components

### CLI Entry Point (`src/index.ts`)
- Logs telemetry, loads configuration, and normalizes Anthropic env vars for non-CLI providers.
- Creates and reuses a sanitized page-name helper so wiki pages stay stable.
- Manages incremental mode by loading existing pages through `GitHubWikiWriter.readPage` before issuing prompts.
- Calls the generator stages sequentially, persists changes after each stage, and prints a summary of generated pages.

### Configuration Manager (`src/config.ts`)
- Consolidates environment variables into a strongly typed `Config`.
- Enforces Anthropic credentials unless `LLM_PROVIDER=codex-cli` or `TEST_MODE=true`, and surfaces all wiki persistence options (`WIKI_REPO_MODE`, custom commit message, shallow clone).
- Supports repository path overrides (`REPO_PATH`) and custom Anthropic base URLs.

### Query Factory & LLM Adapters (`src/llm/query-factory.ts`, `src/mock-agent-sdk.ts`)
- Returns a query function compatible with Agent SDK streaming semantics.
- Wraps CLI providers using `child_process.spawn`, handling stdout aggregation, non-zero exits, and missing binaries (`ENOENT`) with clear error messages.
- Converts Codex CLI JSON lines into plain text, guaranteeing downstream consumers always receive Markdown.
- Supplies a deterministic mock (`createMockQuery`) that pattern-matches prompts to canned responses for fast dry runs.

### Repository Crawler (`src/repo-crawler.ts`)
- Produces a recursive `FileNode` structure with `name`, `path`, `type`, and optional `children`.
- Maintains a deduplicated flat file list used to validate LLM-selected files, reducing erroneous wiki references.
- Ignores common build artifacts and caches to keep prompts focused on source materials.

### Prompt Loader & Templates (`src/prompts/prompt-loader.ts`, `src/prompts/*.md`)
- Loads Markdown templates at runtime, replaces `{{variable}}` placeholders, and keeps prompt wording version-controlled.
- Ships paired “generate” and “update” templates for home, architecture, and area pages to support incremental revisions.
- Injects repository structure text, existing documentation, and concatenated file snippets into prompts.

### Wiki Generator (`src/wiki-generator.ts`)
- Wraps the query function with the `claude_code` system preset and streams Agent SDK events into plain text.
- Normalizes responses by stripping code fences, removing leading commentary, and enforcing top-level headings.
- Validates LLM file selections against the known repo list, logging warnings when suggestions are invalid or duplicated.
- Reads relevant file contents, prepends `--- file ---` delimiters, and feeds the snippets back to the LLM for area documentation.
- Provides placeholders for diff-driven updates and documentation reviews.

### Storage Layer (`src/wiki-storage/`)
- `GitHubWikiWriter` prepares or clones the wiki repository once, rewrites markdown only when content changes, and ensures trailing newlines plus normalized line endings.
- Automatically maintains `_Sidebar.md`, ordering `Home`, `Architecture`, then remaining pages alphabetically.
- `GitRepositoryManager` supports `fresh`, `incremental`, and `reuse-or-clone` modes, enforces clean working trees before updates, and redacts sensitive URLs in error traces.

## Data Contracts & Internal Formats
- **FileNode**: `{ name, path, type, children? }` representing directories and files relative to the crawl root.
- **Documentation Cache**: `Map<string, string>` keyed by sanitized page names; reused across stages and passed to the storage layer.
- **Prompt Inputs**: Repository tree formatted as an indented string, newline-delimited file lists, and concatenated file excerpts separated by `--- path ---`.

## LLM Interaction & Streaming
- Responses are harvested from Agent SDK `content_block_delta` events, full assistant messages, or mock outputs; the collector prefers streamed text, then static assistant content, then mock fallbacks.
- `stripFenceWrappers` safely unwraps Markdown fences and removes accidental language identifiers to keep headings intact.
- `ensureHeading` guarantees the primary heading matches the expected page title, upgrading misplaced headings to avoid nested duplicates.

## Operational Modes & Safety Nets
- **Incremental Docs**: When `INCREMENTAL_DOCS=true`, existing wiki pages seed “update” prompts to preserve authored content.
- **Test Mode**: `TEST_MODE=true` swaps in the mock query and dummy API key, enabling end-to-end dry runs without external calls.
- **Credential Bridging**: Non-CLI providers propagate the configured API key and optional base URL to `process.env` so downstream SDKs work without manual exports.
- **Repository Hygiene**: Wiki persistence refuses to overwrite local changes silently; warnings highlight uncommitted files before writing.

## Cross-Cutting Concerns
- **Incremental Documentation**: Existing wiki content flows into update prompts, helping the LLM diff-and-merge instead of overwriting blindly.
- **Test Mode & Safety Nets**: Mock responses keep pipeline logic verifiable without Anthropic access.
- **Content Normalization**: `WikiGenerator` trims fenced output and `GitHubWikiWriter` enforces LF endings and trailing newlines to avoid noisy commits.
- **Environment & Credential Management**: The entry point harmonizes Anthropic credentials for SDKs and CLIs while supporting overrides like `ANTHROPIC_BASE_URL`.

## Extension Points
- **Documentation Diffing**: `WikiGenerator.updateDocumentationFromDiff` will reconcile wiki pages with git diffs in a future CI phase.
- **Review Gates**: `reviewDocumentation` is reserved for automated documentation quality checks.
- **Repository Persistence Modes**: `GitRepositoryManager` already exposes cloning strategies to support scheduled wiki refreshes or multi-repo orchestration.
