# Architecture

## Summary

This is an automated GitHub wiki documentation generator that analyzes TypeScript repositories and produces comprehensive architectural documentation using AI-powered analysis. The system crawls repository structures, identifies architectural patterns, and generates or updates wiki pages through a multi-stage AI workflow orchestrated by an LLM agent framework.

## Architectural Pattern

- **Style**: Pipeline-based automation with AI-driven document generation
- **Key Technologies**: Node.js, TypeScript, Anthropic Claude API, Git worktrees, GitHub wiki integration, Markdown templating

## Key Directories

- `src/`: Core application logic including repository analysis, wiki generation orchestration, and AI prompt management
- `src/github/`: Git worktree management and GitHub wiki writer implementations for version-controlled documentation
- `src/prompts/`: LLM prompt templates defining the multi-stage documentation generation workflow
- `.wiki/` and `.wiki.ao/`: Output directories for generated wiki content and architectural overview pages
- `backlog/`: Project planning and task tracking documents
- Root configuration: Environment setup, package manifests, and TypeScript compilation settings

## Architectural Areas

- **Repository Analysis** — Crawls and indexes repository file structures, identifying architectural patterns and component boundaries through recursive directory traversal and file classification
- **AI Orchestration** — Manages multi-stage LLM workflows using prompt templates to generate, update, and refine documentation based on repository analysis results
- **Wiki Management** — Handles Git worktree operations and GitHub wiki publishing, maintaining separate branches for documentation with automated commit and push workflows
- **Configuration & Runtime** — Provides environment-based configuration management supporting multiple LLM providers (Anthropic API, Claude CLI, mock agents) with credential handling
- **Prompt Engineering** — Defines structured AI instructions for documentation generation including architectural overviews, area-specific deep dives, and home page synthesis

## Component Interactions

- The wiki generator orchestrates the entire pipeline, coordinating repository crawling, AI analysis, and wiki publishing
- The repository crawler produces structured file inventories consumed by AI prompts for architectural analysis
- Prompt templates are loaded dynamically and executed through the configured LLM provider (API or CLI)
- The query factory creates standardized AI requests with system prompts and repository context
- Git repository manager handles worktree isolation ensuring wiki updates occur in dedicated branches
- Generated Markdown documents are written through the GitHub wiki writer which commits and pushes changes automatically

## Data Flow

- CLI invocation → Configuration loading → Repository crawler scans file tree → Structured file list
- File inventory + Prompt templates → Query factory → LLM provider (Anthropic API or Claude CLI)
- AI responses → Wiki generator stages (identify files, generate/update docs) → Markdown documents
- Markdown content → Git repository manager (worktree setup) → GitHub wiki writer → Commit & push
- Generated wikis stored in `.wiki/` and `.wiki.ao/` directories with sidebar navigation

## Diagram

## Diagram

```mermaid
graph TD
    CLI[CLI Entry] --> Config[Configuration Loader]
    Config --> WikiGen[Wiki Generator Orchestrator]
    WikiGen --> Crawler[Repository Crawler]
    Crawler --> QueryFactory[Query Factory]
    WikiGen --> PromptLoader[Prompt Loader]
    PromptLoader --> QueryFactory
    QueryFactory --> LLM[LLM Provider API/CLI]
    LLM --> WikiGen
    WikiGen --> GitMgr[Git Repository Manager]
    GitMgr --> WikiWriter[GitHub Wiki Writer]
    WikiWriter --> WikiRepo[.wiki/ Output]
    WikiWriter --> AORepo[.wiki.ao/ Output]
```
