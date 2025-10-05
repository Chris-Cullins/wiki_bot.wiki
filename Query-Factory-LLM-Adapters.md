// Bootstrapping the query function (src/index.ts)
const config = loadConfig();
const queryFn = createQueryFunction(config);
const wikiGenerator = new WikiGenerator(queryFn, config);

// Generating a document with the provider-agnostic query (src/wiki-generator.ts)
const prompt = await loadPrompt('generate-architectural-overview', { structureText, existingDoc: '' });
const response = await wikiGenerator.generateArchitecturalOverview(repoStructure);

// Enabling mock mode for tests
process.env.TEST_MODE = 'true';
const mockConfig = loadConfig();        // apiKey defaults to test-mode key
const mockQueryFn = createQueryFunction(mockConfig); // returns createMockQuery()
