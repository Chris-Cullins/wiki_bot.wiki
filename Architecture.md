# Architecture

## Summary

This is a TypeScript-based automated documentation generator that crawls source repositories and uses AI agents to produce comprehensive GitHub wiki pages. The system employs a modular pipeline architecture where repository analysis, AI-powered content generation, and Git-based wiki publishing work together to maintain up-to-date architectural documentation.

## Architectural Pattern

- **Style**: Modular pipeline with separation of concerns across crawling, generation, and publishing layers
- **Key Technologies**: TypeScript, Node.js, Anthropic Agent SDK, GitHub API, Git CLI, Markdown templating

## Key Directories

- `src/`: Core application modules including configuration, logging, and orchestration entry point
- `src/github/`: Git repository management and GitHub wiki interaction layer for cloning, committing, and pushing documentation
- `src/prompts/`: AI agent prompt definitions for extracting architecture, identifying files, and generating documentation pages
- `src/templates/`: Markdown templates for home pages, architecture overviews, and individual architectural area documentation
- `backlog/`: Project planning and task tracking for feature development
- `.claude/`: Claude Code configuration for custom settings and workflow integration

## Architectural Areas

- **Repository Analysis** — Crawls the target repository file structure and extracts code artifacts, building an in-memory representation of the codebase for analysis
- **AI-Powered Generation** — Orchestrates AI agents using predefined prompts to analyze code structure, identify architectural patterns, and generate comprehensive documentation content
- **Template Management** — Provides Markdown template rendering with variable substitution for consistent documentation formatting across home pages, architecture docs, and area-specific pages
- **Git Integration** — Manages GitHub wiki repositories through Git operations including cloning, branching, committing changes, and pushing updates to remote
- **Configuration & Orchestration** — Centralizes application configuration, logging infrastructure, and the main execution pipeline that coordinates analysis and publishing workflows

## Component Interactions

- The main orchestrator (`wiki-generator.ts`) coordinates the entire pipeline, invoking the repository crawler, AI agents, and Git manager in sequence
- `repo-crawler.ts` scans the target repository and builds a file tree, passing this structure to the query factory for AI processing
- `query-factory.ts` selects and loads appropriate prompts from `src/prompts/`, sending them to AI agents for analysis and content generation
- `template-renderer.ts` merges AI-generated content with Markdown templates from `src/templates/` to produce final documentation pages
- `git-repository-manager.ts` handles all Git operations, while `github-wiki-writer.ts` writes generated pages to the wiki repository clone
- Configuration flows from `config.ts` to all components, providing repository paths, GitHub credentials, and operational parameters

## Data Flow

- **Source Repository** → `repo-crawler.ts` reads file structure → **File Tree** → `query-factory.ts` constructs prompts with file context → **AI Agent** analyzes and generates content → **Markdown Content** → `template-renderer.ts` applies templates → **Rendered Pages** → `github-wiki-writer.ts` writes to wiki clone → `git-repository-manager.ts` commits and pushes → **GitHub Wiki**
- External dependencies include the Anthropic API for AI agent execution and GitHub's Git hosting for wiki storage
- The system maintains a local clone of the wiki repository as a working directory, performing all Git operations locally before pushing to the remote

## Diagram

## Diagram

```mermaid
graph TD
    Repo[Target Repository] --> Crawler[repo-crawler.ts]
    Crawler --> QueryFactory[query-factory.ts]
    QueryFactory --> Prompts[prompts/]
    QueryFactory --> Agent[AI Agent SDK]
    Agent --> Templates[template-renderer.ts]
    TemplateFiles[templates/] --> Templates
    Templates --> Writer[github-wiki-writer.ts]
    Writer --> GitMgr[git-repository-manager.ts]
    GitMgr --> Wiki[GitHub Wiki]
    Config[config.ts] --> Orchestrator[wiki-generator.ts]
    Orchestrator --> Crawler
    Orchestrator --> Writer
    Orchestrator --> GitMgr
```
