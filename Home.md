# Home

root/
  README.md, ARCHITECTURE.md, AGENTS.md
  .env.agent, .env                 # sample and local environment files
  .gitignore
  backlog/                         # planning and TODO tracking
    MY_TODO.md, TODO.md
  src/                             # TypeScript source (ES modules, strict mode)
    config.ts
    index.ts
    repo-crawler.ts
    wiki-generator.ts
    mock-agent-sdk.ts
    query-factory.ts
    prompt-loader.ts
    prompts/
      extract-architectural-areas.md
      generate-architectural-overview.md
      generate-area-documentation.md
      generate-home-page.md
      identify-relevant-files.md
      update-architectural-overview.md
      update-area-documentation.md
      update-home-page.md
    github/
      git-repository-manager.ts
      github-wiki-writer.ts
  .wiki/                           # generated wiki output (default local target)
  .wiki.ao/                        # alternate wiki workspace used by test-mode script
  test-mode.sh                     # helper script to launch in TEST_MODE
  dist/                            # build output (created by `npm run build`)
  package.json, package-lock.json
  tsconfig.json
