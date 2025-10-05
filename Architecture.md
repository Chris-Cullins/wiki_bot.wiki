# Architecture

graph TD
    CLI[CLI Entry Point] --> Config[Configuration Manager]
    CLI --> Crawler[Repository Crawler]
    CLI --> WikiGen[Wiki Generator]
    
    Config --> QueryFactory[Query Factory]
    Crawler --> WikiGen
    
    WikiGen --> PromptLoader[Prompt Loader]
    WikiGen --> QueryFactory
    WikiGen --> GitManager[Git Repository Manager]
    
    QueryFactory --> LLM[LLM Providers]
    LLM --> Anthropic[Anthropic Claude]
    LLM --> OpenAI[OpenAI]
    LLM --> CLIProvider[CLI Provider]
    
    PromptLoader --> Prompts[Prompt Templates]
    
    GitManager --> WikiWriter[GitHub Wiki Writer]
    WikiWriter --> WikiRepo[.wiki Directory]
    
    WikiGen --> WikiRepo
