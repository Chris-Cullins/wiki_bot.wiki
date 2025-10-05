┌─────────────┐
│  index.ts   │  Entry Point & Orchestration
└──────┬──────┘
       │
       ├─────→ ┌──────────────────┐
       │       │  config.ts       │  Configuration
       │       └──────────────────┘
       │
       ├─────→ ┌──────────────────┐
       │       │ repo-crawler.ts  │  Repository Analysis
       │       └──────────────────┘
       │
       ├─────→ ┌──────────────────────────┐
       │       │  wiki-generator.ts       │  Documentation Generation
       │       └───────────┬──────────────┘
       │                   │
       │                   ├─────→ ┌─────────────────────┐
       │                   │       │  prompts/*.md       │  Prompt Templates
       │                   │       │  prompt-loader.ts   │
       │                   │       └─────────────────────┘
       │                   │
       │                   └─────→ ┌─────────────────────────────┐
       │                           │  mock-agent-sdk.ts          │  AI/LLM Interface
       │                           └─────────────────────────────┘
       │
       └─────→ ┌──────────────────────────────────┐
               │  wiki-storage/                   │  Storage Layer
               │  - git-repository-manager.ts     │
               │  - github-wiki-writer.ts         │
               └──────────────┬───────────────────┘
                              │
                              ▼
                         ┌─────────┐
                         │ .wiki/  │  Output Documentation
                         └─────────┘
