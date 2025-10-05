# Wiki Generator

## Generating a Complete Wiki
```typescript
import { RepoCrawler } from './repo-crawler.js';
import { GitHubWikiWriter } from './github/github-wiki-writer.js';

// Crawl repository
const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl('/path/to/repo');
const filePaths = crawler.getFilePaths(repoStructure);

// Generate documentation
const homePage = await generator.generateHomePage(repoStructure);
const archOverview = await generator.generateArchitecturalOverview(repoStructure);
const areas = await generator.extractArchitecturalAreas(archOverview);

const docs = new Map<string, string>();
docs.set('Home', homePage);
docs.set('Architecture', archOverview);

// Document each area
for (const area of areas) {
  const relevantFiles = await generator.identifyRelevantFiles(
    area,
    filePaths,
    repoStructure
  );
  const areaDoc = await generator.generateAreaDocumentation(area, relevantFiles);
  docs.set(area, areaDoc);
}

// Persist to GitHub wiki
const writer = new GitHubWikiWriter({
  wikiRepoUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
});

await writer.writeDocumentation(docs);
```

### Using Custom Prompts
```typescript
import { loadPrompt } from './prompt-loader.js';

const prompt = await loadPrompt('generate-area-documentation', {
  area: 'Authentication',
  fileContentText: '--- src/auth.ts ---\n...',
  existingDoc: '# Authentication\n...',
});
```

### Working with Git Repository Manager
```typescript
import { GitRepositoryManager } from './github/git-repository-manager.js';

const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/user/repo.wiki.git',
  localPath: '.wiki',
  token: process.env.GITHUB_TOKEN,
  branch: 'master',
  mode: 'incremental',
  shallow: true,
});

await manager.prepare();
const status = await manager.status();
console.log(`Branch: ${status.branch}, Clean: ${status.clean}`);
