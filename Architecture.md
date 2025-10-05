# Architecture

graph TD
    CLI[CLI Entry Point] --> Config[Configuration Manager]
    CLI --> Crawler[Repository Crawler]
    Crawler --> Generator[Wiki Generator]
    Config --> Generator
    Generator --> Prompts[Prompt Loader]
    Generator --> LLM[Anthropic Claude API]
    Prompts --> LLM
    LLM --> GitMgr[Git Repository Manager]
    GitMgr --> Worktree[Git Worktree]
    Worktree --> GitHub[GitHub Wiki]
