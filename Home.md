# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki pages for code repositories. Built with TypeScript and the Anthropic Claude Agent SDK, it analyzes codebases to generate structured documentation including architectural overviews, feature areas, and developer onboarding guides. The tool supports flexible LLM providers (Agent SDK, Claude CLI, or Codex CLI) and offers both initial documentation generation and incremental updates.

## Key Features

- **Automated Wiki Generation** – Crawls repositories and generates Home, Architecture, and feature-area documentation pages
- **Multi-Phase Analysis** – Systematically identifies architectural patterns, extracts logical areas, and maps files to documentation sections
- **Incremental Updates** – Supports updating existing wiki pages by analyzing git diffs and integrating changes
- **Flexible LLM Backends** – Choose between Anthropic Agent SDK, Claude CLI, or Codex CLI based on your workflow
- **Streaming Responses** – Real-time documentation generation with streaming API support for faster feedback

## Architecture Highlights

- **Template-Driven Prompts** – Markdown prompt files with variable injection enable rapid iteration without code changes
- **Hierarchical Documentation Workflow** – Orchestrates crawling, home page creation, architectural analysis, area extraction, and detailed documentation in sequence
- **GitHub Wiki Integration** – Commits generated Markdown directly to GitHub wiki repositories via local cloning and pushing

## Important Directories

- `src/` – Core application logic including orchestration, crawling, generation, and GitHub integration
- `src/prompts/` – Markdown templates for each documentation phase (home page, architecture, area docs, extraction)
- `src/github/` – Git repository manager and GitHub wiki writer for cloning, reading, and committing wiki pages
- `backlog/` – Development tasks and feature backlog tracking
- `test-mode.sh` – Shell script for running the bot in test mode without making API calls

## Getting Started

### Prerequisites

- Node.js (ES Modules support)
- TypeScript 5.7+
- Anthropic API key (or Claude/Codex CLI installed and authenticated)
- Git (for GitHub wiki integration)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   git clone <repository-url>
   cd wiki_bot
   npm install
   ```

2. Configure environment variables by copying `.env.example` to `.env` and setting:
   - `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`
   - Optionally `LLM_PROVIDER` (defaults to `agent-sdk`)
   - Optionally `REPO_PATH` and `REPO_URL` for the target repository

3. Build and run:
   ```bash
   npm run build
   npm start
   ```

4. For development with live reloading:
   ```bash
   npm run dev
   ```

## Documentation Links

- [Architecture](Architecture.md) – Detailed architectural patterns, component interactions, data flow, and system design
