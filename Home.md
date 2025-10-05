# Home
## Project Snapshot
Wiki Bot is a TypeScript/Node.js automation tool that turns source repositories into polished GitHub wikis using the Anthropic Claude Agent SDK. It crawls project structures, extracts architectural insights, and produces Markdown pages that can be streamed to a GitHub wiki. Configurable LLM providers and incremental modes make it suitable for both initial documentation bootstraps and ongoing upkeep.

## Key Features
- Automated repository crawl that normalizes file trees while honoring `.gitignore` and generated-artifact exclusions.
- Prompt-driven wiki generation pipeline that covers home pages, architecture summaries, and per-area guides.
- Pluggable LLM provider layer supporting the Agent SDK, Claude CLI, and Codex CLI adapters.
- Optional GitHub wiki writer that stages, commits, and pushes generated pages with sidebar updates.
- Test mode with a mock Agent SDK for low-cost verification of the end-to-end workflow.

## Architecture Highlights
- Orchestrated pipeline in `src/index.ts` wires configuration, crawling, prompt execution, and markdown assembly through the `WikiGenerator`.
- Supporting subsystems include the `RepoCrawler` for filesystem discovery, the prompt templating loader, and GitHub wiki persistence utilities.

## Important Directories
- `src/`: Core TypeScript sources, including configuration loading, crawler orchestration, and wiki generation logic.
- `src/github/`: Git-aware helpers that clone wiki repositories, detect status, and push documentation updates.
- `src/prompts/`: Markdown prompt templates that drive Claude interactions for each documentation task.
- `backlog/`: Planning artifacts such as `TODO.md` capturing roadmap and outstanding work.
- `root/`: Project entry files (`README.md`, `ARCHITECTURE.md`, `package.json`) defining usage, architecture intent, and dependencies.

## Getting Started
### Prerequisites
- Node.js 18+ and npm
- Anthropic API key (`ANTHROPIC_AUTH_TOKEN` or `ANTHROPIC_API_KEY`) or a configured Claude/Codex CLI provider
- Git CLI access for wiki publishing workflows
- Optional: `.env` management tooling for local configuration

### Setup
1. Clone the repository, change into `wiki_bot`, and install dependencies with `npm install`.
2. Copy `.env.example` to `.env`, then provide Anthropic credentials, wiki repository settings, and any provider overrides.
3. Run `npm run build` and `npm run type-check` to validate the codebase, then start the bot with `npm run dev` (development) or `npm start` (production) to generate wiki pages.

## Documentation Links
- [Architecture](Architecture.md) – Detailed design principles, intended functionality, and long-term roadmap for the automation pipeline.
- [Agent Operations Guide](AGENTS.md) – Mission overview, end-to-end workflow breakdown, configuration matrix, and execution commands.
- [README](README.md) – Quickstart installation steps, feature highlights, and usage notes for local runs.
