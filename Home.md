# Wiki Bot

**AI-powered documentation generator for GitHub repositories**

Wiki Bot is an automated documentation system that analyzes your codebase and generates comprehensive, structured wiki documentation using AI. Built on the Anthropic Claude Agent SDK, it intelligently maps your repository structure, identifies architectural patterns, and creates detailed technical documentation with minimal manual intervention.

## Overview

This tool eliminates the burden of maintaining up-to-date documentation by automatically generating GitHub wiki pages that accurately reflect your codebase. It analyzes source code, understands architectural patterns, and produces developer-focused documentation that explains both the "what" and the "why" of your system.

**Current Status:** 🚧 Work in Progress - Phase 1 (Core generation) complete, Phase 2 (GitHub integration) in development

## Key Features

- **Automated Repository Analysis** - Recursively scans codebases to build comprehensive file structure maps
- **AI-Driven Documentation** - Leverages Claude Agent SDK to generate intelligent, context-aware documentation
- **Architectural Discovery** - Automatically identifies and documents architectural patterns and component relationships
- **Multi-Phase Generation Pipeline** - Systematic workflow from home page to detailed area-specific documentation
- **Flexible Storage Backends** - Supports local filesystems, Git repositories, and GitHub wikis
- **Template-Based Prompts** - Customizable markdown prompt templates with variable injection
- **Streaming Responses** - Real-time documentation generation with live progress feedback
- **Future CI/CD Integration** - (Planned) Automated updates from git diffs and PR documentation quality gates

## Architecture Summary

Wiki Bot follows a **3-tier layered architecture** with clear separation of concerns:

**Entry Layer** - CLI orchestration (`index.ts`)  
**Processing Layer** - Analysis and generation (`repo-crawler.ts`, `wiki-generator.ts`)  
**Infrastructure Layer** - Configuration, storage, and prompt management

The system implements a **pipeline processing model**:
1. Repository structure is crawled and analyzed
2. AI prompts are dynamically loaded with context injection
3. Documentation artifacts are generated through multi-stage processing
4. Results are persisted to configured storage backends

Key architectural patterns:
- **Modular design** with pluggable storage backends
- **Template-based AI prompts** separated from code logic
- **Streaming API integration** for real-time feedback
- **Type-safe TypeScript** implementation with strict mode

## Documentation Sections

### Core Components
- **[Architecture](Architecture)** - Detailed system architecture, data flow, and design principles
- **[Entry Point Orchestration](Entry-Point-Orchestration)** - Application entry point and workflow coordination
- **[Configuration Management](Configuration-Management)** - Environment setup, API credentials, and configuration options

### Technical Documentation
- **[Repository Analysis](Repository-Analysis)** - File system crawling and structure mapping
- **[Documentation Generation](Documentation-Generation)** - Core generation engine and workflow orchestration
- **[Data Processing](Data-Processing)** - Documentation generation pipeline and processing workflow
- **[API Integration](API-Integration)** - Claude Agent SDK integration and AI interaction patterns

### Infrastructure
- **[Storage Layer](Storage-Layer)** - Git repository management and GitHub wiki publishing
- **[Prompt Templates](Prompt-Templates)** - AI prompt system and template management
- **[Utilities](Utilities)** - Helper functions, prompt loading, and supporting infrastructure

### Reference
- **[AILLM Interface](AILLM-Interface)** - AI/LLM integration layer and mock implementation
- **[Configuration](Configuration)** - Detailed configuration reference and environment variables

## Quick Start

```bash
# Install dependencies
npm install

# Configure API credentials
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# Run in development mode
npm run dev

# Build for production
npm run build
npm start
```

## Technology Stack

- **TypeScript** - Type-safe application development
- **Node.js** - JavaScript runtime environment
- **Claude Agent SDK** - AI-powered code analysis and generation
- **ES Modules** - Modern JavaScript module system
- **Git** - Version control and wiki storage

## Project Roadmap

**Phase 1** ✅ Core wiki generation (Complete)
- Repository crawling and analysis
- Home page and architectural overview generation
- Area-specific documentation

**Phase 2** 🚧 GitHub Integration (In Progress)
- GitHub wiki API integration
- Automated publishing and updates

**Phase 3** 📋 CI/CD Integration (Planned)
- Incremental updates from git diffs
- PR documentation quality gates
- Automated review workflows

---

*This wiki was generated using Wiki Bot - a self-documenting system that serves as its own reference implementation.*
