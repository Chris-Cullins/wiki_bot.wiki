I'll analyze the repository structure and existing documentation to generate a comprehensive Home page.```markdown
# Wiki Bot

**AI-powered documentation generator that automatically creates comprehensive GitHub wiki documentation for your codebase**

---

## Overview

Wiki Bot is an intelligent documentation system that leverages the Anthropic Claude Agent SDK to analyze your repository and generate high-quality, structured wiki pages. It crawls your codebase, identifies architectural patterns, and creates comprehensive documentation that helps developers understand and contribute to your project more effectively.

The tool operates through a multi-phase workflow that systematically documents your repository—from high-level architectural overviews to detailed component-level documentation.

---

## Key Features

### 🤖 Automated Documentation Generation
Analyzes your entire codebase and generates structured, comprehensive wiki pages without manual intervention.

### 🏗️ Architectural Analysis
Identifies key architectural patterns, areas, and design decisions within your codebase, creating a clear picture of how your system is organized.

### 🔍 Intelligent File Mapping
Maps source files to relevant documentation sections, ensuring accurate and contextual documentation coverage.

### 📊 Multi-Phase Workflow
Follows a systematic approach through repository crawling, home page generation, architectural analysis, and detailed area documentation.

### ⚡ Real-time Streaming
Uses Claude's streaming API for real-time documentation generation with immediate feedback during the process.

### 🔄 CI/CD Integration (Planned)
Future support for automated documentation updates via git diffs, PR documentation review gates, and incremental wiki updates.

---

## Architecture Summary

Wiki Bot follows a **phased pipeline architecture** with distinct layers:

1. **Data Gathering Layer**: Repository crawler that builds a hierarchical file structure
2. **Intelligence Layer**: Claude Agent SDK orchestrates AI-driven documentation generation
3. **Prompt System**: Template-based prompt management with variable injection
4. **Storage Layer**: Git-based wiki persistence and version control

### Workflow Phases

```
Repository → Home Page → Architectural → Area Extraction → Detailed
Crawling     Generation   Analysis        & Mapping        Documentation
```

Each phase builds upon the previous, creating progressively more detailed and comprehensive documentation.

---

## Documentation Sections

Explore the complete documentation:

- **[Architecture](Architecture)** - Detailed architectural patterns, component interactions, and design decisions
- **[Configuration Management](Configuration-Management)** - Environment setup, API keys, and configuration options
- **[Data Processing](Data-Processing)** - Repository crawling and file structure analysis
- **[API Integration](API-Integration)** - Claude Agent SDK integration and streaming responses
- **[Storage Layer](Storage-Layer)** - Git repository management and wiki persistence
- **[Utilities](Utilities)** - Prompt loading system and helper functions

---

## Quick Start

### Installation

```bash
git clone <your-repo-url>
cd wiki_bot
npm install
npm run build
```

### Configuration

Create a `.env` file with your Anthropic API credentials:

```bash
ANTHROPIC_API_KEY=your_api_key_here
REPO_PATH=/path/to/your/repository
REPO_URL=https://github.com/username/repo
```

### Run

```bash
npm run dev    # Development mode
npm start      # Production mode
```

---

## Technology Stack

- **TypeScript** - Strict mode enabled for type safety
- **Claude Agent SDK** - AI-powered documentation generation
- **Node.js** - Runtime environment with ES Modules
- **Git** - Wiki storage and version control

---

## Project Status

### ✅ Phase 1 (Complete)
- Core wiki generation
- Repository crawling
- Home page generation
- Architectural analysis
- Per-area documentation

### 🚧 Phase 2 (In Progress)
- GitHub wiki API integration
- Documentation storage and updates

### 📋 Phase 3 (Planned)
- CI/CD integration
- Incremental updates from git diffs
- PR documentation review gates
- Automated quality checks

---

## Contributing

Wiki Bot is designed to be extensible. To add new documentation phases or customize prompts:

1. Add prompt templates in `src/prompts/`
2. Extend the `WikiGenerator` class in `src/wiki-generator.ts`
3. Update the workflow in `src/index.ts`

---

## License

MIT License - See [LICENSE](LICENSE) for details

---

**Note:** This project is currently in development. Features and documentation are actively evolving.
```
