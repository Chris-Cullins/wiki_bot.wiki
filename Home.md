# Home

git clone <repository-url>
   cd wiki_bot
   npm install
   ```

2. Configure environment variables by copying the example file:
   ```bash
   cp .env.example .env
   ```

3. Edit `.env` to add your Anthropic API key and target repository details:
   ```bash
   ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxx
   REPO_PATH=/path/to/your/repository
   GITHUB_WIKI_URL=https://github.com/username/repo.wiki.git
   ```

4. Build and run the project:
   ```bash
   npm run build
   npm start
   ```
   
   Or use development mode for live reloading:
   ```bash
   npm run dev
