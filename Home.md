# Home

npm install
   ```

2. Copy `.env.example` to `.env` and configure your environment:
   ```bash
   cp .env.example .env
   ```

3. Set required environment variables (at minimum `ANTHROPIC_API_KEY` or configure `LLM_PROVIDER` for CLI tools)

4. Build the project:
   ```bash
   npm run build
   ```

5. Run in development mode:
   ```bash
   npm run dev
   ```

6. Or run the compiled version:
   ```bash
   npm start
