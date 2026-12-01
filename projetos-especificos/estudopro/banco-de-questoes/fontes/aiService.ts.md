# aiService.ts

Arquivo original `src/services/aiService.ts`.

```typescript
import { getAI, getGenerativeModel, GoogleAIBackend } from 'firebase/ai';
import { getFunctions, httpsCallable } from 'firebase/functions';
import app from '@/lib/firebase/config';
import { formatAiModelName } from '@/utils/adaptive/aiSourceDisplay';
import { extractAndParseJson } from '@/utils/adaptive/aiValidation';

/**
 * Serviço de IA para análise de flashcards usando Firebase AI Logic (Gemini)
 * Usa as credenciais do Firebase automaticamente - sem necessidade de API key separada
 */

// Inicializa o Firebase AI com backend Google AI
const ai = getAI(app, { backend: new GoogleAIBackend() });
const functions = getFunctions(app);

const FIREBASE_AI_MODEL = (import.meta as any).env.VITE_GEMINI_MODEL || 'gemini-2.5-flash';
const DEFAULT_OPENROUTER_MODEL = 'z-ai/glm-5';

// Modelo Gemini configurado para o Firebase AI Logic
const model = getGenerativeModel(ai, { model: FIREBASE_AI_MODEL });

type AIProvider = 'firebase' | 'openrouter' | 'auto';
type ConcreteAIProvider = Exclude<AIProvider, 'auto'>;

function parseAIProvider(value: unknown): AIProvider | null {
    const provider = String(value || '').toLowerCase();
    if (provider === 'firebase' || provider === 'openrouter' || provider === 'auto') {
        return provider;
    }
    return null;
}

function getAIProvider(): AIProvider {
    return parseAIProvider((import.meta as any).env.VITE_AI_PROVIDER) || 'auto';
}

function getAIProviderFromEnv(envName: string, fallback: AIProvider): AIProvider {
    return parseAIProvider((import.meta as any).env[envName]) || fallback;
}

function getImportAIProvider(): AIProvider {
    return getAIProviderFromEnv('VITE_AI_PROVIDER_IMPORT', getAIProvider());
}

function getQuestionsAIProvider(): AIProvider {
    return getAIProviderFromEnv('VITE_AI_PROVIDER_QUESTIONS', getAIProvider());
}

function shouldUseOpenRouterForAuto(): boolean {
    return String((import.meta as any).env.VITE_OPENROUTER_BACKEND || '').toLowerCase() === 'true';
}

function getOpenRouterModel(): string {
    return (import.meta as any).env.VITE_OPENROUTER_MODEL || DEFAULT_OPENROUTER_MODEL;
}

function getFirebaseAISourceLabel(): string {
    return `Firebase AI Logic - ${formatAiModelName(FIREBASE_AI_MODEL)}`;
}

function getOpenRouterAISourceLabel(): string {
    return `OpenRouter - ${formatAiModelName(getOpenRouterModel())}`;
}

function getConfiguredAISourceLabel(provider: AIProvider): string {
    if (provider === 'openrouter') return getOpenRouterAISourceLabel();
    if (provider === 'auto' && shouldUseOpenRouterForAuto()) return getOpenRouterAISourceLabel();
    return getFirebaseAISourceLabel();
}

function normalizeAIError(error: any): Error {
    const message = String(error?.message || error || '');
    const lowerMessage = message.toLowerCase();

    if (
        lowerMessage.includes('firebasevertexai') ||
        lowerMessage.includes('referer') ||
        lowerMessage.includes('referrer') ||
        (lowerMessage.includes('403') && lowerMessage.includes('blocked'))
    ) {
        return new Error('Firebase AI bloqueou a requisição por restrição de domínio/referer. Configure o domínio no Firebase/Google Cloud ou use uma chave OpenRouter válida.');
    }

    return error instanceof Error ? error : new Error(message || 'Erro ao chamar a IA.');
}

function isFirebaseRefererBlockedError(error: Error): boolean {
    const message = error.message.toLowerCase();
    return message.includes('firebase ai bloqueou') || message.includes('referer') || message.includes('referrer');
}

async function callOpenRouterWithSource(prompt: string, temperature: number): Promise<{ text: string; aiSource: string; aiProvider: ConcreteAIProvider }> {
    const openRouterModel = getOpenRouterModel();
    const callable = httpsCallable<
        { prompt: string; temperature: number; model?: string },
        { text?: string }
    >(functions, 'openRouterChat');

    const result = await callable({
        prompt,
        temperature,
        model: openRouterModel
    });

    const content = result.data?.text;
    if (!content || typeof content !== 'string') {
        throw new Error('OpenRouter retornou uma resposta vazia.');
    }
    return {
        text: content,
        aiSource: getOpenRouterAISourceLabel(),
        aiProvider: 'openrouter'
    };
}

async function callConfiguredAIWithSource(
    prompt: string,
    temperature: number = 0.2,
    provider: AIProvider = getAIProvider()
): Promise<{ text: string; aiSource: string; aiProvider: ConcreteAIProvider }> {
    if (provider === 'openrouter') {
        return callOpenRouterWithSource(prompt, temperature);
    }

    if (provider === 'auto' && shouldUseOpenRouterForAuto()) {
        return callOpenRouterWithSource(prompt, temperature);
    }

    try {
        const result = await model.generateContent(prompt);
        return {
            text: result.response.text(),
            aiSource: getFirebaseAISourceLabel(),
            aiProvider: 'firebase'
        };
    } catch (error: any) {
        const normalizedError = normalizeAIError(error);
        if ((provider === 'firebase' || provider === 'auto') && isFirebaseRefererBlockedError(normalizedError)) {
            console.warn('Firebase AI bloqueado por referer; usando OpenRouter como fallback.');
            return callOpenRouterWithSource(prompt, temperature);
        }
        throw normalizedError;
    }
}

async function callConfiguredAI(prompt: string, temperature: number = 0.2, provider: AIProvider = getAIProvider()): Promise<string> {
    return (await callConfiguredAIWithSource(prompt, temperature, provider)).text;
}

export const AIService = {
    /**
     * Verifica se o OpenRouter ou o Firebase AI está configurado corretamente
     */
    isConfigured: (): boolean => {
        const provider = getAIProvider();
        const importProvider = getImportAIProvider();
        const questionsProvider = getQuestionsAIProvider();
        const usesOpenRouter = provider === 'openrouter' || importProvider === 'openrouter' || questionsProvider === 'openrouter' || shouldUseOpenRouterForAuto();
        const isFirebaseConfigured = !!ai && !!model;
        if (usesOpenRouter) return true;
        if (provider === 'firebase') return isFirebaseConfigured;
        return isFirebaseConfigured;
    },

    /**
     * Testa se a conexão com o Firebase AI está funcionando
     */
    testConnection: async (): Promise<{ success: boolean; error?: string }> => {
        try {
            const text = await callConfiguredAI('Diga apenas "OK"', 0);
            return { success: text.length > 0 };
        } catch (error: any) {
            console.error('Erro ao testar IA:', error);
            return {
                success: false,
                error: normalizeAIError(error).message || 'Erro de conexão com IA'
            };
        }
    },

    /**
     * Analisa flashcards para encontrar duplicados e sugestões de melhoria
     */
    analyzeFlashcards: async (
        cards: { id: string; front: string; back: string; subject?: string }[],
        deckName: string
    ): Promise<FlashcardAnalysisResult> => {
        // Prepara os dados para análise (limita para evitar tokens excessivos)
        const cardsToAnalyze = cards.slice(0, 100); // Máximo 100 cards por análise

        // Cria mapeamento de índices para IDs reais (1-indexed)
        const indexToId: Record<number, string> = {};
        cardsToAnalyze.forEach((card, index) => {
            indexToId[index + 1] = card.id;
        });

        // Usa IDs curtos de 8 chars para facilitar a vida da IA
        const cardsText = cardsToAnalyze.map((card, index) =>
            `[CARD_${index + 1}] ID_REAL: "${card.id}"\nFrente: ${card.front}\nVerso: ${card.back}${card.subject ? `\nAssunto: ${card.subject}` : ''}`
        ).join('\n\n---\n\n');

        const prompt = `Você é um especialista RIGOROSO em flashcards. Analise os flashcards do deck "${deckName}" e retorne APENAS um JSON válido.
 
⚠️ REGRAS CRÍTICAS:
1. Use os IDs EXATOS que aparecem após "ID_REAL:" - NÃO invente IDs
2. Seja MUITO CRITERIOSO - só reporte problemas REAIS e CLAROS
3. Se os cards estão bem feitos, retorne arrays VAZIOS - NÃO invente problemas
4. Cards sobre TEMAS SIMILARES mas com PERGUNTAS DIFERENTES não são duplicados
 
FLASHCARDS PARA ANÁLISE:
${cardsText}
 
O QUE CONSTITUI UM PROBLEMA REAL:
- DUPLICADO: Cards com a MESMA pergunta (ou pergunta quase idêntica) sobre o MESMO conceito específico
- MESCLÁVEL: Cards que fazem perguntas complementares que fariam mais sentido como UM único card
- PROBLEMÁTICO: Card com pergunta MUITO vaga, resposta INCORRETA, ou estrutura que dificulta memorização
 
O QUE NÃO É PROBLEMA:
- Cards sobre o mesmo tema mas com perguntas diferentes = OK, não são duplicados
- Cards que abordam aspectos diferentes do mesmo assunto = OK
- Card curto e direto = OK, não precisa ser longo
 
RETORNE APENAS este JSON:
{
  "duplicates": [
    {
      "cardIds": ["ID_EXATO_1", "ID_EXATO_2"],
      "reason": "Por que são duplicados",
      "suggestion": "Qual manter e qual excluir"
    }
  ],
  "mergeSuggestions": [
    {
      "cardIds": ["ID_EXATO_1", "ID_EXATO_2"],
      "reason": "Por que mesclar",
      "mergedFront": "Sugestão mesclada",
      "mergedBack": "Resposta mesclada"
    }
  ],
  "problematicCards": [
    {
      "cardId": "ID_EXATO",
      "issue": "Problema encontrado",
      "suggestion": "Como melhorar"
    }
  ],
  "summary": "Resumo em 1 frase (ex: 'Cards bem estruturados, sem problemas encontrados' OU 'Encontrados X duplicados')"
}
 
Se NÃO encontrar problemas, retorne arrays VAZIOS []. É PERFEITAMENTE ACEITÁVEL não encontrar nenhum problema.`;

        try {
            let text = (await callConfiguredAI(prompt, 0.1)).trim();
            const analysis = extractAndParseJson<FlashcardAnalysisResult>(text);

            // POST-PROCESSAMENTO: Garante que IDs são válidos
            // Se a IA usou números (1, 2, 3...) converte para IDs reais
            const normalizeId = (id: string): string => {
                // Se é um número puro, converte para ID real usando o mapeamento
                const numMatch = id.match(/^(\d+)$/);
                if (numMatch) {
                    const idx = parseInt(numMatch[1], 10);
                    if (indexToId[idx]) {
                        return indexToId[idx];
                    }
                }
                // Se contém CARD_ seguido de número
                const cardMatch = id.match(/CARD[_\s]*(\d+)/i);
                if (cardMatch) {
                    const idx = parseInt(cardMatch[1], 10);
                    if (indexToId[idx]) {
                        return indexToId[idx];
                    }
                }
                // Retorna o ID como está (esperando que seja válido)
                return id;
            };

            // Normaliza todos os IDs na resposta
            analysis.duplicates = analysis.duplicates.map(dup => ({
                ...dup,
                cardIds: dup.cardIds.map(normalizeId)
            }));

            analysis.mergeSuggestions = analysis.mergeSuggestions.map(merge => ({
                ...merge,
                cardIds: merge.cardIds.map(normalizeId)
            }));

            analysis.problematicCards = analysis.problematicCards.map(prob => ({
                ...prob,
                cardId: normalizeId(prob.cardId)
            }));

            return analysis;
        } catch (error: any) {
            console.error('Erro na análise:', error);

            if (error.message?.includes('quota') || error.message?.includes('rate')) {
                throw new Error('Limite de requisições excedido. Aguarde alguns minutos.');
            }
            if (error.message?.includes('not found') || error.message?.includes('404')) {
                throw new Error('Firebase AI não está configurado corretamente. Verifique se o Firebase AI Logic está ativado no console.');
            }
            if (error instanceof SyntaxError) {
                throw new Error('A IA retornou um formato inválido. Tente novamente.');
            }
            throw normalizeAIError(error);
        }
    },

    /**
     * Sugere melhorias para um card específico
     */
    improveCard: async (
        front: string,
        back: string,
        subject?: string
    ): Promise<{ improvedFront: string; improvedBack: string; explanation: string }> => {
        const prompt = `Você é um especialista em flashcards e técnicas de memorização. Melhore este flashcard seguindo as melhores práticas (pergunta clara, resposta concisa, foco em um conceito).
 
FLASHCARD ATUAL:
${subject ? `Assunto: ${subject}\n` : ''}Frente: ${front}
Verso: ${back}
 
RETORNE APENAS este JSON (sem markdown):
{
  "improvedFront": "Pergunta melhorada",
  "improvedBack": "Resposta melhorada",
  "explanation": "Breve explicação das mudanças feitas"
}`;

        try {
            let text = (await callConfiguredAI(prompt, 0.2)).trim();
            return extractAndParseJson(text);
        } catch (error: any) {
            throw normalizeAIError(error);
        }
    },

    getQuestionsAiSourceLabel: (): string => {
        return getConfiguredAISourceLabel(getQuestionsAIProvider());
    },

    getQuestionsAiProviderLabel: (): ConcreteAIProvider => {
        const provider = getQuestionsAIProvider();
        return provider === 'openrouter' || (provider === 'auto' && shouldUseOpenRouterForAuto())
            ? 'openrouter'
            : 'firebase';
    }
};

// Tipos
export interface FlashcardAnalysisResult {
    duplicates: {
        cardIds: string[];
        reason: string;
        suggestion: string;
    }[];
    mergeSuggestions: {
        cardIds: string[];
        reason: string;
        mergedFront: string;
        mergedBack: string;
    }[];
    problematicCards: {
        cardId: string;
        issue: string;
        suggestion: string;
    }[];
    summary: string;
}
```
