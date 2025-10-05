# Home

## Wiki Bot

An AI-powered documentation generator that automatically creates and maintains comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK.

## Overview

Wiki Bot analyzes repository structure and source code to generate well-organized, architectural documentation that helps developers understand complex codebases. Using advanced AI capabilities from Claude, it creates structured wiki pages covering everything from high-level architecture to detailed component documentation.

The tool follows a systematic, multi-phase approach: it first generates a repository overview, then identifies architectural patterns and areas, and finally produces detailed documentation for each component. This automated workflow saves development teams countless hours while ensuring documentation stays current and comprehensive.

## Key Features

- **Automated Documentation Generation**: Crawls codebases and generates structured wiki pages without manual intervention
- **Architectural Analysis**: Identifies and documents key architectural patterns, areas, and design decisions
- **Intelligent File Mapping**: Uses AI to determine which source files belong to each architectural component
- **Incremental Updates**: Supports updating existing documentation rather than regenerating from scratch
- **Multi-Phase Workflow**: Systematic approach ensures comprehensive coverage across all code areas
- **Flexible LLM Providers**: Works with Anthropic Agent SDK, Claude CLI, or Codex CLI
- **GitHub Wiki Integration**: Direct integration with GitHub's wiki system for seamless publishing
- **Streaming Responses**: Real-time documentation generation using Claude's streaming API

## Architecture

### Core Components

The application is built on several key modules:

- **[Wiki Generator](./Wiki-Generator)** (`src/wiki-generator.ts`) - Central orchestrator coordinating all documentation generation using the Claude Agent SDK
- **[Repository Crawler](./Repository-Crawler)** (`src/repo-crawler.ts`) - Filesystem scanner building hierarchical repository structure
- **[Prompt System](./Prompt-System)** (`src/prompts/`) - Template-based prompts for each documentation generation task
- **[GitHub Integration](./GitHub-Integration)** (`src/github/`) - GitHub wiki API client for reading and writing documentation
- **[Configuration](./Configuration)** (`src/config.ts`) - Environment configuration and validation
- **[CLI Entry](./CLI-Entry)** (`src/index.ts`) - Main entry point orchestrating the multi-phase documentation workflow

### Documentation Workflow

Wiki Bot follows a structured five-phase process:

1. **Repository Crawling** - Recursively scans the codebase to build a complete file tree
2. **Home Page Generation** - Creates a comprehensive overview of the repository
3. **Architectural Analysis** - Identifies key architectural patterns and organizes them into logical areas
4. **Area Extraction** - Parses the architectural overview to extract specific components
5. **Detailed Documentation** - Generates in-depth documentation for each architectural area with relevant source code analysis

## Getting Started

### Installation

```bash
npm install
npm run build
```

### Configuration

Create a `.env` file with your Anthropic credentials and repository settings:

```bash
ANTHROPIC_API_KEY=your_api_key_here
REPO_PATH=/path/to/your/repository
REPO_URL=https://github.com/username/repo
LLM_PROVIDER=agent-sdk  # or claude-cli, codex-cli
```

### Usage

Generate documentation for your repository:

```bash
npm run dev    # Development mode
npm start      # Production mode
```

## Documentation

- **[Architecture](./Architecture)** - Detailed architectural overview and design patterns
- **[Configuration](./Configuration)** - Environment variables and configuration options
- **[Prompt System](./Prompt-System)** - How the AI prompt templates work
- **[GitHub Integration](./GitHub-Integration)** - Wiki publishing and git worktree management
- **[CLI Usage](./CLI-Entry)** - Command-line interface and workflow orchestration

## Technology Stack

- **TypeScript** - Strict mode enabled for comprehensive type safety
- **Node.js** - Runtime environment with ES module support
- **Claude Agent SDK** - AI-powered analysis and documentation generation
- **GitHub API** - Wiki integration and version control

## Project Status

**Phase 1** ✅ - Core wiki generation with repository crawling, home page, architectural analysis, and per-area documentation

**Phase 2** 🚧 - GitHub wiki API integration for automated documentation storage and updates

**Phase 3** 🚧 - CI/CD integration with incremental updates from git diffs, PR documentation review gates, and automated quality checks

---

*Note: This project is currently in active development. Output quality continues to be refined.*
