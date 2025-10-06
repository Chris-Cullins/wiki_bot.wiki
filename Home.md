# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. Built with TypeScript and Node.js, this tool analyzes repository structure and source code to produce architectural overviews, feature-specific guides, and structured wiki pages with minimal manual intervention.

## Key Features

- **Automated Wiki Generation** – Analyzes codebases and generates structured wiki pages including home pages, architectural overviews, and area-specific documentation
- **Intelligent Architectural Analysis** – Identifies key architectural patterns, components, and relationships to organize documentation logically
- **Selective Regeneration** – Target specific source files to refresh only the affected documentation sections, minimizing API usage
- **Flexible LLM Providers** – Supports Anthropic Agent SDK, Claude CLI, or Codex CLI backends for prompt execution
- **Incremental Updates** – Reuses existing wiki content and applies targeted updates rather than regenerating from scratch
- **Custom Templates** – Drop-in Markdown templates control page layout and structure for each documentation section
- **GitHub Wiki Integration** – Direct integration with GitHub wiki repositories for automated documentation publishing

## Architecture Highlights

- **Multi-Phase Documentation Workflow** – Sequential execution through repository crawling, home page generation, architectural analysis, area extraction, and detailed documentation for each identified component
- **Prompt-Driven Generation** – Markdown-based prompt templates with variable injection enable easy iteration on documentation strategies without code changes
- **Modular LLM Abstraction** – Query factory pattern supports multiple AI providers (Agent SDK, Claude CLI, Codex CLI) through a unified interface

## Important Directories

- `src/` – Core application logic including the wiki generator, repository crawler, prompt system, and GitHub integration
- `src/prompts/` – Markdown prompt templates for each documentation generation phase (home page, architecture, area documentation)
- `src/templates/` – Customizable Markdown templates that control the structure and layout of generated wiki pages
- `src/github/` – Git repository management and GitHub wiki writing utilities for automated documentation publishing
- `.claude/` – Claude Code agent configuration for local development workflows
- `backlog/` – Project planning and TODO tracking for feature development

## Getting Started

### Prerequisites

- Node.js (ES Modules support required)
- npm or compatible package manager
- Anthropic API key (when using Agent SDK provider)
- Git installed and configured (for GitHub wiki integration)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   git clone <repository-url>
   cd wiki_bot
   npm install
   ```

2. Configure environment variables by creating a `.env` file:
   ```bash
   # Required for Agent SDK provider
   ANTHROPIC_API_KEY=your_api_key_here
   
   # Optional: GitHub wiki integration
   GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
   GITHUB_TOKEN=your_github_token
   ```

3. Build and run the project:
   ```bash
   npm run build
   npm start
   ```

4. For development with hot-reload:
   ```bash
   npm run dev
   ```

5. Type-check the codebase:
   ```bash
   npm run type-check
   ```

## Documentation Links

- [Architecture](Architecture.md) – Detailed architectural overview including component relationships, design patterns, and system organization
