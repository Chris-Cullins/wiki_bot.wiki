# Architecture

## Summary

The Wiki Bot is a modular AI-powered documentation generator built with TypeScript that uses a multi-phase workflow to analyze codebases and produce structured GitHub wiki documentation. The system leverages the Anthropic Claude Agent SDK (or alternative CLI providers) to generate documentation through prompt-driven analysis of repository structure and file contents.

## Architectural Pattern

- **Style**: Layered pipeline architecture with pluggable LLM providers and template-driven generation
- **Key Technologies**: TypeScript (ES Modules), Node.js, Anthropic Claude Agent SDK, git CLI (for wiki persistence), dotenv (configuration)

## Key Directories

- `src/`: Core application logic including orchestration, documentation generation, and repository analysis
- `src/prompts/`: Markdown template files containing AI prompts for different documentation generation phases (home page, architecture, area-specific docs)
- `src/github/`: Git repository management and GitHub wiki integration layer for persisting generated documentation
- `backlog/`: Project planning and task tracking documents
- `dist/`: Build artifacts created by TypeScript compilation and asset copying

## Architectural Areas

- **Orchestration & Entry Point** — Main application flow coordinating repository crawling, multi-phase documentation generation, and optional wiki persistence (src/index.ts:13)
- **Documentation Generation** — Core AI-powered wiki generation using Claude to analyze code structure, extract architectural areas, and produce polished Markdown pages (src/wiki-generator.ts:18)
- **Repository Crawling** — Filesystem scanner that builds hierarchical file trees while respecting .gitignore rules and default exclusions (src/repo-crawler.ts:18)
- **Prompt Management** — Template loading system that injects runtime variables into Markdown prompt files for flexible AI interactions (src/prompt-loader.ts:8)
- **LLM Provider Abstraction** — Pluggable query execution supporting Anthropic Agent SDK, Claude CLI, and Codex CLI backends (src/query-factory.ts:8)
- **GitHub Wiki Integration** — Git-based wiki repository management including cloning, page writing, sidebar generation, and automated commits/pushes (src/github/github-wiki-writer.ts:28, src/github/git-repository-manager.ts)
- **Configuration & Logging** — Environment-based configuration loading and debug logging utilities (src/config.ts:8, src/logging.ts)

## Component Interactions

- The entry point (`index.ts`) loads configuration, selects an LLM provider via `query-factory`, and instantiates `RepoCrawler` and `WikiGenerator`
- `RepoCrawler` traverses the filesystem to build a `FileNode` tree, which is passed to `WikiGenerator` for analysis
- `WikiGenerator` uses `prompt-loader` to load templated prompts, injects variables, and executes queries through the configured LLM provider
- Generated documentation flows through a multi-phase pipeline: Home → Architecture Overview → Area Extraction → Per-Area Documentation
- Optional `GitHubWikiWriter` receives documentation pages and persists them to a git-backed wiki repository via `GitRepositoryManager`
- Debug logging is threaded throughout components to trace prompt execution and file operations when enabled

## Data Flow

- Configuration (`.env`) → `config.ts` → runtime configuration object distributed to components
- Local repository filesystem → `RepoCrawler` → `FileNode` hierarchical tree
- `FileNode` tree + prompt templates → `WikiGenerator` → LLM provider (Agent SDK or CLI wrapper) → streamed Markdown responses
- LLM responses → post-processing (fence stripping, heading normalization, architecture outline enforcement) → structured wiki pages
- Wiki pages (in-memory Map) → `GitHubWikiWriter` → local git clone → commit/push → remote GitHub wiki repository

## Diagram

## Diagram

```mermaid
graph TD
    Entry[index.ts Entry Point] --> Config[config.ts]
    Entry --> Crawler[RepoCrawler]
    Entry --> QueryFactory[query-factory.ts]
    Entry --> WikiGen[WikiGenerator]
    
    Crawler --> FileTree[FileNode Tree]
    QueryFactory --> Provider{LLM Provider}
    Provider --> AgentSDK[Anthropic Agent SDK]
    Provider --> ClaudeCLI[Claude CLI]
    Provider --> CodexCLI[Codex CLI]
    
    FileTree --> WikiGen
    Provider --> WikiGen
    PromptLoader[prompt-loader.ts] --> WikiGen
    
    WikiGen --> Docs[Documentation Pages]
    Docs --> WikiWriter[GitHubWikiWriter]
    WikiWriter --> GitManager[GitRepositoryManager]
    GitManager --> Remote[GitHub Wiki Repo]
```
