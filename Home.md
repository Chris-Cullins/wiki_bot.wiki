# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki pages for software repositories. Built with TypeScript and powered by the Anthropic Claude Agent SDK, it analyzes codebases to produce structured, maintainable documentation that captures architectural patterns, key components, and system interactions. The tool supports flexible LLM providers including the Agent SDK, Claude CLI, and Codex CLI for adaptable deployment options.

## Key Features

- **Automated Multi-Phase Documentation Generation**: Systematically creates Home, Architecture, and area-specific wiki pages through intelligent repository analysis
- **Intelligent Architectural Pattern Recognition**: Identifies and documents key architectural areas, component relationships, and data flow patterns
- **Flexible LLM Provider Support**: Choose between Anthropic Agent SDK, Claude CLI, or Codex CLI backends to control API usage and execution environment
- **Incremental Documentation Updates**: Supports reading existing wiki pages and updating them intelligently rather than regenerating from scratch
- **GitHub Wiki Integration**: Directly writes generated documentation to GitHub wiki repositories using git worktree workflows
- **Template-Driven Prompt System**: Maintains separation between code and prompts with variable injection for easy iteration and customization

## Architecture Highlights

- **Multi-Phase Workflow Engine**: Orchestrates repository crawling, home page generation, architectural analysis, area extraction, and detailed documentation in a systematic pipeline
- **Agent-Powered Analysis**: Leverages Claude's reasoning capabilities to understand code structure, identify patterns, and generate contextual documentation using streaming responses
- **Modular Provider System**: Abstract query factory pattern allows swapping between different LLM execution backends (Agent SDK, CLI wrappers) without changing core logic

## Important Directories

- `src/`: Core TypeScript application source code including generators, crawlers, and GitHub integration
- `src/prompts/`: Markdown template files containing generation and update prompts with variable placeholders
- `src/github/`: GitHub-specific functionality for wiki writing, git repository management, and worktree operations
- `.wiki/` and `.wiki.ao/`: Local wiki storage directories containing generated documentation pages and sidebars
- `backlog/`: Development task tracking and future feature planning documents

## Getting Started

### Prerequisites

- Node.js (runtime environment)
- npm or compatible package manager
- Anthropic API key (for Agent SDK) or Claude/Codex CLI installed and authenticated (for CLI providers)
- Git (for GitHub wiki integration)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and configure:
   ```bash
   cp .env.example .env
   ```

3. Set required environment variables:
   - `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` (for Agent SDK)
   - `LLM_PROVIDER` (optional: `agent-sdk`, `claude-cli`, or `codex-cli`)
   - `REPO_PATH` (optional: repository to document, defaults to current directory)

4. Build the project:
   ```bash
   npm run build
   ```

5. Run in development mode:
   ```bash
   npm run dev
   ```

6. Or run in production mode:
   ```bash
   npm start
   ```

## Documentation Links

- [Architecture](Architecture.md) – Detailed architectural overview including patterns, component interactions, and system diagrams
