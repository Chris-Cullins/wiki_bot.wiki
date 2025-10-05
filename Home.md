# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki pages for software repositories. Built with TypeScript and powered by the Anthropic Claude Agent SDK, it analyzes codebases to produce structured, multi-page documentation including architectural overviews, component guides, and detailed area-specific pages. The tool supports flexible LLM backends (Agent SDK, Claude CLI, or Codex CLI) and offers both initial documentation generation and incremental updates.

## Key Features

- **Automated Wiki Generation**: Crawls repositories and generates complete wiki documentation with minimal configuration
- **Architectural Analysis**: Identifies key architectural patterns, areas, and component relationships automatically
- **Intelligent File Mapping**: Uses AI to determine which source files belong to each documentation section
- **Multi-Phase Workflow**: Systematic approach creating Home, Architecture, and area-specific pages in sequence
- **Incremental Documentation**: Supports updating existing wiki pages rather than regenerating from scratch
- **Flexible LLM Providers**: Choose between Anthropic Agent SDK, Claude CLI, or Codex CLI for prompt execution
- **GitHub Wiki Integration**: Direct integration with GitHub wiki repositories for automated publishing

## Architecture Highlights

- **Agent-Driven Architecture**: Built on the Claude Agent SDK with a streaming query interface for real-time documentation generation
- **Multi-Phase Generation Pipeline**: Sequential workflow (crawl → home → architecture → areas) with intermediate persistence
- **Template-Based Prompts**: Markdown prompt templates with variable injection stored in `src/prompts/` for easy iteration
- **Configurable LLM Backend**: Abstracted query factory supports multiple execution modes (SDK, CLI wrappers, mock/test mode)

## Important Directories

- `src/`: Core TypeScript application source code including all generation logic and utilities
- `src/prompts/`: Markdown-based AI prompt templates for each documentation generation phase
- `src/github/`: GitHub wiki API integration for cloning, reading, and publishing wiki pages
- `backlog/`: Project planning and TODO tracking for future enhancements
- `.wiki/` (generated): Local clone of GitHub wiki repository for reading/writing documentation
- `dist/`: Compiled JavaScript output from TypeScript build process

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or compatible package manager
- Anthropic API key (or Claude CLI / Codex CLI installed and authenticated)
- Git installed and configured

### Setup

1. Clone the repository and install dependencies:
   ```bash
   git clone <your-repo-url>
   cd wiki_bot
   npm install
   ```

2. Create `.env` file with your Anthropic credentials:
   ```bash
   cp .env.example .env
   # Edit .env and add ANTHROPIC_API_KEY or ANTHROPIC_AUTH_TOKEN
   ```

3. Build the project:
   ```bash
   npm run build
   ```

4. Run the bot in development mode:
   ```bash
   npm run dev
   ```

5. Or run in production mode:
   ```bash
   npm start
   ```

## Documentation Links

- [Architecture](Architecture.md) – Comprehensive architectural overview including patterns, key directories, component interactions, data flow, and system diagrams
