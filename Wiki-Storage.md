// Production-style incremental updates
const writer = new GitHubWikiWriter({
  wikiRepoUrl: process.env.WIKI_URL!,
  localPath: './.wiki-cache',
  token: process.env.GITHUB_TOKEN,
  commitMessage: `Docs: ${new Date().toISOString()}`,
  mode: 'incremental',
  shallow: true,
});

await writer.writeDocumentation(new Map([
  ['Home', generatedHomeMarkdown],
  ['Architecture', generatedArchitectureMarkdown],
  ['Storage Layer', storageLayerMarkdown],
]));
```

```typescript
// Manual git control with custom operations
const manager = new GitRepositoryManager({
  remoteUrl: 'https://github.com/org/project.wiki.git',
  localPath: '/tmp/wiki',
  token: process.env.GITHUB_TOKEN,
  mode: 'fresh',
});

await manager.prepare();
const status = await manager.status();
console.log(`Branch ${status.branch}, clean=${status.clean}`);

/// ...edit markdown files manually...

if (await manager.commit('Update wiki pages')) {
  await manager.push();
}
```

```typescript
// Incremental documentation edit that reads existing page content
const writer = new GitHubWikiWriter({ /* config */ });
const existing = await writer.readPage('Architecture');
const updated = mergeNewSections(existing ?? '', newSections);

await writer.writeDocumentation(new Map([
  ['Architecture', updated],
  ['Home', latestHome],
]));
