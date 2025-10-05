# Architecture

## Overview

This is a **documentation generation system** built using a **layered architecture** with clear separation of concerns. The application follows a **pipeline pattern** to crawl source code repositories and automatically generate structured wiki documentation using AI-powered analysis.

The system is designed as a **CLI tool** that orchestrates multiple specialized components to analyze codebases and produce high-quality technical documentation.

## Architectural Pattern

The application follows a **3-tier layered architecture**:

1. **Entry Layer** (`src/index.ts`) - CLI interface and orchestration
2. **Processing Layer** (`src/repo-crawler.ts`, `src/wiki-generator.ts`) - Core business logic for analysis and generation
3. **Infrastructure Layer** (`src/config.ts`, `src/wiki-storage/`, `src/prompts/`) - Configuration, storage, and AI prompt management

The system employs a **pipeline processing model** where:
- Repository structure is crawled and analyzed
- AI prompts are dynamically loaded and executed
- Documentation artifacts are generated and persisted
- Results are published to various storage backends

## Key Directories

### `/src`
Core application source code containing all business logic and infrastructure components.

### `/src/prompts`
AI prompt templates stored as markdown files. These prompts drive the documentation generation process by instructing the AI on how to analyze code and produce structured documentation. The `prompt-loader.ts` provides dynamic loading capabilities.

### `/src/wiki-storage`
Storage abstraction layer supporting multiple backends for persisting generated documentation (Git repositories, GitHub wikis).

### `/.wiki`
Generated documentation output - serves as both example output and self-documentation for the project itself.

### `/backlog`
Project management artifacts including TODO lists and feature requests.

## Architectural Areas

### **Repository Analysis**
The foundational layer that crawls and maps repository structures. This area is responsible for discovering source files, understanding directory hierarchies, and building an in-memory representation of the codebase suitable for AI analysis.

### **Prompt Management**
A templating system for AI interactions. Manages a collection of specialized markdown-based prompts that guide the AI through different documentation generation tasks (architectural overview, API documentation, area-specific deep-dives, etc.).

### **Wiki Generation Pipeline**
The core orchestration engine that coordinates the documentation generation workflow. Executes a multi-stage pipeline: identifying relevant files → extracting architectural areas → generating area-specific documentation → creating navigation structures.

### **Storage Abstraction**
Infrastructure layer providing pluggable backends for persisting documentation. Abstracts away the specifics of different storage mechanisms (Git operations, GitHub API interactions) behind a common interface.

### **Configuration Management**
Centralized configuration handling for repository paths, output locations, storage backends, and AI agent settings. Provides environment-based configuration with sensible defaults.

### **Agent Integration**
Wrapper layer for AI agent SDK interactions. Provides mocking capabilities for testing and abstracts the specifics of agent communication protocols.

## Component Interactions

```
┌─────────────────┐
│   CLI Entry     │
│   (index.ts)    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────┐
│   Wiki Generator (Orchestrator)    │
│   - Coordinates generation flow    │
│   - Manages AI interactions        │
└──────┬──────────────┬───────────────┘
       │              │
       ▼              ▼
┌──────────────┐  ┌──────────────────┐
│ Repo Crawler │  │ Prompt Loader    │
│ - Scans dirs │  │ - Loads templates│
│ - Maps files │  │ - Injects context│
└──────────────┘  └──────────────────┘
       │              │
       └──────┬───────┘
              │
              ▼
       ┌──────────────┐
       │ Agent SDK    │
       │ - AI calls   │
       └──────┬───────┘
              │
              ▼
       ┌──────────────────┐
       │ Storage Layer    │
       │ - Git Manager    │
       │ - GitHub Writer  │
       └──────────────────┘
```

### Key Dependencies

- **Wiki Generator** depends on Repo Crawler for source analysis and Prompt Loader for AI instructions
- **Prompt Loader** reads template files and injects runtime context (file paths, code samples)
- **Storage Layer** is pluggable and accessed through abstract interfaces
- **Agent Integration** provides the AI capabilities consumed by the orchestration layer

## Data Flow

1. **Input Phase**: User provides repository path and configuration via CLI
2. **Discovery Phase**: Repository crawler scans the directory structure and identifies relevant source files
3. **Analysis Phase**: 
   - AI agent analyzes repository structure to identify architectural areas
   - Specialized prompts guide the AI to extract patterns, dependencies, and component relationships
4. **Generation Phase**: 
   - Documentation is generated for each identified area
   - Home page, sidebar navigation, and cross-references are created
5. **Persistence Phase**: Generated markdown is written to the configured storage backend (local filesystem, Git repo, GitHub wiki)

### System Boundaries

**Inputs:**
- Source code repository (filesystem)
- Configuration files (`.env`, `config.ts`)
- AI prompt templates (`.md` files in `/src/prompts`)

**Outputs:**
- Structured markdown documentation
- Git repository with wiki content
- GitHub wiki pages (when configured)

**External Dependencies:**
- AI Agent SDK for natural language processing
- Git for version control operations
- GitHub API for wiki publishing

## Design Principles

- **Modularity**: Clear separation between analysis, generation, and storage concerns
- **Extensibility**: Pluggable storage backends and customizable prompt templates
- **Automation**: End-to-end pipeline requiring minimal manual intervention
- **AI-Powered**: Leverages large language models for intelligent code analysis and documentation generation
- **Self-Documenting**: The system documents itself, serving as a reference implementation
