# Architecture

## Summary

This is a Node.js-based automated documentation generator that crawls software repositories and produces comprehensive GitHub Wiki pages using AI-powered analysis. The application follows a modular pipeline architecture, orchestrating file discovery, AI-driven content generation, and Git-based wiki publishing through distinct processing stages.

## Architectural Pattern

- **Style**: Pipeline/ETL (Extract-Transform-Load) with modular components
- **Key Technologies**: Node.js, TypeScript, Anthropic SDK (AI generation), Git/GitHub API, Markdown templating

## Key Directories

- `src/`: Core application logic including pipeline orchestration and component implementations
- `src/github/`: Git repository management and GitHub Wiki writing modules
- `src/prompts/`: AI prompt templates for architectural analysis and documentation generation
- `src/templates/`: Markdown templates for wiki page structure (home, architecture, area docs)
- `.claude/`: Claude Code configuration for development workflows
- `backlog/`: Project planning and TODO tracking

## Architectural Areas

- **Repository Analysis** — Crawls source code repositories to discover files and extract structural information for documentation generation
- **AI Content Generation** — Leverages large language models to analyze code architecture, identify logical areas, and generate descriptive documentation
- **Template Rendering** — Manages Markdown template processing and variable substitution for consistent wiki page formatting
- **Git/Wiki Publishing** — Handles Git operations and GitHub Wiki updates, managing the commit and push workflow for generated documentation
- **Configuration Management** — Centralizes application settings, file filtering rules, and AI model parameters

## Component Interactions

- `repo-crawler.ts` discovers repository files and passes structured metadata to `wiki-generator.ts`
- `wiki-generator.ts` orchestrates the documentation pipeline by invoking `query-factory.ts` to execute AI prompts
- `query-factory.ts` loads prompts from `prompts/` via `prompt-loader.ts` and interfaces with the Anthropic SDK
- `template-renderer.ts` merges AI-generated content with templates from `templates/` to produce final Markdown
- `github-wiki-writer.ts` consumes rendered documents and uses `git-repository-manager.ts` to commit/push to the wiki repository
- `index.ts` serves as the application entry point, coordinating the full pipeline from discovery through publishing

## Data Flow

- **Input**: Source code repository path → `repo-crawler.ts` scans files matching configured patterns
- **Analysis**: File metadata → `query-factory.ts` sends structured queries to AI models for architectural extraction
- **Synthesis**: AI responses → `template-renderer.ts` populates Markdown templates with generated content
- **Output**: Rendered documentation → `github-wiki-writer.ts` commits to local wiki clone → pushes to GitHub remote
- **External Services**: Anthropic API for AI generation, GitHub for wiki repository hosting

## Diagram

## Diagram

```mermaid
graph TD
    A[repo-crawler] --> B[wiki-generator]
    B --> C[query-factory]
    C --> D[prompt-loader]
    C --> E[Anthropic API]
    B --> F[template-renderer]
    F --> G[github-wiki-writer]
    G --> H[git-repository-manager]
    H --> I[GitHub Wiki]
    D --> C
    E --> C
```
