# Architecture

## System Boundaries

**Input Boundaries:**
- Local repository file system (source code to analyze)
- Environment configuration (`.env`, `.env.agent`)
- Prompt templates (`/src/prompts/*.md`)

**Output Boundaries:**
- GitHub wiki repository (`.wiki/` worktree)
- Generated documentation pages (Markdown files)

**External Dependencies:**
- LLM API (Claude or other providers via agent SDK)
- GitHub API (for wiki management)
- Git operations (worktree management)

## Architecture Diagram

```mermaid
flowchart TD
    CLI[CLI Entry<br/>index.ts] --> Config[Configuration<br/>config.ts]
    CLI --> WikiGen[Wiki Generator<br/>wiki-generator.ts]
    
    WikiGen --> Crawler[Repository Crawler<br/>repo-crawler.ts]
    WikiGen --> QueryFactory[Query Factory<br/>query-factory.ts]
    
    Crawler --> |File Structure| QueryFactory
    
    PromptLoader[Prompt Loader<br/>prompt-loader.ts] --> |Templates| QueryFactory
    Prompts[(Prompt Templates<br/>/prompts/*.md)] --> PromptLoader
    
    QueryFactory --> Agent[Agent SDK<br/>mock-agent-sdk.ts]
    Agent --> |LLM API Calls| LLM{LLM Provider<br/>Claude/OpenAI}
    
    LLM --> |Generated Content| WikiWriter[GitHub Wiki Writer<br/>github-wiki-writer.ts]
    WikiWriter --> GitMgr[Git Repository Manager<br/>git-repository-manager.ts]
    
    GitMgr --> Wiki[(.wiki/<br/>GitHub Wiki Repository)]
    
    Repo[(Target Repository<br/>Source Code)] --> Crawler
    
    style CLI fill:#e1f5ff
    style WikiGen fill:#e1f5ff
    style Crawler fill:#fff4e1
    style QueryFactory fill:#fff4e1
    style Agent fill:#f0e1ff
    style WikiWriter fill:#e1ffe1
    style GitMgr fill:#e1ffe1
    style Prompts fill:#f5f5f5
    style Wiki fill:#f5f5f5
    style Repo fill:#f5f5f5
    style LLM fill:#ffe1e1
