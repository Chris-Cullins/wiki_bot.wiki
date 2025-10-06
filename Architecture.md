# Architecture

## Summary

This application is a **documentation automation tool** that analyzes software repositories and automatically generates comprehensive GitHub wiki pages. It uses an agent-based architecture with LLM-powered analysis to extract architectural patterns, identify code areas, and produce structured technical documentation with minimal manual intervention.

## Architectural Pattern

- **Style**: Modular pipeline with orchestration layer
- **Key Technologies**: TypeScript, Node.js, Anthropic Agent SDK, GitHub API, Mustache templating

## Key Directories

- `src/`: Core application logic including orchestration, crawling, and generation modules
- `src/github/`: Git and GitHub wiki integration layer for repository access and wiki publishing
- `src/prompts/`: LLM prompts defining documentation generation and analysis workflows
- `src/templates/`: Mustache templates providing structure for generated wiki pages
- `backlog/`: Project planning and task tracking
- `.claude/`: Claude Code configuration for AI-assisted development

## Architectural Areas

- **Repository Analysis** — Crawls source repositories to extract file structures, code patterns, and architectural characteristics using filesystem traversal and pattern matching
- **LLM-Powered Documentation Generation** — Coordinates multiple specialized prompts to analyze code, identify architectural areas, and generate contextual prose for wiki pages
- **GitHub Wiki Integration** — Manages git operations for wiki repositories, handles file I/O, and ensures proper synchronization with remote GitHub wikis
- **Template Rendering** — Transforms structured data into Markdown using Mustache templates, supporting both initial generation and incremental updates
- **Configuration & Logging** — Provides centralized configuration management and structured logging for monitoring generation workflows

## Component Interactions

- The `wiki-generator.ts` orchestrator coordinates the entire documentation pipeline from repository analysis through wiki publication
- `repo-crawler.ts` scans the target repository structure and feeds file metadata to the prompt system
- `prompt-loader.ts` and `query-factory.ts` prepare LLM queries by loading prompts and injecting repository context
- `template-renderer.ts` consumes LLM responses and applies Mustache templates to produce final Markdown
- `github-wiki-writer.ts` and `git-repository-manager.ts` handle persistence, committing generated pages to the wiki repository
- Configuration flows from `config.ts` to all subsystems, while `logging.ts` captures execution traces

## Data Flow

- **Input**: Target repository path and configuration parameters from CLI or programmatic invocation
- **Crawling**: File system traversal produces directory trees and file listings
- **Analysis**: Repository metadata + prompts → LLM agent → architectural insights (JSON/structured text)
- **Rendering**: Structured data + Mustache templates → Markdown pages
- **Publishing**: Rendered Markdown → Git operations → GitHub wiki repository
- **External Services**: Anthropic API for LLM inference, GitHub API for wiki access

## Diagram

## Diagram

```mermaid
graph TD
    CLI[CLI Entry Point] --> WG[Wiki Generator]
    WG --> RC[Repo Crawler]
    WG --> PL[Prompt Loader]
    RC --> QF[Query Factory]
    PL --> QF
    QF --> LLM[LLM Agent SDK]
    LLM --> TR[Template Renderer]
    TR --> GW[GitHub Wiki Writer]
    GW --> GRM[Git Repository Manager]
    GRM --> WIKI[GitHub Wiki Repo]
    CFG[Config] --> WG
    CFG --> GW
    LOG[Logging] --> WG
    LOG --> GW
```
