# Architecture

## Output Boundaries
- Generated wiki pages (`.wiki/` and `.wiki.ao/` directories)
- Git commits and pushes to wiki repository
- Console logging and status updates

### External System Integrations
- **AI Model APIs**: Claude or other LLM providers for content generation
- **Git/GitHub**: Repository management and wiki publishing
- **File System**: Source repository reading and wiki content writing

## Architecture Diagram

```mermaid
flowchart TD
    CLI[CLI Entry<br/>index.ts] --> Config[Configuration<br/>config.ts]
    CLI --> Crawler[Repository Crawler<br/>repo-crawler.ts]
    
    Crawler --> WikiGen[Wiki Generator<br/>wiki-generator.ts]
    
    PromptLoader[Prompt Loader<br/>prompt-loader.ts] --> Prompts[(Prompt Templates<br/>prompts/)]
    PromptLoader --> QueryFactory[Query Factory<br/>query-factory.ts]
    
    QueryFactory --> WikiGen
    
    WikiGen --> AIModel[AI Model Interface<br/>mock-agent-sdk.ts]
    AIModel --> LLM[External LLM API<br/>Claude/OpenAI]
    
    WikiGen --> GitMgr[Git Repository Manager<br/>git-repository-manager.ts]
    GitMgr --> WikiWriter[GitHub Wiki Writer<br/>github-wiki-writer.ts]
    
    WikiWriter --> WikiOutput[(.wiki/<br/>.wiki.ao/)]
    WikiWriter --> GitHub[GitHub Wiki<br/>Remote Repository]
    
    Config -.-> WikiGen
    Config -.-> AIModel
    
    style CLI fill:#e1f5ff
    style WikiGen fill:#fff4e1
    style LLM fill:#ffe1f5
    style GitHub fill:#e1ffe1
    style WikiOutput fill:#e1ffe1
