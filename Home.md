# Home

**Wiki Bot** is an AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for codebases using the Anthropic Claude Agent SDK. The tool analyzes repository structure and source code to produce well-organized, developer-focused technical documentation.

## Overview

Wiki Bot streamlines the documentation process by autonomously crawling a repository, identifying architectural patterns, and generating detailed wiki pages. It employs a multi-phase workflow that begins with a high-level overview and progressively documents each architectural area of the codebase. The system is designed to maintain living documentation that can be updated incrementally as code evolves.

The bot leverages large language models through flexible provider backends, including the Anthropic Agent SDK, Claude CLI, and Codex CLI, enabling both API-based and local execution modes.

## Key Features

- **Automated Wiki Generation**: Creates structured GitHub wiki pages from repository analysis
- **Architectural Analysis**: Identifies and documents key architectural patterns and component boundaries
- **Intelligent File Mapping**: Analyzes code structure to map source files to relevant documentation sections
- **Incremental Updates**: Supports updating existing documentation based on git diffs (planned)
- **Flexible LLM Providers**: Switch between Anthropic Agent SDK or local CLI tools (Claude, Codex)
- **Streaming Generation**: Real-time documentation creation with streaming API responses
- **Multi-Phase Workflow**: Systematic approach generating home pages, architecture overviews, and area-specific documentation

## Architecture

Wiki Bot is built as a TypeScript application on Node.js using ES modules. The architecture follows a pipeline pattern where repository metadata flows through a series of AI-powered transformation stages:

1. **Repository Crawling** (`src/repo-crawler.ts`): Scans the filesystem to build a hierarchical file structure
2. **Prompt Management** (`src/prompt-loader.ts`): Loads and interpolates markdown-based prompt templates from `src/prompts/`
3. **Query Factory** (`src/query-factory.ts`): Creates LLM query functions supporting multiple provider backends
4. **Wiki Generation** (`src/wiki-generator.ts`): Orchestrates the documentation workflow using Claude Agent SDK
5. **Git Integration** (`src/github/`): Manages local wiki repositories and pushes to GitHub

The system uses a template-based prompt system where each generation task corresponds to a markdown file in `src/prompts/`, enabling rapid iteration on AI instructions without code changes.

## Documentation Sections

- **[Architecture](Architecture)** - Detailed architecture diagrams and component boundaries
- **[Configuration](Configuration)** - Environment setup and configuration options
- **[CLI Entry](CLI-Entry)** - Main entry point and workflow orchestration
- **[Repository Crawler](Repository-Crawler)** - File system scanning and structure analysis
- **[Wiki Generator](Wiki-Generator)** - Core documentation generation engine
- **[Prompt Management](Prompt-Management)** - Template system and variable injection

## Current Status

**Phase 1** (Complete): Core wiki generation with repository crawling, home page generation, architectural analysis, and per-area documentation

**Phase 2** (In Progress): GitHub wiki API integration for automated storage and updates

**Phase 3** (Planned): CI/CD integration, incremental updates from git diffs, PR documentation review gates, and automated quality checks
