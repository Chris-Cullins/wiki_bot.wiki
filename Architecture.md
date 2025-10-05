# Architecture
## Summary
The project is a modular TypeScript/Node.js pipeline that crawls a codebase, assembles prompt context, and delegates documentation generation to an LLM. It focuses on transforming repository structure and file content into curated GitHub wiki pages while keeping the orchestration extensible for future CI-driven updates.

## Architectural Pattern
- **Style**: Layered pipeline with modular services and externalized adapters
- **Key Technologies**: Node.js ES modules, TypeScript, Anthropic Claude Agent SDK, optional `claude`/`codex` CLIs, Git for wiki persistence

## Key Directories
- `src/`: Orchestrates configuration, crawling, prompt execution, and documentation flow via modules such as `src/index.ts:13` and shared services like `src/query-factory.ts:15`.
- `src/github/`: Handles wiki persistence through git-aware writers and repository lifecycle management (`src/github/github-wiki-writer.ts:28`, `src/github/git-repository-manager.ts:23`).
- `src/prompts/`: Stores markdown prompt templates loaded and parameterized by the prompt loader (`src/prompt-loader.ts:11`).
- `backlog/`: Captures roadmap items and TODOs that guide upcoming architectural capabilities (`backlog/TODO.md:1`).

## Architectural Areas
- **Pipeline Orchestration** — Coordinates configuration, repository crawling, LLM calls, and optional wiki persistence to drive end-to-end documentation runs (`src/index.ts:13`).
- **Repository Discovery** — Builds an ignore-aware file tree and flattened path list to contextualize downstream prompts (`src/repo-crawler.ts:18`).
- **Prompt & LLM Execution** — Loads templates, injects repo context, normalizes responses, and abstracts provider differences when querying Claude or CLI adapters (`src/wiki-generator.ts:21`, `src/query-factory.ts:15`).
- **Documentation Persistence** — Writes generated pages and navigation to a GitHub wiki repository with git lifecycle safeguards (`src/github/github-wiki-writer.ts:48`).
- **Configuration & Observability** — Centralizes environment-driven settings and lightweight debug logging that govern runtime behavior (`src/config.ts:41`, `src/logging.ts:1`).

## Component Interactions
- The main entrypoint loads configuration, resolves the target repo, and wires the crawler, wiki generator, and optional wiki writer (`src/index.ts:17`).
- RepoCrawler returns a hierarchical FileNode tree that the generator reuses for both architectural summaries and area-focused prompts (`src/index.ts:54`, `src/wiki-generator.ts:214`).
- WikiGenerator wraps prompt loading, provider-specific query execution, and response normalization before updating the shared documentation map (`src/wiki-generator.ts:29`, `src/wiki-generator.ts:117`).
- When configured, the GitHubWikiWriter stages generated markdown, manages sidebar navigation, and pushes commits via the repository manager (`src/github/github-wiki-writer.ts:51`, `src/github/git-repository-manager.ts:134`).

## Data Flow
- Target repository → `RepoCrawler` builds ignore-aware file tree → feeds structure summaries into prompt templates (`src/repo-crawler.ts:36`).
- File tree and selected file contents → `WikiGenerator` crafts prompts → LLM provider returns markdown → generator normalizes and stores pages (`src/wiki-generator.ts:214`).
- Generated documentation set → optional `GitHubWikiWriter` persists markdown to a Git-backed wiki, staging and pushing changes upstream (`src/github/github-wiki-writer.ts:103`).
- External dependencies include Anthropic APIs or local CLI binaries for generation and GitHub wiki remotes for storage.

## Diagram

## Diagram

```mermaid
graph TD
    IDX[Orchestrator] --> RC[Crawler]
    IDX --> WG[Generator]
    RC --> WG
    WG --> LLM[LLM Provider]
    WG --> GW[GitHub Wiki]
```
