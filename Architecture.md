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
┌──────────────────────┐
│ Query Factory & LLM  │
│ Adapters             │
│ (`src/llm/*`)        │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Repository Crawler   │
│ (`src/repo-crawler.ts`)│
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Wiki Generator       │
│ (`src/wiki-generator.ts`)│
└──────┬─────┬────────┘
       ▼     ▼
┌──────────┐ ┌─────────────────┐
│ Prompts  │ │ Wiki Storage     │
│ (`src/prompts/*`)│ (`src/wiki-storage/*`)│
└──────────┘ └─────────────────┘

## Execution Flow
1. The CLI (`src/index.ts`) loads environment-backed configuration, wires the LLM query function, and selects the target repository (local path or `REPO_PATH`).
2. `RepoCrawler` walks the repository, emits a hierarchical `FileNode` tree plus a flat file list used throughout documentation generation.
3. `WikiGenerator` coordinates page creation: home page, architecture overview, architectural areas, relevant files per area, and area-specific pages. It injects the repository structure and source snippets into templated prompts.
4. All LLM interactions route through `createQueryFunction`, which chooses the Anthropic Agent SDK, Claude CLI, Codex CLI, or an in-process mock depending on configuration.
5. Generated pages accumulate in an in-memory `Map`; when GitHub wiki settings are present, `GitHubWikiWriter` stages, commits, and pushes updates via `GitRepositoryManager`.

## Core Components

### CLI Entry Point (`src/index.ts`)
- Boots the process, displays telemetry, and normalizes environment credentials for the chosen LLM provider.
- Orchestrates the end-to-end pipeline, including optional incremental reads of existing wiki pages through `GitHubWikiWriter.readPage`.
- Sanitizes wiki page names and triggers persistence checkpoints after each major stage.

### Configuration Manager (`src/config.ts`)
- Consolidates environment variables into a strongly typed `Config`, enforcing required Anthropic credentials unless `LLM_PROVIDER=codex-cli` or `TEST_MODE=true`.
- Supports repository mode selection (`WIKI_REPO_MODE`), shallow clones, incremental documentation mode, and custom commit messages.

### Query Factory & LLM Adapters (`src/llm/query-factory.ts`, `src/mock-agent-sdk.ts`)
- Returns a query generator compatible with the rest of the pipeline: direct SDK streaming, CLI wrappers (spawning `claude` or `codex`), or a deterministic mock.
- Normalizes streamed output from multiple sources, translating CLI JSON emissions into plain text for downstream parsing.

### Repository Crawler (`src/repo-crawler.ts`)
- Produces both hierarchical and flat representations while skipping generated directories (`node_modules`, `dist`, etc.).
- Supplies the structural context used by prompt templates and file relevance queries.

### Prompt Loader & Templates (`src/prompts/prompt-loader.ts`, `src/prompts/*.md`)
- Loads Markdown prompt templates at runtime, injecting variables such as repository structure, existing docs, or concatenated file contents.
- Maintains paired “generate” and “update” prompts to support incremental refinement when existing documentation is available.

### Wiki Generator (`src/wiki-generator.ts`)
- Central coordinator that issues prompts, collects streamed responses, strips code fences, and falls back gracefully when responses are empty.
- Pipeline stages:
  - `generateHomePage`
  - `generateArchitecturalOverview`
  - `extractArchitecturalAreas` (JSON parsing of LLM output)
  - `identifyRelevantFiles` (LLM-assisted file selection validated against known paths)
  - `generateAreaDocumentation` (injects file contents)
- Handles test mode messaging, incremental doc updates, and future extension hooks (`updateDocumentationFromDiff`, `reviewDocumentation`).

### Storage Layer (`src/wiki-storage/`)
- `GitRepositoryManager` encapsulates cloning, reuse, updates, staging, commits, and pushes with credential-aware URL handling.
- `GitHubWikiWriter` maps logical pages to filenames, writes updated Markdown, maintains the wiki sidebar, and invokes git operations only when changes are detected.

## Cross-Cutting Concerns
- **Incremental Documentation:** Optional mode reads existing wiki content, switches to “update” prompts, and preserves prior authoring where possible.
- **Test Mode & Safety Nets:** `TEST_MODE=true` swaps in `createMockQuery`, enabling dry runs without external API calls; all file path selections are validated against the crawler’s results.
- **Content Normalization:** `WikiGenerator` cleans streamed responses, while `GitHubWikiWriter` enforces trailing newlines and canonical line endings to avoid noisy commits.
- **Environment & Credential Management:** The entry point ensures Anthropic credentials are available to Agent SDK and CLI providers, supporting overrides like `ANTHROPIC_BASE_URL`.

## Extension Points
- **Documentation Diffing:** `WikiGenerator.updateDocumentationFromDiff` is reserved for future Phase 3 CI-driven updates.
- **Review Gates:** `reviewDocumentation` will evolve into automated documentation quality checks.
- **Repository Persistence Modes:** `GitRepositoryManager` already supports “fresh,” “incremental,” and “reuse-or-clone,” enabling future automation around scheduled wiki refreshes.
