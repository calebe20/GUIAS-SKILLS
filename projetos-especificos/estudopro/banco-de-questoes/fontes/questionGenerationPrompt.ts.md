# questionGenerationPrompt.ts

Arquivo original `src/utils/adaptive/questionGenerationPrompt.ts`.

````typescript
import type { CanonicalComponentRole } from '../../types/adaptive.ts';
import { filterClassifiableCatalogComponents } from './componentKeyNormalization.ts';
import { MANUAL_QUESTION_PROMPT_TEMPLATE } from './manualQuestionPromptTemplate.ts';

export type BuildAdaptiveQuestionGenerationPromptInput = {
  documentText: string;
  limit?: number;
  catalogComponents?: { key: string; name: string; role?: CanonicalComponentRole; synonyms?: string[] }[];
  /**
   * tag_optional (padrão): classifica com keys da lista; se nenhuma servir, [].
   * required_focus: gera questões apenas dos componentes listados e exige ao menos uma key.
   */
  componentCoverageMode?: 'tag_optional' | 'required_focus';
  randomSeed?: number;
  /** Exige que a resposta copiada manualmente venha inteira em um único bloco de código JSON. */
  wrapOutputInJsonCodeBlock?: boolean;
};

export const RAW_JSON_OUTPUT_INSTRUCTION = 'Ja coloque o output final diretamente no formato JSON pedido.';
export const JSON_CODE_BLOCK_OUTPUT_INSTRUCTION = 'Coloque TODO o output final dentro de um único bloco de código Markdown identificado como json. Comece a resposta com ```json e termine com ```. Não escreva absolutamente nada antes ou depois desse bloco. Dentro dele, retorne somente o JSON válido pedido.';

export function putPromptInstructionFirst(prompt: string, instruction: string): string {
  const normalizedPrompt = prompt
    .split(`${instruction}\n\n`).join('')
    .split(instruction).join('')
    .trimStart();
  return `${instruction}\n\n${normalizedPrompt}`;
}

function replaceToken(source: string, token: string, value: string): string {
  return source.split(token).join(value);
}

function normalizeNonNegativeInteger(value: number, fallback: number): number {
  return Number.isFinite(value) && value >= 0 ? Math.floor(value) : fallback;
}

function buildRequiredFocusInstruction(): string {
  return `FOCO OBRIGATÓRIO — COMPONENTES CANÔNICOS-ALVO

Esta seção existe somente porque este lote foi solicitado pelo fluxo de reforço de componentes e prevalece sobre a possibilidade geral de usar \`"components": []\`.

- Gere questões EXCLUSIVAMENTE sobre os componentes aprovados apresentados na entrada.
- Cada questão deve ter como objeto central uma das chaves listadas ou uma combinação estreita de duas ou três chaves indispensáveis ao mesmo julgamento.
- Em todas as questões, \`"components"\` deve conter de uma a três chaves da lista. Nunca use \`"components": []\`.
- Distribua o lote entre os componentes-alvo antes de repetir um componente, quando o material e a quantidade permitirem.
- Não gere questão cujo foco principal esteja fora desses componentes, mesmo que o texto-base mencione tema vizinho.
- Se o material não sustentar o lote inteiro dentro desses componentes, retorne \`{ "questions": [] }\` em vez de gerar outro assunto.`;
}

export function buildAdaptiveQuestionGenerationPrompt({
  documentText,
  limit = 10,
  catalogComponents = [],
  componentCoverageMode = 'tag_optional',
  randomSeed = Math.floor(Math.random() * 10000),
  wrapOutputInJsonCodeBlock = false,
}: BuildAdaptiveQuestionGenerationPromptInput): string {
  const normalizedLimit = Math.max(1, normalizeNonNegativeInteger(limit, 10));
  const normalizedSeed = normalizeNonNegativeInteger(randomSeed, 0);
  const classifiableCatalogComponents = filterClassifiableCatalogComponents(catalogComponents);
  const componentLines = classifiableCatalogComponents
    .map(component => `${component.key}: ${component.name}`)
    .join('\n');
  const componentsInput = componentLines || 'NENHUM';
  const textSnippet = documentText.trim().slice(0, 50000) || '[MATERIAL BASE AUSENTE — NÃO GERE QUESTÕES.]';

  let prompt = MANUAL_QUESTION_PROMPT_TEMPLATE;
  prompt = replaceToken(prompt, '{{QUANTIDADE}}', String(normalizedLimit));
  prompt = replaceToken(prompt, '{{LOTE}}', String(normalizedSeed));
  const wrongCount = normalizedLimit % 2 === 0 || normalizedSeed % 2 === 0
    ? Math.floor(normalizedLimit / 2)
    : Math.ceil(normalizedLimit / 2);
  prompt = replaceToken(prompt, '{{CERTAS}}', String(normalizedLimit - wrongCount));
  prompt = replaceToken(prompt, '{{ERRADAS}}', String(wrongCount));
  prompt = replaceToken(prompt, '{{COMPONENTES_CANONICOS}}', componentsInput);
  prompt = replaceToken(prompt, '{{TEXTO_BASE}}', textSnippet);

  if (componentCoverageMode === 'required_focus' && classifiableCatalogComponents.length > 0) {
    prompt = prompt.replace(
      '\n# PLANEJAMENTO INTERNO OBRIGATÓRIO',
      `\n${buildRequiredFocusInstruction()}\n\n# PLANEJAMENTO INTERNO OBRIGATÓRIO`
    );
  }

  if (!wrapOutputInJsonCodeBlock) {
    prompt = prompt
      .replace('- Retorne TODO o resultado final dentro de um único bloco de código Markdown identificado como `json`.', '- Retorne SOMENTE JSON puro e válido.')
      .replace('- Comece a resposta exatamente com três crases seguidas de `json` e termine com três crases. Não escreva nada antes ou depois desse bloco.', '- Não use cercas Markdown, crases, rótulo `json`, introdução, conclusão ou qualquer texto fora do objeto.')
      .replace('- Todo o JSON, da primeira chave `{` até a última chave `}`, deve permanecer dentro desse mesmo bloco. Não o divida em vários blocos.', '- O primeiro caractere da resposta deve ser `{` e o último deve ser `}`.');
  }

  return prompt;
}
````
