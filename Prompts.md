import { loadPrompt } from './prompts/prompt-loader.js';

async function buildHomePrompt(structureText: string) {
  const prompt = await loadPrompt('generate-home-page', { structureText });
  // Pass `prompt` to the Claude Agent query pipeline
  return prompt;
}

async function updateAreaDoc(area: string, fileContentText: string, existingDoc: string) {
  return loadPrompt('update-area-documentation', {
    area,
    fileContentText,
    existingDoc,
  });
}
