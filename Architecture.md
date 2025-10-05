# Architecture

graph TD
    CLI[CLI Entry] --> Config[Configuration]
    CLI --> WikiGen[Wiki Generator]
    WikiGen --> Crawler[Repository Crawler]
    WikiGen --> QueryFactory[Query Factory]
    QueryFactory --> PromptLoader[Prompt Loader]
    QueryFactory --> AgentSDK[Agent SDK / Claude API]
    AgentSDK --> WikiWriter[GitHub Wiki Writer]
    Crawler --> QueryFactory
    WikiWriter --> GitMgr[Git Repository Manager]
    GitMgr --> Worktree[Git Worktrees]
    Worktree --> WikiRepo[GitHub Wiki Repository]
    Config --> WikiGen
