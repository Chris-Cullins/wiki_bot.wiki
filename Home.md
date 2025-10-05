# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. Built with TypeScript and Node.js, it analyzes repository structures, identifies architectural patterns, and produces structured wiki pages through an intelligent multi-phase workflow. The system supports flexible LLM providers, including the Anthropic Agent SDK, Claude CLI, and Codex CLI, enabling developers to balance API usage and local execution.

## Key Features

- **Automated Documentation Generation** – Analyzes codebases and generates complete wiki pages without manual intervention
- **Architectural Intelligence** – Identifies architectural areas, maps source files to domains, and documents design patterns
- **Multi-Phase Workflow** – Systematically creates repository overviews, architectural summaries, and per-area documentation
- **Streaming Responses** – Real-time documentation generation using Claude's streaming API for immediate feedback
- **Flexible LLM Providers** – Choose between Agent SDK, Claude CLI, or Codex CLI to control usage and execution environments
- **Incremental Documentation** – Updates existing wiki pages based on repository changes and git diffs (in development)

## Architecture Highlights

- **Prompt-Driven Generation** – Template-based prompt system with variable injection stored in `src/prompts/`, enabling rapid iteration without code changes
- **Modular Query Layer** – Abstracted LLM communication through `query-factory.ts`, supporting multiple execution backends (SDK, CLI wrappers, or mock agents)
- **Git Worktree Integration** – GitHub wiki writer leverages git worktrees for isolated wiki repository management and automated commits

## Important Directories

- `src/` – Core TypeScript application logic, including orchestration, generation, and repository crawling
- `src/prompts/` – Markdown-based prompt templates for each documentation generation task
- `src/github/` – GitHub wiki integration layer, including git repository management and wiki page writing
- `.wiki/` – Local GitHub wiki workspace for generated documentation (git worktree)
- `.wiki.ao/` – Reference architectural overview wiki pages demonstrating output structure
- `backlog/` – Project TODO lists and planning documents for upcoming features

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or pnpm
- Anthropic API key or local Claude CLI / Codex CLI installed
- Git (for GitHub wiki integration)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file from the example template:
   ```bash
   cp .env.example .env
   ```

3. Configure your environment variables:
   - Add `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` for Agent SDK
   - Optionally set `LLM_PROVIDER` to `claude-cli` or `codex-cli` for local execution
   - Specify `REPO_PATH` to target a specific repository (defaults to current directory)

4. Build and run the bot:
   ```bash
   npm run build
   npm start
   # or for development mode
   npm run dev
   ```

5. Run type checking to verify setup:
   ```bash
   npm run type-check
   ```

## Documentation Links

- [Architecture](Architecture.md) – Detailed architectural overview, design patterns, and system components
- [AGENTS.md](../AGENTS.md) – Agent operations guide covering mission, workflow, and configuration
- [ARCHITECTURE.md](../ARCHITECTURE.md) – Architecture and functionality guidelines for contributors
