# Prompt Loader & Templates

## Multi-Variable Injection

```typescript
const homePagePrompt = await loadPrompt('generate-home-page', {
  structureText: directoryTree,
  projectName: 'MyApp',
  version: '1.0.0'
});
```

### Typical Workflow Integration

```typescript
// 1. Generate initial architecture overview
const overviewPrompt = await loadPrompt('generate-architectural-overview', {
  structureText: getRepoStructure()
});
const architectureContent = await llm.generate(overviewPrompt);

// 2. Extract areas from overview
const extractPrompt = await loadPrompt('extract-architectural-areas', {
  architecturalOverview: architectureContent
});
const areas = JSON.parse(await llm.generate(extractPrompt));

// 3. Document each area
for (const area of areas) {
  const files = await identifyRelevantFiles(area);
  const areaPrompt = await loadPrompt('generate-area-documentation', {
    area,
    fileContentText: await loadFileContents(files)
  });
  await generateWikiPage(area, areaPrompt);
}
