const crawler = new RepoCrawler();
const repoStructure = await crawler.crawl(repoPath);
const filePaths = crawler.getFilePaths(repoStructure);

const config = loadConfig();
const query = createQueryFunction(config);
const wikiGenerator = new WikiGenerator(query, config);

const home = await wikiGenerator.generateHomePage(repoStructure);
const architecture = await wikiGenerator.generateArchitecturalOverview(repoStructure);
const areas = await wikiGenerator.extractArchitecturalAreas(architecture);

for (const area of areas) {
  const relevant = await wikiGenerator.identifyRelevantFiles(area, filePaths, repoStructure);
  if (!relevant.length) continue;
  const page = await wikiGenerator.generateAreaDocumentation(area, relevant);
  // Persist page with GitHubWikiWriter or another storage layer
}
