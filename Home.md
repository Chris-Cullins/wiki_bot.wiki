# Home

## Project Snapshot

Wiki Bot is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. Built with TypeScript and Node.js, it orchestrates a multi-phase workflow to crawl repositories, analyze architectural patterns, and generate structured Markdown pages tailored to each codebase's unique structure.

## Key Features

- **Automated Documentation Generation**: Analyzes codebases and generates structured wiki pages including home, architecture overview, and area-specific documentation
- **Architectural Analysis**: Identifies key architectural patterns and extracts logical "slices" that represent distinct areas of functionality
- **Intelligent File Mapping**: Maps source files to relevant documentation sections using AI-driven analysis
- **Multi-Phase Workflow**: Systematic approach spanning repository crawling, overview generation, area extraction, and detailed documentation
- **Flexible LLM Providers**: Default Anthropic Agent SDK with optional support for local Claude CLI or Codex CLI to manage usage
- **Incremental Updates**: Selective regeneration targeting specific source files, with planned CI/CD integration for automated PR documentation review

## Architecture Highlights

- **Orchestrated Workflow**: The `WikiGenerator` class (src/wiki-generator.ts:19) coordinates all documentation generation phases using the Claude Agent SDK streaming API
- **Template-Driven Prompts**: Markdown prompt files in `src/prompts/` use variable injection (`{{variableName}}`) to maintain separation between prompt logic and code
- **Gitignore-Aware Crawling**: The `RepoCrawler` (src/repo-crawler.ts) respects `.gitignore` rules and skips generated folders (`.wiki/`, `.wiki.ao/`) to build a clean repository structure

## Important Directories

- `src/`: Core application source code including orchestration, crawling, prompt loading, and GitHub integration
- `src/prompts/`: Markdown files containing AI prompts for each generation task (home page, architecture, areas, updates)
- `src/templates/`: Drop-in Markdown templates controlling page layout per section (home, architecture, area)
- `src/github/`: Git repository management and GitHub wiki writer for cloning, reading, and committing documentation
- `backlog/`: Project roadmap and TODO items tracking upcoming features like CI integration and incremental git diff updates
- `.claude/`: Claude Code settings for local development

## Getting Started

### Prerequisites

- Node.js (with ES Modules support)
- npm or equivalent package manager
- Anthropic API key (or local Claude CLI / Codex CLI installation)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file with your Anthropic API credentials:
   ```bash
   cp .env.example .env
   # Edit .env to add ANTHROPIC_AUTH_TOKEN or ANTHROPIC_API_KEY
   ```

3. Build and run the project:
   ```bash
   npm run build
   npm start
   ```

4. For development mode with automatic TypeScript execution:
   ```bash
   npm run dev
   ```

5. Optional: Run selective regeneration for a specific source file:
   ```bash
   npm run dev -- --target-file src/wiki-generator.ts
   ```

## Documentation Links

- [Architecture](Architecture.md) – Architectural patterns, key directories, component interactions, and system diagrams
