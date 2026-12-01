# Diretrizes de código do Cursor

Arquivo original `.cursorrules`.

```text
// ============================================================================
// CHECKLIST DE BOAS PRÁTICAS - REACT/TYPESCRIPT (VERSÃO OTIMIZADA)
// ============================================================================
// Princípios Gerais:
// - Siga padrões existentes do projeto antes de introduzir novos
// - Faça mudanças pequenas e reversíveis
// - Clarifique requisitos antes de implementar
// - Verifique localmente: typecheck, lint, tests, build
// ============================================================================

// ────────────────────────────────────────────────────────────────────────────
// 📦 CATEGORIA 1: QUALIDADE DE CÓDIGO E ORGANIZAÇÃO
// ────────────────────────────────────────────────────────────────────────────

// 1. Evite Duplicação de Código (DRY - Don't Repeat Yourself)
// Identifique padrões duplicados e refatore para componentes/hooks/funções reutilizáveis.
// Extraia lógica de negócio em funções puras.
// Prefira parametrização ao invés de copy/paste.
// Use linting tools para automação (ex: no-duplicate-code).

// 2. Elimine Código Morto (Dead Code)
// Remova: imports não utilizados, componentes nunca renderizados, funções mortas,
// variáveis de estado não usadas, e blocos comentados.
// Prefira deletar ao invés de comentar.
// Configure CI para falhar na presença de dead code.

// 3. Nomenclatura e Convenções
// Siga rigorosamente:
// - Variáveis/Funções: camelCase (fetchUserData)
// - Componentes: PascalCase (UserProfile)
// - Constantes: UPPER_SNAKE_CASE (MAX_RETRY_COUNT)
// - Booleans: is/has/should/can (isLoading, hasError, canEdit)
// - Tipos genéricos: prefixo T (TUser, TResponse)
// - Arquivos: componentes em PascalCase.tsx, utils em camelCase.ts
// Código deve ser autodocumentado. Funções pequenas com único propósito.
// Prefira nomes explícitos a abreviações (exceto id, url, api).

// 4. Organização de Projeto e Tamanho de Arquivos
// Mantenha estrutura limpa (prefira organização por feature ao invés de tipo).
// Evite dependências circulares.
// Use imports absolutos com aliases (@components, @utils, @hooks).
// Agrupe arquivos relacionados (component + styles + tests + hooks).
// 
// REGRAS DE TAMANHO DE ARQUIVO:
// - Arquivos não devem ultrapassar 300-400 linhas (limite rígido: 500 linhas)
// - Se arquivo > 300 linhas, considere separar em múltiplos arquivos
// - Componentes > 200 linhas devem ser quebrados em subcomponentes
// - Arquivos de utilitários devem ter funções relacionadas; separe por domínio
// - Um arquivo = uma responsabilidade principal
// 
// QUANDO SEPARAR ARQUIVOS:
// - Extraia lógica complexa para hooks customizados (useXxx.ts)
// - Separe tipos em arquivo dedicado se > 50 linhas (types.ts)
// - Mova constantes/configs para arquivos separados (constants.ts, config.ts)
// - Separe helpers/utils por domínio (dateUtils.ts, stringUtils.ts)
// - Componentes grandes: extraia subcomponentes para arquivos próprios
// 
// Estrutura sugerida:
// src/
//   features/
//     auth/
//       components/
//         LoginForm.tsx           # Componente principal
//         LoginButton.tsx         # Subcomponente extraído
//       hooks/
//         useAuth.ts              # Lógica extraída
//       services/
//         authApi.ts              # API calls separadas
//       types/
//         auth.types.ts           # Tipos extraídos
//       constants.ts              # Constantes do domínio
//       index.ts                  # Barrel export
//   shared/
//     components/
//     hooks/
//     utils/
//       dateUtils.ts              # Utils por domínio
//       stringUtils.ts
//     types/

// 5. Estratégia de Imports/Exports
// Prefira named exports a default exports (melhor refactoring e consistência).
// Use barrel exports (index.ts) com cuidado para evitar circular deps.
// Mantenha API pública explícita (não exporte internals acidentalmente).
// Organize imports na ordem:
//   1. External libs (react, third-party)
//   2. Internal absolute (@components, @utils)
//   3. Relative imports (./Component)
//   4. Types (import type)
//   5. Styles/assets

// 6. Formatação Consistente
// Siga estilo de código consistente (Prettier + ESLint).
// Indentação: 2 espaços.
// Linha máxima: 100 caracteres (ou padrão do projeto).
// Implemente pre-commit hooks (Husky + lint-staged).
// Configure editor (EditorConfig) para consistência entre desenvolvedores.

// ────────────────────────────────────────────────────────────────────────────
// ⚛️ CATEGORIA 2: REACT E COMPONENTES
// ────────────────────────────────────────────────────────────────────────────

// 7. Componentes Bem Estruturados e Modularização
// Single Responsibility Principle - um componente, uma responsabilidade.
// 
// REGRAS DE TAMANHO:
// - Componente > 200 linhas = ALERTA para refatoração
// - Componente > 300 linhas = OBRIGATÓRIO quebrar
// - Arquivo com múltiplos componentes = separar em arquivos individuais
// - JSX muito aninhado (> 5 níveis) = extrair subcomponentes
// 
// QUANDO QUEBRAR COMPONENTES:
// - Lógica de negócio misturada com UI = extrair hook customizado
// - Bloco de JSX repetido = criar componente reutilizável
// - Seção de UI complexa = extrair para subcomponente
// - Múltiplas responsabilidades = separar em componentes focados
// - Data fetching + UI = separar container de apresentação
// 
// ESTRATÉGIAS DE MODULARIZAÇÃO:
// 1. Extrair subcomponentes:
//    UserProfile.tsx → UserProfile.tsx + UserAvatar.tsx + UserBio.tsx
// 2. Extrair lógica para hooks:
//    Mover useState/useEffect complexo para useUserProfile.ts
// 3. Extrair helpers:
//    Funções de transformação para userUtils.ts
// 4. Extrair constantes:
//    Configs para userConstants.ts
// 
// Ordem interna do componente:
//   1. Imports
//   2. Types/Interfaces (ou importar de arquivo separado se > 20 linhas)
//   3. Constants (ou importar de arquivo separado)
//   4. Component declaration
//   5. Hooks (useState, useEffect, custom hooks)
//   6. Handlers (funções de callback)
//   7. Render helpers (funções que retornam JSX)
//   8. Return JSX
// 
// EXEMPLO DE REFATORAÇÃO:
// ❌ MAU: Arquivo de 500 linhas com tudo junto
// ✅ BOM: 
//   - UserProfile.tsx (150 linhas - componente principal)
//   - useUserProfile.ts (80 linhas - lógica)
//   - UserProfileHeader.tsx (60 linhas - subcomponente)
//   - UserProfileStats.tsx (50 linhas - subcomponente)
//   - userProfile.types.ts (40 linhas - tipos)
//   - userProfile.utils.ts (30 linhas - helpers)

// 8. Design de Props
// Mantenha props mínimas e focadas.
// Use composição sobre configuração (children, render props, slots).
// Forneça defaults sensatos com parâmetros padrão.
// Documente props required vs optional claramente.
// Evite "prop drilling" excessivo; refatore quando componente virar "balde de props".
// Exemplo:
// interface ButtonProps {
//   variant?: 'primary' | 'secondary';
//   size?: 'sm' | 'md' | 'lg';
//   isLoading?: boolean;
//   children: React.ReactNode;
//   onClick?: () => void;
// }

// 9. Uso Adequado de React Hooks
// Siga Rules of Hooks: apenas no top-level e dentro de componentes/hooks.
// Garanta dependency arrays corretos (useEffect/useMemo/useCallback).
// Evite hooks dentro de condições/loops; mova condições para dentro do callback.
// Crie custom hooks para extrair lógica complexa reutilizável.
// Limpe subscriptions/timers/listeners no return do useEffect.
// Cancele requests pendentes no unmount (AbortController).

// 10. Gerenciamento de Estado Eficiente
// Mantenha estado o mais local possível.
// Evite prop drilling; introduza Context apenas quando realmente simplificar.
// Use soluções de server-state (React Query/SWR/TanStack Query) para async/cache.
// Normalize estado compartilhado complexo; evite duplicar source of truth.
// Para estados complexos, considere useReducer ou state machines (XState).
// Hierarquia de estado:
//   1. Local state (useState)
//   2. Lifted state (props)
//   3. Context (shared UI state)
//   4. Server state (React Query)
//   5. Global state (Zustand/Redux - apenas se necessário)

// 11. Separação de Lógica e Apresentação
// Mantenha componentes de UI apresentacionais (dumb) quando possível.
// Mova orquestração para containers/hooks/services.
// Rendering deve ser determinístico: mesmos props/state = mesma UI.
// Extraia lógica de negócio para hooks customizados ou services.

// 12. Performance, Otimizações e Code Splitting
// Use React.memo/useMemo/useCallback APENAS quando houver benefício mensurável.
// Identifique listas grandes que precisam de virtualização (react-window, tanstack-virtual).
// 
// CODE SPLITTING E LAZY LOADING:
// - Divida bundles grandes em chunks menores
// - Use React.lazy() para componentes de rota:
//   const Dashboard = lazy(() => import('./pages/Dashboard'));
// - Use dynamic imports para features pesadas:
//   const HeavyChart = lazy(() => import('./components/HeavyChart'));
// - Implemente route-based splitting no mínimo (uma página = um chunk)
// - Considere component-based splitting para componentes grandes (modals, editors)
// - Use Suspense com fallbacks adequados para melhor UX
// 
// LIMITES DE BUNDLE:
// - Chunk inicial < 200KB (gzipped)
// - Chunks de rota < 100KB (gzipped)
// - Total do app (sem lazy load) < 500KB (gzipped)
// - Configure bundle analyzer para monitorar (webpack-bundle-analyzer)
// 
// ESTRATÉGIAS DE OTIMIZAÇÃO:
// - Tree-shaking: importe apenas o necessário (import { Button } from 'lib', não import * as Lib)
// - Prefetch rotas críticas: <link rel="prefetch" href="/important-route.js" />
// - Preload recursos essenciais: <link rel="preload" href="/critical.css" />
// - Minimize vendor bundles separando deps raramente atualizadas
// 
// Previna re-renders desnecessários com referências estáveis.
// Monitore bundle size e estabeleça performance budgets.
// Use React DevTools Profiler para identificar gargalos antes de otimizar.
// 
// EXEMPLO DE CODE SPLITTING:
// ❌ MAU: Tudo em um bundle gigante
// import { HeavyEditor } from './HeavyEditor';
// 
// ✅ BOM: Lazy load apenas quando necessário
// const HeavyEditor = lazy(() => import('./HeavyEditor'));
// 
// function App() {
//   return (
//     <Suspense fallback={<EditorSkeleton />}>
//       {showEditor && <HeavyEditor />}
//     </Suspense>
//   );
// }

// ────────────────────────────────────────────────────────────────────────────
// 🔷 CATEGORIA 3: TYPESCRIPT E TYPE SAFETY
// ────────────────────────────────────────────────────────────────────────────

// 13. TypeScript Rigoroso e Type Safety
// NUNCA use 'any'. Use 'unknown' apenas com narrowing/validação imediata.
// Habilite strict mode (strict, strictNullChecks, noImplicitAny).
// Garanta que todas as props tenham tipos definidos.
// Use type guards e type predicates para runtime checking.
// Leverage discriminated unions para gerenciar estados complexos.
// Use 'as const' para tipos literais e 'readonly' para dados imutáveis.
// Prefira 'type' para unions/public API e 'interface' para objetos extensíveis.
// NUNCA use type assertions (as) sem validação ou invariante comprovável.
// Exemplo de discriminated union:
// type LoadingState = 
//   | { status: 'idle' }
//   | { status: 'loading' }
//   | { status: 'success'; data: TData }
//   | { status: 'error'; error: Error };

// 14. Programação Defensiva
// Valide argumentos de funções e trate edge cases.
// Use TypeScript strict mode e strictNullChecks.
// Forneça valores padrão sensatos para parâmetros opcionais.
// Verifique null/undefined antes de acessar propriedades aninhadas (optional chaining).
// Implemente validação runtime com Zod/Yup para dados externos/não confiáveis.
// Fail fast: valide dados de entrada no início de funções críticas.

// ────────────────────────────────────────────────────────────────────────────
// 🌐 CATEGORIA 4: ASYNC, API E TRATAMENTO DE ERROS
// ────────────────────────────────────────────────────────────────────────────

// 15. Padrões de API e Operações Assíncronas
// Implemente loading/error/success states para todas operações async.
// Use AbortController para requests canceláveis.
// Implemente retry logic com exponential backoff para falhas transientes.
// Trate race conditions em useEffect com cleanup functions.
// Padronize respostas de API e formatos de erro (documente schemas).
// Exemplo de estado de requisição:
// const [state, setState] = useState<RequestState<TData>>({ status: 'idle' });

// 16. Tratamento de Erros Adequado
// SEMPRE use try/catch para operações async e trate promises rejeitadas.
// Implemente Error Boundaries para proteção de UI (route-level e app-level).
// Trate erros graciosamente com feedback ao usuário e caminhos de recuperação.
// Crie tipos/classes de erro específicos de domínio para handling previsível.
// Exemplo:
// class ApiError extends Error {
//   constructor(
//     message: string,
//     public statusCode: number,
//     public endpoint: string
//   ) { super(message); }
// }

// 17. Gerenciamento de Memória e Cleanup
// Limpe subscriptions, timers, listeners e WebSocket connections no useEffect return.
// Cancele requests pendentes no unmount para evitar leaks.
// Cuidado com closures capturando estado stale.
// Limpe intervals/timeouts adequadamente.
// Evite async "fire-and-forget" em effects sem cleanup.

// ────────────────────────────────────────────────────────────────────────────
// 🔒 CATEGORIA 5: SEGURANÇA E PRIVACIDADE
// ────────────────────────────────────────────────────────────────────────────

// 18. Segurança e Proteção de Dados (LGPD)
// NUNCA hardcode secrets ou API keys; use secrets manager ou configuração injetada.
// Se usar env vars, NUNCA inclua secrets em Dockerfiles/compose; injete em runtime.
// Sanitize dados renderizados com dangerouslySetInnerHTML (prefira rendering seguro).
// Valide e sanitize TODAS as entradas antes de processar.
// Implemente Content Security Policy (CSP) headers.
// Use HTTPS apenas. Previna XSS/CSRF com padrões apropriados.
// Minimize coleta/armazenamento de dados pessoais (LGPD compliance).
// Mascare ou evite logar identificadores pessoais (CPF, email, telefone).
// Garanta consentimento do usuário e políticas de retenção de dados.
// Implemente rate limiting e proteção contra brute force.

// ────────────────────────────────────────────────────────────────────────────
// ♿ CATEGORIA 6: ACESSIBILIDADE E UX
// ────────────────────────────────────────────────────────────────────────────

// 19. Acessibilidade (a11y)
// Use HTML semântico; ARIA apenas onde necessário.
// Garanta navegação por teclado (tab order, focus visible).
// Mantenha contraste de cores adequado (WCAG AA mínimo: 4.5:1).
// Use regras de linting (eslint-plugin-jsx-a11y).
// Gerencie foco em modals/drawers corretamente.
// Associe labels adequadamente (htmlFor, aria-labelledby, aria-describedby).
// Forneça text alternatives para imagens (alt text).
// Teste com screen readers (NVDA, JAWS, VoiceOver).

// 20. Internacionalização (i18n)
// Implemente suporte a múltiplos idiomas desde o início (react-i18next, next-intl).
// Externalize todas as strings de UI (nunca hardcode texto).
// Suporte formatação de datas, números e moedas por locale.
// Considere RTL (right-to-left) para idiomas como árabe/hebraico.
// Para apps brasileiros, garanta suporte adequado a pt-BR:
//   - Formatação de CPF/CNPJ
//   - Formatação de telefone brasileiro
//   - Moeda (R$)
//   - Datas no formato dd/MM/yyyy

// ────────────────────────────────────────────────────────────────────────────
// 📐 CATEGORIA 7: PADRÕES DE CÓDIGO MODERNOS
// ────────────────────────────────────────────────────────────────────────────

// 21. Sintaxe Moderna JavaScript/TypeScript
// Use const e let (NUNCA var).
// Use arrow functions para callbacks e funções puras.
// Use destructuring para props e objetos.
// Use async/await ao invés de .then/.catch chains.
// Use optional chaining (?.) e nullish coalescing (??).
// Use template literals ao invés de concatenação de strings.
// Use spread operator para imutabilidade.
// Use array methods modernos (map, filter, reduce, find, some, every).

// 22. Imutabilidade e Funções Puras
// Prefira operações de dados imutáveis (spread, map/filter/reduce).
// Escreva funções puras sem side effects quando possível.
// NUNCA mute props ou state diretamente.
// Enforce imutabilidade com 'readonly' e 'as const'.
// Use bibliotecas de imutabilidade (Immer) para estruturas complexas.

// ────────────────────────────────────────────────────────────────────────────
// 📝 CATEGORIA 8: DOCUMENTAÇÃO E TESTES
// ────────────────────────────────────────────────────────────────────────────

// 23. Documentação e Comentários Estratégicos
// Use JSDoc para funções complexas (explique params/returns e invariantes).
// 
// REGRAS DE COMENTÁRIOS:
// - Comentários devem explicar WHY (motivação), não WHAT (código é autoexplicativo)
// - NUNCA comente código óbvio: `// incrementa contador` é ruído
// - Comente edge cases e casos especiais: `// Workaround para bug do Safari 15`
// - Comente decisões de negócio: `// LGPD exige consentimento explícito`
// - Comente algoritmos complexos: explicar a abordagem antes do código
// - Comente magic numbers: `const TIMEOUT = 5000; // 5s = tempo médio de resposta API`
// 
// QUANDO COMENTAR:
// ✅ Decisões arquiteturais não óbvias
// ✅ Workarounds temporários (incluir ticket/issue)
// ✅ Regras de negócio complexas
// ✅ Performance optimizations (explicar por que otimizou)
// ✅ Limitações conhecidas
// ✅ TODOs com contexto: `// TODO(#123): Migrar para React Query quando API v2 estiver pronta`
// 
// QUANDO NÃO COMENTAR:
// ❌ Código autoexplicativo com nomes claros
// ❌ Comentar linha por linha o que o código faz
// ❌ Comentários obsoletos (pior que sem comentário)
// ❌ Código comentado (delete ou use git)
// 
// DOCUMENTAÇÃO DE ARQUIVO:
// Mantenha README.md atualizado com:
// - Setup e instalação
// - Variáveis de ambiente necessárias
// - Comandos de build/test/deploy
// - Decisões arquiteturais (ou link para ADRs)
// 
// JSDOC PARA FUNÇÕES PÚBLICAS:
/**
 * Calcula o desconto aplicável baseado no valor e categoria do cliente.
 * 
 * @param amount - Valor base da compra em centavos
 * @param customerTier - Categoria do cliente (bronze, silver, gold)
 * @returns Valor do desconto em centavos
 * 
 * @throws {InvalidAmountError} Se amount for negativo
 * 
 * @example
 * calculateDiscount(10000, 'gold') // retorna 2000 (20% de desconto)
 */
// 
// ADRS (Architecture Decision Records):
// Documente decisões importantes em ADRs:
// - Por que escolhemos React Query ao invés de SWR?
// - Por que usamos Zustand ao invés de Redux?
// - Por que optamos por monorepo?
// 
// CHANGELOG:
// Mantenha CHANGELOG.md seguindo Keep a Changelog:
// - [Unreleased]
// - [1.2.0] - 2024-01-15
//   - Added: Nova feature X
//   - Fixed: Bug Y
//   - Changed: Comportamento Z
// 
// Documente regras de negócio não óbvias e edge cases inline no código.

// 24. Testes Adequados
// Escreva unit tests para lógica pura e integration tests para componentes/fluxos.
// Foque em testar comportamento, não detalhes de implementação.
// Use Testing Library best practices (teste como usuário).
// Priorize caminhos críticos sobre métricas de vaidade.
// Estabeleça coverage targets como guia (ex: >= 80% para código crítico).
// Estrutura de testes:
//   - Arrange (setup)
//   - Act (execute)
//   - Assert (verify)
// Use MSW (Mock Service Worker) para mock de APIs.
// Teste error states e edge cases, não apenas happy path.

// ────────────────────────────────────────────────────────────────────────────
// 🔧 CATEGORIA 9: LOGGING, DEBUGGING E OBSERVABILIDADE
// ────────────────────────────────────────────────────────────────────────────

// 25. Logging e Debugging
// Implemente logging estruturado (evite console.log em builds de produção).
// Use mensagens de erro significativas com contexto (request id, user flow, entity ids).
// Considere utilitário de logging com níveis (debug/info/warn/error).
// Garanta que logs NÃO vazem PII/secrets.
// Use ferramentas de debugging apropriadas (React DevTools, Redux DevTools).
// Implemente source maps para debugging de produção.

// 26. Monitoramento e Observabilidade
// Implemente error tracking (Sentry, LogRocket, Bugsnag).
// Monitore performance (Web Vitals, Core Web Vitals).
// Logue métricas-chave de aplicação e eventos críticos de usuário.
// Configure alertas para erros críticos e thresholds de SLO/SLA.
// Monitore bundle size e performance budgets.
// Implemente health checks para serviços críticos.
// Use RUM (Real User Monitoring) para entender experiência real de usuários.

// ────────────────────────────────────────────────────────────────────────────
// 🚀 CATEGORIA 10: DevOps, CI/CD E DEPENDÊNCIAS
// ────────────────────────────────────────────────────────────────────────────

// 27. Controle de Versão e Git Workflow
// Escreva commit messages claras seguindo Conventional Commits:
//   - feat: nova funcionalidade
//   - fix: correção de bug
//   - docs: mudanças em documentação
//   - style: formatação, ponto e vírgula, etc
//   - refactor: refatoração sem mudança de comportamento
//   - test: adição/correção de testes
//   - chore: tarefas de manutenção
// Mantenha commits pequenos e focados (atomic commits).
// Use branches para features (feature/nome-da-feature).
// NUNCA commit direto na main/master.
// Mantenha .gitignore atualizado.
// Use PR reviews obrigatórios.
// Squash commits antes de merge (manter histórico limpo).

// 28. CI/CD e Integração Contínua
// Automatize testing e linting em pipelines de CI.
// Garanta que builds passem antes de merge.
// Adicione security scanning automatizado (SAST, dependency scanning).
// Implemente preview deployments para validação de PRs.
// Configure deploy automático em ambientes de staging.
// Implemente rollback automático em caso de falha.
// Use semantic versioning para releases.

// 29. Gerenciamento de Dependências
// Mantenha dependências atualizadas regularmente (Renovate, Dependabot).
// Audite vulnerabilidades (npm audit / pnpm audit / yarn audit).
// Evite dependências desnecessárias; prefira features built-in/platform.
// Pin versões apropriadamente (lockfile commitado).
// Documente WHY uma dependência foi adicionada.
// Revise bundle impact antes de adicionar libs (use bundlephobia.com).
// Prefira libs mantidas ativamente com boa comunidade.

// 30. Gerenciamento de Configuração de Ambiente
// Use arquivos .env para diferentes ambientes (dev/staging/prod).
// Valide env vars requeridas no startup (fail fast com erro claro).
// NUNCA commit arquivos .env; forneça .env.example.
// Mantenha configuração centralizada e tipada quando possível.
// Use ferramentas como dotenv-safe ou envalid para validação.
// Documente todas as variáveis de ambiente necessárias.
// Exemplo de validação:
// const envSchema = z.object({
//   API_URL: z.string().url(),
//   API_KEY: z.string().min(1),
//   NODE_ENV: z.enum(['development', 'staging', 'production'])
// });
// const env = envSchema.parse(process.env);

// ============================================================================
// 📋 CHECKLIST RÁPIDO PRÉ-COMMIT
// ============================================================================
// 
// QUALIDADE DE CÓDIGO:
// □ Código passa em typecheck (tsc --noEmit)
// □ Código passa em lint (eslint .)
// □ Código passa em formatação (prettier --check .)
// □ Testes passam (npm test / pnpm test)
// □ Build funciona (npm run build)
// □ Não há console.logs esquecidos
// □ Não há debuggers esquecidos
// □ Não há código comentado (use git se precisar do histórico)
// 
// MODULARIZAÇÃO E ORGANIZAÇÃO:
// □ Nenhum arquivo ultrapassa 500 linhas (idealmente < 300)
// □ Nenhum componente ultrapassa 300 linhas (idealmente < 200)
// □ Lógica complexa está extraída em hooks/utils separados
// □ Código duplicado foi refatorado (DRY)
// □ Dead code foi removido (imports, funções, variáveis não usadas)
// □ Imports estão organizados (externos → internos → relativos → types)
// 
// TYPESCRIPT E TYPES:
// □ Tipos estão corretos (sem any, unknown com narrowing)
// □ Props de componentes têm tipos definidos
// □ Funções públicas têm tipos de retorno explícitos
// □ Enums/unions são usados ao invés de strings mágicas
// 
// REACT E HOOKS:
// □ Hooks seguem Rules of Hooks (top-level, não em condições)
// □ Dependency arrays estão corretos (sem warnings)
// □ Cleanup de useEffect implementado (timers, subscriptions, requests)
// □ Componentes têm nomes claros e descritivos (PascalCase)
// 
// TESTES E DOCUMENTAÇÃO:
// □ Testes cobrem mudanças críticas (não apenas happy path)
// □ Funções complexas têm JSDoc com exemplos
// □ Comentários explicam WHY, não WHAT
// □ TODOs têm contexto e issue/ticket associado
// □ README atualizado se mudou setup/env vars/comandos
// 
// ERROR HANDLING E SEGURANÇA:
// □ Error handling implementado (try/catch, error boundaries)
// □ Validação de inputs implementada (Zod/Yup para dados externos)
// □ Não há secrets hardcoded no código
// □ Não há dados sensíveis em logs
// 
// PERFORMANCE:
// □ Não há imports de bibliotecas inteiras (import * from 'huge-lib')
// □ Componentes pesados usam lazy loading quando apropriado
// □ Listas grandes usam virtualização se necessário
// □ Bundle size não aumentou significativamente (verificar com analyzer)
// 
// GIT E CI/CD:
// □ Commit message segue padrão (feat/fix/docs/refactor/test/chore)
// □ Commit é focado (uma mudança lógica)
// □ PR tem descrição clara do que mudou e por quê
// □ Branch está atualizada com base (merge/rebase recente)
// 
// ============================================================================
```
