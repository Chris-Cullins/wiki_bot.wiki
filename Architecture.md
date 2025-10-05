# Architecture


## Summary
_TODO: Provide an architectural summary._

## Architectural Pattern
- **Style**: TODO
- **Key Technologies**: TODO

## Key Directories
- `src/`: TODO

## Architectural Areas
- **Area** — TODO

## Component Interactions
- TODO

## Data Flow
- TODO

## Diagram

```mermaid
graph TD
    Entry[index.ts] --> Crawler[RepoCrawler]
    Entry --> QueryFactory[createQueryFunction]
    Entry --> WikiGen[WikiGenerator]
    Entry --> WikiWriter[GitHubWikiWriter]
    
    Crawler --> FileTree[FileNode Tree]
    FileTree --> WikiGen
    
    QueryFactory --> AgentSDK[Anthropic Agent SDK]
    QueryFactory --> ClaudeCLI[Claude CLI Adapter]
    QueryFactory --> CodexCLI[Codex CLI Adapter]
    
    WikiGen --> PromptLoader[loadPrompt]
    PromptLoader --> Templates[src/prompts/*.md]
    
    WikiGen --> QueryFn[Query Function]
    QueryFn --> AgentSDK
    QueryFn --> ClaudeCLI
    QueryFn --> CodexCLI
    
    WikiGen --> Docs[Documentation Map]
    Docs --> WikiWriter
    
    WikiWriter --> GitRepoMgr[GitRepositoryManager]
    GitRepoMgr --> LocalWiki[.wiki/ Local Clone]
    LocalWiki --> RemoteWiki[GitHub Wiki Remote]
```
