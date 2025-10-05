# Home

## Configuration Reference
- **Anthropic credentials**: Required unless `TEST_MODE=true`. Either `ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY` is accepted. `ANTHROPIC_BASE_URL` lets you point at a non-default endpoint.
- **Execution mode**: `LLM_PROVIDER` selects `agent-sdk`, `claude-cli`, or `codex-cli`. `TEST_MODE=true` forces the mock query pipeline implemented in `src/mock-agent-sdk.ts`.
- **Repository targeting**: `REPO_PATH` defaults to the current working directory; `REPO_URL` records the canonical GitHub repo.
- **Wiki persistence**: Provide `GITHUB_WIKI_URL` plus `GITHUB_TOKEN`/`GH_TOKEN` for authenticated pushes. Optional knobs include `GITHUB_WIKI_PATH`, `GITHUB_WIKI_BRANCH`, `GITHUB_WIKI_COMMIT_MESSAGE`, `WIKI_REPO_MODE` (`fresh`, `incremental`, `reuse-or-clone`), `WIKI_REPO_SHALLOW`, and `INCREMENTAL_DOCS`.

## Core Workflow
1. **Repository Crawl**: `RepoCrawler` builds a `FileNode` tree while skipping generated artifacts (`node_modules`, `dist`, `build`, etc.).
2. **Home Page Generation**: `WikiGenerator.generateHomePage()` renders the top-level overview using the prompt in `src/prompts/generate-home-page.md` (or `update-home-page.md` when incremental docs are enabled).
3. **Architecture Overview**: `generateArchitecturalOverview()` summarizes system slices using prompt templates in `src/prompts`.
4. **Area Extraction**: `extractArchitecturalAreas()` parses Claude's JSON response to enumerate focus areas.
5. **File Mapping**: `identifyRelevantFiles()` cross-references the repo file list to map relevant source files per area.
6. **Area Documentation**: `generateAreaDocumentation()` reads the mapped files, injects snippets into prompts, and produces dedicated wiki pages.
7. **Wiki Persistence**: When configured, `GitHubWikiWriter` in `src/wiki-storage/` clones or reuses the wiki repo, writes updated Markdown (including `_Sidebar.md`), and commits/pushes changes. Future phases will add diff-aware updates and CI review gates.

## Architecture Highlights
- `src/index.ts`: Entry point that loads configuration, initializes the query function, drives the crawl/generation pipeline, and manages incremental wiki writes.
- `src/config.ts`: Validates environment configuration, normalizes provider selection, and enforces Anthropic credential requirements.
- `src/repo-crawler.ts`: Recursively walks the target repo, emitting both hierarchical `FileNode` trees and flattened file lists.
- `src/wiki-generator.ts`: Central orchestration for prompt execution, streamed responses, incremental doc reuse, and fallback handling.
- `src/llm/query-factory.ts`: Chooses between Anthropic Agent SDK, `claude` CLI, `codex` CLI, or the mock adapter; normalizes responses.
- `src/prompts/`: Markdown prompt templates (generate/update variants) loaded via `src/prompts/prompt-loader.ts`.
- `src/wiki-storage/`: Git-aware persistence layer with `GitRepositoryManager` for clone/pull/push operations and `GitHubWikiWriter` for managing page files and sidebar ordering.

## Repository Layout
```
root/
  README.md, ARCHITECTURE.md, AGENTS.md
  .env.agent, .env                 # sample and local environment files
  src/                             # TypeScript source (ES modules, strict mode)
    config.ts
    index.ts
    repo-crawler.ts
    wiki-generator.ts
    llm/
      query-factory.ts
    prompts/
      *.md prompt templates
    wiki-storage/
      git-repository-manager.ts
      github-wiki-writer.ts
  .wiki/                           # generated wiki output (default local target)
  .wiki.ao/                        # alternate wiki workspace used by test-mode script
  dist/                            # build output (created by `npm run build`)
  test-mode.sh                     # helper script to launch in TEST_MODE
  tsconfig.json, package.json
