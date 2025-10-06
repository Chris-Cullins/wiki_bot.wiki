# Architecture

## Summary

This is a documentation automation system that analyzes TypeScript repositories and generates structured GitHub wiki content. The architecture follows a pipeline pattern with distinct stages: repository crawling, LLM-based analysis, and wiki publication. The system uses prompt templates to guide AI agents in extracting architectural patterns and producing consistent Markdown documentation.

## Architectural Pattern

- **Style**: Pipeline architecture with modular, single-responsibility components
- **Key Technologies**: TypeScript, Node.js, GitHub API, LLM integration (Claude Agent SDK), Markdown templating
- **Runtime**: Command-line interface with configuration-driven execution

## Key Directories

- `src/`: Core application logic including crawling, analysis orchestration, and wiki generation
- `src/github/`: GitHub integration layer for repository management and wiki publishing
- `src/prompts/`: LLM prompt templates defining analysis and documentation generation strategies
- `src/templates/`: Markdown templates for wiki pages including architecture, area, and home page layouts
- `backlog/`: Project planning and task tracking documentation
- `.claude/`: Claude-specific configuration for agent behavior and settings

## Architectural Areas

- **Repository Analysis** — Crawls source repositories to build a file tree and extract structural information, respecting .gitignore patterns
- **LLM Orchestration** — Manages prompt loading, template rendering, and query construction to drive AI-based documentation generation
- **Wiki Generation** — Coordinates the creation and updating of wiki pages by combining repository data with LLM analysis results
- **GitHub Integration** — Handles Git operations, repository cloning, and wiki content publishing through the GitHub API
- **Configuration & Logging** — Provides centralized configuration management and structured logging for observability

## Component Interactions

- `wiki-generator.ts` orchestrates the overall pipeline, coordinating between crawling, analysis, and publication stages
- `repo-crawler.ts` scans the target repository and provides file structure data to downstream components
- `prompt-loader.ts` and `template-renderer.ts` work together to prepare LLM queries using template substitution
- `query-factory.ts` constructs structured queries that combine prompts with repository context for LLM consumption
- `github-wiki-writer.ts` and `git-repository-manager.ts` collaborate to clone wiki repositories and commit generated documentation
- `index.ts` serves as the CLI entry point, parsing arguments and initializing the generation workflow

## Data Flow

- **Input**: Target repository path → `repo-crawler.ts` scans filesystem → file tree structure
- **Analysis**: File tree + prompt templates → `query-factory.ts` → LLM agent → architectural insights (JSON/Markdown)
- **Generation**: LLM outputs + Markdown templates → `template-renderer.ts` → formatted wiki pages
- **Publication**: Generated pages → `github-wiki-writer.ts` → Git operations → GitHub Wiki repository
- **External Services**: GitHub API for wiki repository management, LLM service (Claude) for content generation

## Diagram

## Diagram

```mermaid
graph TD
    CLI[index.ts CLI] --> WG[wiki-generator.ts]
    WG --> RC[repo-crawler.ts]
    RC --> QF[query-factory.ts]
    QF --> PL[prompt-loader.ts]
    QF --> LLM[LLM Agent]
    LLM --> TR[template-renderer.ts]
    TR --> GWW[github-wiki-writer.ts]
    GWW --> GRM[git-repository-manager.ts]
    GRM --> GH[GitHub Wiki Repo]
    CONFIG[config.ts] --> WG
    CONFIG --> GWW
```
