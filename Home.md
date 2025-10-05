## Quick Start
1. Install dependencies: `npm install`
2. Configure environment variables:
   - Create a `.env` file (use `.env.agent` as a reference, but remove any sample secrets).
   - Provide either `ANTHROPIC_API_KEY` or set `TEST_MODE=true`.
   - Optional: `LLM_PROVIDER=agent-sdk|claude-cli|codex-cli`, `REPO_PATH`, `GITHUB_WIKI_URL`, `INCREMENTAL_DOCS=true`, `WIKI_REPO_MODE`.
3. Build and run:
   ```bash
   npm run build
   npm start            # runs compiled output
   npm run dev          # tsx dev mode with live reload
   npm run type-check   # strict TypeScript verification
