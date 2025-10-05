# Home

root/
  README.md, ARCHITECTURE.md, AGENTS.md
  .env.agent, .env                 # sample and local environment files
  backlog/                         # planning and TODO tracking
    MY_TODO.md, TODO.md
  src/                             # TypeScript source (ES modules, strict mode)
    config.ts
    index.ts
    repo-crawler.ts
    wiki-generator.ts
    mock-agent-sdk.ts
    query-factory.ts
    prompts/
      *.md prompt templates
      prompt-loader.ts
    github/
      git-repository-manager.ts
      github-wiki-writer.ts
  .wiki/                           # generated wiki output (default local target)
  .wiki.ao/                        # alternate wiki workspace used by test-mode script
  dist/                            # build output (created by `npm run build`)
  test-mode.sh                     # helper script to launch in TEST_MODE
  tsconfig.json, package.json
