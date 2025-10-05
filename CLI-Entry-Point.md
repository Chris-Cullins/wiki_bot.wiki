# CLI Entry Point

## Either variable name works
export GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
# or
export WIKI_REPO_URL=https://github.com/username/repo.wiki.git
```

Optional extras for wiki publishing:
- `GITHUB_TOKEN` or `GH_TOKEN` for authenticated pushes.
- `GITHUB_WIKI_BRANCH` to override the default wiki branch.
- `GITHUB_WIKI_PATH` / `WIKI_REPO_PATH` for a custom local checkout directory (defaults to `<repo>/.wiki`).
- `GITHUB_WIKI_COMMIT_MESSAGE` for custom commit messages.
- `WIKI_REPO_SHALLOW=true` for shallow clones.
- `WIKI_REPO_MODE` (`fresh`, `incremental`, or `reuse-or-clone`) to control how the wiki checkout is managed.

### Repository Configuration
- `REPO_PATH` - Path to the local repository to document (defaults to `process.cwd()`)
- `REPO_URL` - Canonical GitHub repository URL for metadata

### Authentication
- `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` - Required for `agent-sdk` provider (not required for `codex-cli` or when using `TEST_MODE=true`)

## Run from within the repository you want to document

```bash
# Production build (requires `npm run build` first)
npm start

# Target a specific repository without changing directories
export REPO_PATH=/path/to/repo
npm start
```

The CLI defaults to `process.cwd()` when `REPO_PATH` is unset. Set `REPO_URL` for metadata about the canonical GitHub repository when available.

## LLM Provider Selection

```bash
# Defaults to agent-sdk if unset
export LLM_PROVIDER=agent-sdk   # Uses Anthropic Agent SDK streaming API
export LLM_PROVIDER=claude-cli  # Executes the Claude CLI (`claude -p`)
export LLM_PROVIDER=codex-cli   # Executes the Codex CLI (`codex exec`)
```

The LLM provider determines which AI service powers prompt execution during documentation generation. When using `codex-cli`, no Anthropic API key is required.

Accepted aliases:
- `agent-sdk`, `anthropic` → Uses Agent SDK
- `claude-cli`, `claude` → Uses Claude CLI
- `codex-cli`, `codex` → Uses Codex CLI

## Test Mode (No API Calls)

```bash
export TEST_MODE=true
export WIKI_REPO_URL=https://github.com/username/repo.wiki.git
npm start

# Convenience script (uses the repo's own wiki with a fresh clone)
./test-mode.sh
```

`TEST_MODE=true` routes all LLM calls through the in-repo mock adapter, so no Anthropic credentials are required and no API usage occurs.

## Custom Repository Path

```bash
export REPO_PATH=/path/to/other/repo
export REPO_URL=https://github.com/username/other-repo
export GITHUB_WIKI_URL=https://github.com/username/other-repo.wiki.git
npm start
```

This allows documenting another checkout while running the CLI from the Wiki Bot project.

## Development Mode with Live Reload

```bash
npm run dev
```

Runs `src/index.ts` with `tsx`, enabling faster iteration without a build step. Environment variables behave the same as in production mode.

## Fresh Wiki Clone Mode

```bash
export WIKI_REPO_MODE=fresh
export GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
npm start
```

Forces a fresh clone of the wiki before each run. Use `WIKI_REPO_MODE=incremental` to reuse existing pages during iterative runs or `WIKI_REPO_MODE=reuse-or-clone` to reuse the existing repository without updates.

## Custom API Base URL

```bash
export ANTHROPIC_BASE_URL=https://custom-proxy.example.com
export ANTHROPIC_API_KEY=sk-ant-...
npm start
```

Overrides the Anthropic endpoint when routing through a proxy. Only applies when using `agent-sdk` as the LLM provider.

## Incremental Documentation

To merge updates into existing wiki pages, enable incremental mode:

```bash
export INCREMENTAL_DOCS=true
npm start
