# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases. Built with TypeScript and the Anthropic Claude Agent SDK, it analyzes repository structure and source code to generate organized, structured wiki pages including home pages, architectural overviews, and detailed area-specific documentation.

## Key Features

- **Automated Documentation Generation**: Analyzes codebases and generates structured wiki pages using Claude Agent SDK with streaming responses for real-time output
- **Architectural Analysis**: Identifies key architectural areas and patterns, mapping source files to relevant documentation sections with intelligent file mapping
- **Multi-Phase Workflow**: Systematic approach covering home page generation, architectural overview, area extraction, and detailed documentation
- **Flexible LLM Providers**: Supports Anthropic Agent SDK, Claude CLI, or Codex CLI adapters with configurable provider selection
- **Incremental Updates**: Selective regeneration targeting specific source files with `--target-file` flag, supporting CI/CD integration for automated documentation updates
- **Custom Templates**: Drop-in Markdown templates to control page layout with configurable documentation depth (summary, standard, deep)
- **Debug Transcripts**: Optional prompt/response capture for troubleshooting with verbose logging support

## Architecture Highlights

- **Multi-Phase Generation Pipeline**: Follows a systematic workflow from repository crawling through home page generation, architectural analysis, area extraction, and detailed area documentation
- **Template-Driven Prompts**: Separates prompts into Markdown files with variable injection for easy iteration, coordinated by `WikiGenerator` using the Claude Agent SDK
- **Git Integration**: GitHub wiki API integration for documentation storage with support for fresh or incremental repository modes

## Important Directories

- `src/`: Core TypeScript application source code containing all generation logic and utilities
- `src/prompts/`: Markdown prompt templates for each documentation generation task (home page, architecture, areas) with variable injection syntax
- `src/templates/`: Drop-in Markdown templates controlling page layout for home, architecture, and area pages
- `src/github/`: GitHub integration modules for wiki repository management and file writing operations
- `backlog/`: Project planning and TODO tracking for future enhancements and feature development
- `.claude/`: Claude Code configuration for local development settings

## Getting Started

### Prerequisites

- Node.js runtime environment
- npm package manager
- Anthropic API key (or Claude CLI / Codex CLI installed and authenticated)
- Git (for GitHub wiki integration features)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file with your Anthropic credentials:
   ```bash
   cp .env.example .env
   # Edit .env and add ANTHROPIC_API_KEY or ANTHROPIC_AUTH_TOKEN
   ```

3. Build the project:
   ```bash
   npm run build
   ```

4. Run in development mode:
   ```bash
   npm run dev
   ```

5. For selective regeneration targeting specific files:
   ```bash
   npm run dev -- --target-file src/wiki-generator.ts
   ```

## Documentation Links

- [Architecture](Architecture.md) – Comprehensive architectural overview including patterns, key technologies, component interactions, data flow, and system diagram
