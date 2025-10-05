# Architecture

## Summary

This is a CLI-based documentation generator that analyzes TypeScript/JavaScript repositories and automatically produces GitHub wiki pages describing architectural patterns, key areas, and component relationships. It follows a layered architecture with distinct concerns for repository analysis, LLM-based documentation generation, and wiki publishing.

## Architectural Pattern

- **Style**: Layered pipeline architecture with separation between data gathering, LLM orchestration, and output generation
- **Key Technologies**: TypeScript, Node.js, Anthropic Agent SDK, Git/GitHub APIs, Markdown/Mermaid

## Key Directories

- `src/`: Core application logic including entry points and orchestration
- `src/prompts/`: LLM prompt templates for extracting architecture, generating documentation, and updating wiki pages
- `src/github/`: Git repository management and GitHub wiki publishing utilities
- `backlog/`: Project planning and task tracking documentation
- Root configuration files: TypeScript config, package management, and architecture/design documentation

## Architectural Areas

- **Repository Analysis** — Crawls local repositories to discover file structures, respects `.gitignore`, and provides file metadata for architectural analysis
- **LLM Orchestration** — Loads prompts, constructs queries for Claude Agent SDK, and coordinates multi-step documentation generation workflows
- **Documentation Generation** — Transforms repository analysis into structured wiki content including architectural overviews, area-specific pages, and navigation
- **GitHub Integration** — Manages Git operations and publishes generated Markdown content to GitHub wiki repositories
- **Configuration & Utilities** — Provides logging, configuration management, and reusable helper functions for prompt loading and query construction

## Component Interactions

- The wiki generator orchestrates the entire pipeline, delegating to specialized modules for each phase
- The repository crawler provides file system analysis to the prompt-based query factory
- The query factory combines prompts with repository data and invokes the Anthropic Agent SDK (or mock for testing)
- Generated Markdown flows from LLM responses through the wiki writer to the GitHub repository
- Configuration and logging utilities provide cross-cutting concerns across all layers

## Data Flow

- Local repository file system → `repo-crawler.ts` → file tree and metadata
- File metadata + prompt templates → `query-factory.ts` → LLM queries
- Anthropic Agent SDK → structured documentation responses
- Documentation Markdown → `github-wiki-writer.ts` → committed wiki pages
- External dependencies: Anthropic API for LLM inference, GitHub for wiki storage

## Diagram

## Diagram

```mermaid
graph TD
    CLI[index.ts Entry Point] --> WG[wiki-generator.ts]
    WG --> RC[repo-crawler.ts]
    WG --> QF[query-factory.ts]
    QF --> PL[prompt-loader.ts]
    QF --> SDK[Anthropic Agent SDK]
    WG --> GW[github-wiki-writer.ts]
    GW --> GR[git-repository-manager.ts]
    RC --> FS[File System]
    GR --> GH[GitHub Wiki Repo]
    SDK --> API[Anthropic API]
```
