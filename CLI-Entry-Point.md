# Set API key
export ANTHROPIC_API_KEY=sk-ant-...

# Set wiki repository URL
export GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git

# Run from within the repository you want to document
npm start
```

### Test Mode (No API Calls)

```bash
# Enable test mode
export TEST_MODE=true

# Set wiki URL
export WIKI_REPO_URL=https://github.com/username/repo.wiki.git

# Run
npm start

# Or use the convenience script
./test-mode.sh
```

### Custom Repository Path

```bash
# Document a different repository
export REPO_PATH=/path/to/other/repo
export ANTHROPIC_API_KEY=sk-ant-...
export GITHUB_WIKI_URL=https://github.com/username/other-repo.wiki.git

npm start
```

### Development Mode with Live Reload

```bash
# Run with tsx for faster iteration
npm run dev
```

### Fresh Wiki Clone Mode

```bash
# Always start with a fresh wiki clone
export WIKI_REPO_MODE=fresh
export GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git

npm start
```

### Custom API Base URL

```bash
# Use a custom Anthropic API endpoint
export ANTHROPIC_BASE_URL=https://custom-proxy.example.com
export ANTHROPIC_API_KEY=sk-ant-...

npm start
