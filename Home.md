# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. Built with TypeScript and Node.js, it systematically analyzes repository structure, identifies architectural patterns, and produces polished wiki pages through a multi-phase workflow that combines intelligent file scanning with Claude's streaming API.

## Key Features

- **Automated Documentation Generation**: Analyzes your codebase and generates structured wiki pages with architectural insights
- **Intelligent File Mapping**: Maps source files to relevant documentation sections using AI-powered analysis
- **Flexible LLM Providers**: Default to the Anthropic Agent SDK or run via local Claude/Codex CLIs to manage usage and costs
- **Multi-Phase Workflow**: Systematic approach through home page generation, architectural analysis, area extraction, and detailed documentation
- **Streaming Responses**: Real-time documentation generation using Claude's streaming API for immediate feedback

## Architecture Highlights

- **Agent-Driven Documentation**: Orchestrates documentation generation through the Claude Agent SDK with configurable LLM provider backends
- **Template-Based Prompting**: Separation of prompt templates from code logic allows rapid iteration on documentation quality without code changes
- **Intelligent Repository Crawling**: Filesystem scanner respects `.gitignore` rules and automatically skips generated artifacts to focus on source code

## Important Directories

- `src/`: Core TypeScript application source code including entry point, wiki generator, and prompt loader
- `src/prompts/`: Markdown-based prompt templates for each generation task (home page, architecture, areas)
- `src/github/`: GitHub wiki integration layer for writing documentation to wiki repositories
- `backlog/`: Project planning and TODO tracking for future enhancements
- `dist/`: Compiled JavaScript output generated during build process

## Getting Started

### Prerequisites

- Node.js runtime environment
- Anthropic API key (or Claude CLI / Codex CLI installed and authenticated)
- TypeScript 5.7+ for development

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and configure:
   ```bash
   # Required (unless using CLI provider)
   ANTHROPIC_AUTH_TOKEN=your_api_token_here
   
   # Optional
   LLM_PROVIDER=agent-sdk  # or claude-cli, codex-cli
   REPO_PATH=/path/to/your/repository
   DEBUG=false
   ```

3. Build the project:
   ```bash
   npm run build
   ```

4. Run the bot:
   ```bash
   npm run dev    # Development mode with tsx
   npm start      # Production mode
   ```

5. Type-check the codebase:
   ```bash
   npm run type-check
   ```

## Documentation Links

- [Architecture](Architecture.md) – Comprehensive architectural overview, subsystem descriptions, and implementation patterns
