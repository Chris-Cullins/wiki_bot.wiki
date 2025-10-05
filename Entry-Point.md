# Entry Point

## Running with Agent SDK

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export WIKI_REPO_URL=https://github.com/user/repo.wiki.git
export WIKI_REPO_MODE=incremental
npm run build
npm start
```

### Running with Claude CLI

```bash
export LLM_PROVIDER=claude-cli
export WIKI_REPO_URL=https://github.com/user/repo.wiki.git
npm run build
npm start
```

### Development Mode

```bash
export TEST_MODE=true
export REPO_PATH=/path/to/local/repo
npm run dev
```

### Enabling Incremental Updates

```bash
export INCREMENTAL_DOCS=true
export WIKI_REPO_MODE=incremental
npm run build
npm start
