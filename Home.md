# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. Built with TypeScript and Node.js, it analyzes repository structure and source code to produce structured wiki pages covering architectural patterns, key areas, and implementation details.

## Key Features

- **Automated Wiki Generation** – Analyzes codebases and generates structured GitHub wiki pages without manual intervention
- **Architectural Analysis** – Identifies key architectural patterns, areas, and component relationships through AI-powered analysis
- **Intelligent File Mapping** – Automatically maps source files to relevant documentation sections for targeted updates
- **Flexible LLM Providers** – Supports Anthropic Agent SDK, Claude CLI, or Codex CLI for documentation generation
- **Incremental Updates** – Selective regeneration mode allows updating only affected documentation when specific files change
- **Custom Templates** – Drop-in Markdown templates control page layout and structure per section

## Architecture Highlights

- **Multi-Phase Workflow** – Systematic approach progressing through repository crawling, home page generation, architectural analysis, area extraction, and detailed documentation
- **Streaming AI Responses** – Real-time documentation generation using Claude's streaming API with configurable documentation depth (summary, standard, or deep)
- **Modular Design** – Core components separated into repository crawling, prompt loading, template rendering, wiki generation, and GitHub integration layers

## Important Directories

- `src/` – Core application source code including wiki generator, repository crawler, and GitHub integration
- `src/prompts/` – Markdown prompt templates for each documentation generation task with variable injection
- `src/templates/` – Customizable Markdown templates for controlling generated page layout (home, architecture, area)
- `src/github/` – GitHub wiki API integration and local git repository management
- `backlog/` – Project planning documents and TODO tracking
- `.claude/` – Claude Code agent configuration and local settings

## Getting Started

### Prerequisites

- Node.js runtime environment
- Anthropic API key or authenticated Claude/Codex CLI
- Git (for GitHub wiki integration)
- TypeScript 5.7+ (for development)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file with your API credentials:
   ```bash
   cp .env.example .env
   # Add ANTHROPIC_API_KEY or ANTHROPIC_AUTH_TOKEN
   ```

3. Build the project:
   ```bash
   npm run build
   ```

4. Run the documentation generator:
   ```bash
   npm start
   # or for development with hot reload:
   npm run dev
   ```

5. For selective regeneration of specific areas:
   ```bash
   npm run dev -- --target-file src/wiki-generator.ts
   ```

## Documentation Links

- [Architecture](Architecture.md) – Detailed architectural overview including patterns, key directories, component interactions, data flow, and system diagrams
