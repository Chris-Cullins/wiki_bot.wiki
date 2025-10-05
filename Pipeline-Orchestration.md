# Pipeline Orchestration

## Overview
The pipeline orchestration layer coordinates the end-to-end wiki generation workflow: loading configuration, crawling a target repository, producing structured documentation with Claude, and optionally pushing updates to a GitHub wiki. It bridges core services—configuration management, repository introspection, prompt execution, and persistence—so a single `npm start` run can generate or refresh the entire wiki.

## Key Components
- `src/index.ts` — Main orchestrator that sequences crawling, generation, and persistence steps.
- `src/config.ts` — Normalizes environment-driven configuration (LLM provider, repo paths, wiki settings).
- `src/repo-crawler.ts` — Builds a hierarchical view of repository files while respecting ignore rules.
- `src/wiki-generator.ts` — Converts repo structure and file contents into Claude prompts and merges streamed responses.
- `src/query-factory.ts` — Creates the LLM query function based on provider selection and debug settings.
- `src/github/git-repository-manager.ts` — Wraps git operations (clone, update, commit, push) for wiki repositories.
- `src/github/github-wiki-writer.ts` — Writes generated pages, maintains the sidebar, and pushes commits.

## How It Works
1. **Initialization (`src/index.ts`)**
   - Load environment configuration via `loadConfig()`.
   - Resolve the repository path and instantiate a `DebugLogger`.
   - Create a provider-aware query function with `createQueryFunction()`.
   - Normalize Anthropic credentials in-process when using the Agent SDK.

2. **Repository Crawl**
   - `RepoCrawler.crawl()` recursively inspects the repo, skipping ignored directories (e.g., `.git`, `node_modules`, `.wiki/`).
   - `getFilePaths()` flattens the crawl tree for later mapping.

3. **Wiki Generation**
   - Instantiate `WikiGenerator` with the query function and config.
   - Generate and collect documents in order:
     - Home page (`generateHomePage`)
     - Architecture overview (`generateArchitecturalOverview`)
     - Extract architectural areas (`extractArchitecturalAreas`)
     - For each area, find relevant files and draft dedicated pages.
   - Incremental mode reuses existing wiki content when available; otherwise the generator starts fresh.

4. **Persistence (Optional)**
   - If wiki settings are configured, `GitHubWikiWriter.writeDocumentation()` prepares a local wiki clone via `GitRepositoryManager`.
   - Pages that actually change are rewritten; `_Sidebar.md` is rebuilt to reflect page ordering.
   - Stage, commit, and push changes with the configured message and branch.

5. **Test Mode**
   - When `TEST_MODE=true`, the mock Agent SDK returns deterministic content, avoiding real API calls while exercising the pipeline.

## Important Functions and Classes
- `loadConfig()` (`src/config.ts`) — Enforces provider-specific requirements (e.g., Anthropic key when using `agent-sdk`), parses repo and wiki overrides, and exposes feature flags like `incrementalDocs`.
- `RepoCrawler.crawl()` & `buildIgnoreFilter()` (`src/repo-crawler.ts`) — Construct an ignore-aware file tree; respects `.gitignore` plus built-in exclusions for generated content.
- `WikiGenerator.generateHomePage()` / `generateArchitecturalOverview()` / `generateAreaDocumentation()` (`src/wiki-generator.ts`) — Load prompt templates, stream LLM responses, normalize headings, and enforce consistent section scaffolding (e.g., architecture diagrams defaulting to Mermaid).
- `WikiGenerator.identifyRelevantFiles()` — Cross-checks LLM-suggested files against the known repo list to prevent nonexistent paths from leaking into documentation.
- `createQueryFunction()` (`src/query-factory.ts`) — Selects between Agent SDK, Claude CLI, and Codex CLI; wraps CLI calls with logging, error handling, and streamed output parsing.
- `GitRepositoryManager.prepare()` (`src/github/git-repository-manager.ts`) — Implements `fresh`, `incremental`, and `reuse-or-clone` workflows for wiki repositories, including safety checks for uncommitted changes.
- `GitHubWikiWriter.writeDocumentation()` (`src/github/github-wiki-writer.ts`) — Writes page files, regenerates the sidebar, and triggers commit/push only when content changes.

## Developer Notes
- **Credential injection:** When using `agent-sdk`, the orchestrator mirrors the resolved API key into both `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` to satisfy SDK expectations.
- **Incremental docs:** Enable `INCREMENTAL_DOCS=true` and provide wiki credentials to preserve and refine existing pages; the writer fetches current content before drafting updates.
- **Repo hygiene:** `GitRepositoryManager.update()` aborts if the wiki clone has uncommitted changes—resolve them before re-running to avoid hard resets failing.
- **Prompt evolution:** Prompts live in `src/prompts/`; adjust templates there without touching orchestration code. Ensure new templates maintain required placeholders.
- **CLI providers:** For `claude-cli` or `codex-cli`, binaries must be installed and on `PATH`; errors bubble up from `query-factory` if the command is missing or exits non-zero.
- **Test harness:** Use `TEST_MODE=true` for integration tests that exercise orchestration without incurring API costs; mock responses still trigger downstream logic.

## Usage Examples
- **Basic run against current repository**
  ```bash
  ANTHROPIC_AUTH_TOKEN=... npm start
  ```
- **Document a different repo with incremental wiki updates**
  ```bash
  export REPO_PATH=/path/to/project
  export REPO_URL=https://github.com/org/project
  export GITHUB_WIKI_URL=https://github.com/org/project.wiki.git
  export GITHUB_TOKEN=ghp_...
  export INCREMENTAL_DOCS=true
  npm start
  ```
- **Test mode local verification**
  ```bash
  TEST_MODE=true DEBUG=true npm run dev
  ```
  This run exercises the entire pipeline using mock Claude responses, printing debug logs without modifying remote wikis.
