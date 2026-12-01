# Mapa operacional do aplicativo de Questões

> Documento de referência do comportamento implementado no web e no Android/Capacitor.
> Ele descreve o código existente; não define uma solução nova nem altera o contrato
> de leitura/escrita. Revisão de baseline realizada em 2026-08-21; o estado de
> implementação e rollout abaixo foi reconciliado em 2026-08-25 contra as specs
> 0016–0046 e as evidências reais da conta piloto e do release `final-on`.

Para acompanhar exclusivamente o que falta para o rollout chegar a 100%, use o
[mapa complementar de pendências](MAPA_OPERACIONAL_BANCO_DE_QUESTOES_PENDENCIAS.md).
Este documento permanece como referência do comportamento e como resumo das
bolinhas por fase; o mapa complementar mantém o painel enxuto de gates,
evidências e próximas ações.

## Estado atual das fases — atualização 2026-08-25

Esta seção separa o que já existe no checkout do que ainda depende de coleta,
backfill, Emulator, publicação ou autorização operacional. A existência de código
ou de um script não significa que a ação tenha sido executada no Firebase ou em
produção. O protocolo de verificação dos prompts está em
[`docs/fases-matriz-inconsistencias/ESTADO_ATUAL.md`](fases-matriz-inconsistencias/ESTADO_ATUAL.md).

**Legenda:** ✅ concluído no escopo indicado; 🟡 implementado, mas ainda em
validação operacional; ⏸️ adiado e fora do percentual atual.

**Estado do release (2026-08-25):** o perfil `final-on` está ativo no Hosting
principal e no APK do tablet para o escopo autorizado da conta piloto. O censo
somente leitura encontrou outras contas com dados pessoais, mas o administrador
confirmou que elas não estão em uso neste rollout; elas ficaram intactas e fora
do escopo, sem exclusão, restauração ou backfill. O manifesto `final-on`
confirmado é `gitSha=71c54ba4e7369e857bd0511a97c3532cce4b6bbd`,
`buildId=0788ed41f9a407a5`.

| Fase | Estado real | Já feito | Falta no escopo atual |
| --- | --- | --- | --- |
| F0 — Medição e diagnóstico | ✅ Concluída para o piloto | Trace opt-in, comparação Web/Android ligado/desligado, baseline 7×cold/warm/offline nas duas plataformas, watchdog de 8 s, 34/34 contratos e Usage agregado do projeto foram registrados. | Nada. Usage por UID foi removido como critério porque a métrica disponível é agregada. |
| F1 — Saneamento e contrato | ✅ Concluída para a conta piloto | Censo/revisão humana, snapshot v2 `ready`, 13.080 localizações, 12.952 índices consistentes, 96 coberturas, duas reconciliações e gate limpo foram executados. | Nada no piloto; outras contas estão adiadas. |
| F2.0 — Segurança da sessão mobile | ✅ Implementação e contratos concluídos | Isolamento por UID, gerações, idempotência por `attemptId`, limpeza de caches e deck estável; contratos automatizados de troca/retry aprovados. | Troca manual de segundo UID fica para rollout multiusuário, não bloqueia o piloto restrito. |
| F2.1 — Pool mobile por escopo | ✅ Final-on no piloto | Consulta/cache por `uid + subjectId`, seleção sem `limit(5)`, reposição e comparação ordenada estão implementados e foram validados no piloto. O APK final-on está instalado no tablet. | Nenhuma no escopo ativo; contas fora do escopo só entram mediante decisão e gate próprios. |
| F3 — Projeção leve/remota v2 | ✅ Final-on no piloto | Índice e cobertura da conta piloto estão consistentes; manifesto Web/Android final-on foi conferido. | Nenhuma no escopo ativo; não migrar contas inativas automaticamente. |
| F4 — Web e progresso | ✅ Final-on no piloto | Cobertura/read model, isolamento, fallback e produção Web final-on estão ativos para a conta piloto autorizada. | Nenhuma no escopo ativo; expansão multi-conta é uma entrega separada. |
| F5 — Otimizações locais/paridade | ✅ Concluída no escopo atual | Cache/LRU, SWR, histórico paginado, Conquistas state-first e sincronização Android estão implementados e testados; telas principais foram observadas no canary. | Stress de TTL, paginação e custo residual é observação futura, não bloqueio do piloto. |
| F6 — Manutenção segura | ✅ Final-on no piloto | Orquestrador, snapshot, tombstones, jobs, diagnóstico, backfills, reconciliações, gate e rollback foram usados na conta piloto; manutenção está ativa no perfil final-on. | Nenhuma no escopo ativo; novas contas exigem snapshot e reconciliação próprios. |
| F7 — Flashcards/rotas adjacentes | ✅ Implementação concluída; fora do rollout principal | Contagens sob demanda, concorrência limitada e fronteiras de coleção foram testadas. | Medição de muitos decks é opcional e não entra no percentual do Banco de Questões. |

### Limite operacional desta atualização

Na conta piloto, snapshot, backfill F1, índice, cobertura, reconciliações e gate
foram realmente executados. O canary Web `shadow` foi observado autenticado;
retry/paridade ordenada foram confirmados no servidor e no tablet. O Hosting e o
APK foram promovidos para `final-on`; houve uma reversão preventiva temporária
durante a checagem de escopo e a promoção foi refeita após a confirmação do
administrador de que somente o piloto está ativo. As demais contas não foram
alteradas. Nenhuma economia percentual ou custo financeiro deve ser inferido das
métricas agregadas.

## 1. Finalidade e limites

Este mapa existe para que uma futura alteração em qualquer parte do aplicativo de
Questões possa responder, antes de ser implementada:

- qual tela iniciou uma operação;
- quais documentos do Firestore foram consultados ou escritos;
- se a operação usa memória, cache persistente, servidor ou listener;
- qual quantidade de dados é transferida e mantida em memória;
- quais efeitos a operação tem sobre o pool, o índice e a sessão de questões;
- quais garantias não podem ser quebradas para reduzir leituras.

O escopo é o módulo completo mostrado na navegação de Questões:

- autenticação e troca de usuário que isolam os dados do banco;
- aba **Banco**: catálogo, busca, seleção, importação, edição e organização;
- aba **Questões**: seleção, deck, resposta, reposição e histórico da sessão;
- aba **Progresso**: cobertura, acurácia, maestria, temas e subtemas;
- aba **Manutenção**: reconstrução, reset, exclusão, backup e diagnóstico;
- aba **Conquistas**: conquistas adaptativas, atividade semanal e sincronização após resposta;
- aba **Flashcards** embutida: decks, cards, revisão e questões discursivas;
- coleções `subjects`, `documents`, `themes`, `question_bank`,
  `question_bank_index`,
  `question_answer_history`, `adaptive_achievements`, `adaptive_achievement_state`,
  `decks`, `cards`, `discursive_folders` e `discursive_questions`.

No web, essas seis abas são renderizadas por `AdaptiveStudyPage`. No Android
nativo, `App` escolhe `MobileApp` em vez de `AdaptiveStudyPage`: a interface
mobile expõe Questões, Timer, Rádio, Sons e Ajustes, e não monta as abas web de
Banco, Progresso, Manutenção, Conquistas ou Flashcards. O fluxo mobile de
questões está documentado separadamente na seção 5.

Ficam fora do escopo operacional deste documento timer, rádio, sons, dashboard
geral e as demais áreas que não são renderizadas dentro da página de Questões.
Flashcards não fica mais fora: ele é uma aba embutida neste módulo e possui seu
próprio ciclo de dados. O `AppProvider` pode fazer leituras próprias na
inicialização, mas elas são identificadas como dependências externas e não são
contabilizadas como leituras de `question_bank`.

Há duas áreas relacionadas que existem no projeto, mas não são montadas por
`AdaptiveStudyPage` nem por `MobileApp`: a rota `/review`, que usa
`ReviewService` e a coleção `review-cards`, e o gerador de cartões Python, que
usa a configuração `user_cartoes_config`. Elas ficam registradas como fronteiras
do mapa, não como parte do fluxo adaptativo das seis abas da imagem.

## 2. Vocabulário de dados

| Termo | Onde vive | Papel no fluxo |
| --- | --- | --- |
| Matéria | `users/{uid}/subjects` | Lista e identidade das matérias. |
| Documento/material | `users/{uid}/documents` | Relaciona material e matéria; contém árvore de temas e textos de apoio. |
| Maestria | `users/{uid}/themes` | Progresso por tema/subtema, usado para ordenar a sessão. |
| Questão | `users/{uid}/question_bank` | Texto, opções, gabarito, localização, componentes e histórico resumido de respostas. |
| Índice remoto de agendamento | `users/{uid}/question_bank_index/{questionId}` | Projeção v2 derivada e reconstruível para seleção mobile; não contém conteúdo privado. Só é consumida quando as flags da F3 estão ativas. |
| Histórico de resposta | `users/{uid}/question_answer_history` | Registro detalhado de cada resposta. |
| Estado de conquistas | `users/{uid}/adaptive_achievement_state/summary` e `/themes/{themeId}` | Resumo incremental de acertos, sequências e atividade por tema. |
| Conquista desbloqueada | `users/{uid}/adaptive_achievements` | Instâncias persistidas de conquistas obtidas. |
| Deck de flashcard | `users/{uid}/decks` | Hierarquia de baralhos e configuração de revisão. |
| Card de flashcard | `users/{uid}/cards` | Frente, verso, agenda (`nextReview`) e estado de revisão. |
| Pasta discursiva | `users/{uid}/discursive_folders` | Organização das questões discursivas da aba Flashcards. |
| Questão discursiva | `users/{uid}/discursive_questions` | Conteúdo e estado das questões discursivas. |
| Pool local | estado React (`questions`/`bankQuestions`) | Projeção das questões recebidas pelo listener ou por uma leitura. |
| Índice local | `QuestionBankIndex` | Índices por matéria, tema, subtema, componente, origem e busca. |
| Cache de detalhes | `questionBankMemoryCache` | LRU de até 128 questões completas por usuário. |
| Deck/baralho | `questionDeck` ou `deckQuestions` | Lote e ordem da sessão atual; é separado do pool do banco e do índice remoto. |

### 2.1 Dados completos e projeções compactas

O tipo `Question` contém texto, opções, explicação, gabarito, histórico,
componentes, metadados e `detailRevision`. O listener integral legado recebe o
documento completo. A projeção remota v2, quando habilitada, recebe somente o
contrato descrito na seção de estado e nas specs 0020/0021.

No caminho integral/default do mobile, depois que o callback recebe a mudança, `compactQuestionForBankMemory`
reduz o objeto mantido no estado: texto é limitado a 360 caracteres, as opções
são descartadas e o histórico fica limitado aos últimos dez registros. Isso
economiza memória e renderização, mas **não evita a leitura inicial dos documentos
completos pelo SDK/Firestore**. Para mostrar uma questão, o mobile hidrata os
detalhes completos pelo ID. No caminho F2.1/F3, a seleção parte de metadados
escopados/projetados e a hidratação inicial busca somente os IDs escolhidos; o
fallback integral continua disponível.

O documento remoto de índice v2 contém apenas `projectionVersion`, `id`,
`detailRevision`, `subjectId`, `sourceDocId`, `themeId`, `themeName`,
`subthemeName`, `componentKeys`, `timesAnswered`, `timesCorrect`, até 15
`recentAnswers` temporais (`{ correct, answeredAt }`) e `lastAnsweredAt`. Texto,
alternativas, gabarito, explicação, histórico integral e campos de apresentação
continuam exclusivamente no detalhe de `question_bank`.

## 3. Configuração de persistência

Em `src/lib/firebase/config.ts`:

- Firestore usa cache persistente IndexedDB por padrão, com limite configurado de
  100 MiB (`FIRESTORE_PERSISTENT_CACHE_BYTES`).
- No Capacitor, é usado `persistentSingleTabManager`; no navegador, o modo é
  `persistentMultipleTabManager`.
- Se IndexedDB não existir ou a inicialização falhar, o Firestore cai para cache
  em memória.
- Auth nativa tenta IndexedDB e depois persistência local.
- `VITE_FIRESTORE_PERSISTENT_CACHE=false` desliga explicitamente o cache persistente.

Cache persistente não significa que uma operação de servidor deixa de ser feita.
Ele permite que uma leitura posterior de cache seja atendida localmente e que o
SDK entregue dados antes da rede, mas a escolha da fonte depende do método usado
(`getDocs`, `getDocsFromCache`, `getDocsFromServer` ou `onSnapshot`).

## 4. Fluxo web: abertura do Banco de Questões

O baseline histórico era o modo `off`, com listener integral. O release
`final-on` está ativo para a conta piloto autorizada. A Fase 4 possui implementação protegida por
`VITE_WEB_ADAPTIVE_BANK_MODE=off|shadow|on`: `shadow` compara as novas fontes
sem dirigir a UI; `on` usa cobertura em `themes` e a projeção remota da Fase 3.
No site principal as flags estão em `on`; na conta piloto, backfill, índice,
cobertura e duas reconciliações foram executados. O canal isolado
`question-bank-pilot` permanece como evidência histórica de `shadow`.

Entrada principal: `AdaptiveStudyPage` → `useAdaptiveBankController`.

```text
AdaptiveStudyPage monta (modo on, cobertura clean)
  ├─ lê subjects/documents/themes do cache em paralelo
  ├─ lê subjects/documents/themes do servidor em paralelo
  ├─ Home/Progresso/Conquistas usam themes.questionBankCoverage
  └─ não instala listener de question_bank

Usuário abre uma sessão
  ├─ assina question_bank_index no escopo explícito
  ├─ seleciona candidatos leves e hidrata até cinco IDs (cache-first)
  └─ mantém questionDeck separado; libera o escopo ao fechar

Usuário abre Banco
  ├─ instala/reutiliza listener integral de question_bank
  └─ descarta o pool administrativo ao sair da aba
```

### 4.1 Metadados web

Ao montar, `AdaptiveStudyPage` chama:

1. `getSubjects({ source: 'cache' })`;
2. `getDocuments(undefined, { source: 'cache' })`;
3. `getAllMastery({ source: 'cache' })`;
4. depois, os mesmos três métodos com `source: 'server'`.

Essas leituras não percorrem `question_bank`, mas definem a matéria, o material
e a maestria usados para filtrar e ordenar o banco. A reconciliação do servidor
substitui o estado de metadados sem exigir uma nova leitura integral do banco.

### 4.2 Listener web

`useAdaptiveBankController` chama `studyieldService.subscribeQuestionBank`, que
delegará a `questionBankRealtimeRepository`. O repositório cria:

```text
collection(db, users/{uid}/question_bank)
  └─ onSnapshot(..., { includeMetadataChanges: true })
```

Não há `where('subjectId', ...)` nesse listener. Portanto:

- o snapshot inicial representa toda a coleção do usuário;
- a primeira entrega contém uma mudança para cada documento visível no snapshot;
- o callback web mantém essas questões em `bankQuestions`;
- `QuestionBankIndexStore` e `QuestionBankIndex` são atualizados em memória;
- alterações posteriores chegam incrementalmente como `added`, `modified` ou `removed`;
- o repositório compartilha um único listener por `uid` quando há mais de um
  assinante no mesmo contexto e o libera após o último unsubscribe.

O listener não é uma nova consulta explícita a cada troca de aba. Ele permanece
ativo enquanto a página adaptativa estiver montada para manter banco, progresso
e sessão sincronizados.

### 4.3 Seleção e sessão web

`questionModeService.fetchNextQuestions` seleciona localmente a partir do pool
recebido. Ele aplica matéria, componentes, maestria, cooldown, exposição,
questões leech e exclusões da sessão. Quando precisa dos campos completos,
`hydrateDeckQuestions` chama `getQuestionsByIdsFromBank`.

O `questionDeck` fica separado de `bankQuestions`:

- uma mudança do listener atualiza o pool e o índice;
- a carta que está na tela continua vindo do deck/snapshot da sessão;
- a reposição silenciosa considera o pool mais recente e exclui IDs já presentes
  no deck;
- a resposta atualiza localmente a carta, o deck e o pool, além de persistir no
  Firestore.

Assim, o desenho atual já contém a distinção necessária para a política de
“fila estável + reposição”, embora o listener ainda alimente o pool global.

## 5. Fluxo mobile: abertura e resolução

O diagrama abaixo descreve o fallback integral/default, com
`VITE_MOBILE_SCOPED_BANK=false` e `VITE_MOBILE_INDEXED_BANK_MODE=off`. No APK
final-on do piloto as flags móveis estão em `on`. Contas fora do escopo não são
consideradas suportadas por este release; se forem ativadas, exigem gate próprio
antes do uso do caminho escopado/indexado.

Entrada principal: `App` → `MobileApp` → `MobileQuestions`.

```text
Capacitor.isNativePlatform()
  └─ MobileApp
      ├─ onAuthStateChanged
      ├─ sem usuário: Login
      └─ usuário autenticado: MobileAppContent
           └─ aba Questões (aberta inicialmente)
                ├─ subjects/documents/masteries: cache e depois leitura padrão
                ├─ listener global de question_bank
                ├─ compacta cada questão recebida para o estado móvel
                ├─ usuário escolhe matéria
                ├─ seleção local de cinco IDs
                ├─ hidratação dos detalhes por IDs (cache-first)
                ├─ resposta transacional
                └─ próxima carta ou busca de novo lote excluindo o deck
```

### 5.1 Metadados mobile

`MobileQuestions.loadQuestions` faz, em paralelo:

- `studyieldService.getSubjects({ source: 'cache' })`;
- `studyieldService.getDocuments(undefined, { source: 'cache' })`;
- `masteryService.getAllMastery({ source: 'cache' })`.

Depois repete os três métodos sem `source` explícito. Nessa segunda chamada o
SDK decide conforme a semântica de `getDocs`; o código não força
`getDocsFromServer`.

Esses dados são aplicados antes ou independentemente da hidratação do banco de
questões. A variável `bankHydrated` só passa a verdadeiro quando o listener
entrega o primeiro evento.

### 5.2 Listener mobile e seleção por matéria

Com as flags padrão desligadas, o mobile também chama `subscribeQuestionBank` sem
escopo de matéria. Portanto,
ao entrar na aba Questões:

1. o Firestore/SDK observa a coleção inteira de `question_bank`;
2. o callback recebe os documentos completos;
3. o componente cria uma projeção compacta de **todas** as questões no estado;
4. a matéria é filtrada em memória por `subjectId` ou, para legado, pela relação
   entre `themeId` e `documents`;
5. `questionModeService` escolhe cinco questões localmente;
6. os detalhes dos IDs escolhidos são carregados com `getQuestionsByIdsFromBank`.

Consequentemente, a implementação atual não busca “somente a matéria clicada”.
Ela baixa/observa o banco inteiro antes de a seleção de matéria acontecer. A
compactação reduz retenção e renderização no React, mas acontece tarde demais
para reduzir a leitura Firestore inicial. O caminho opcional F2.1 assina o escopo
de matéria após a escolha; o caminho F3 pode selecionar pelo índice remoto e
hidratar cinco detalhes. Ambos retornam ao fluxo integral se a consulta, índice,
revisão ou cache forem incompatíveis.

### 5.3 Contrato atual da sessão mobile

O componente mantém:

- `questions`: pool compacto sincronizado;
- `deckQuestions`: fila da sessão;
- `currentDeckIndex`: carta atual;
- `submittedQuestionSnapshot`: cópia da carta exibida durante a gravação;
- `answerSaveLockRef`: trava contra duplo envio;
- `deckOperationIdRef`: invalida respostas de operações antigas;
- `activeDeckSubjectId`: matéria do deck.

O lote inicial é `MOBILE_PREFETCH_BATCH_SIZE = 5`.

Ao responder:

- a carta é copiada para `submittedQuestionSnapshot` antes da operação remota;
- `masteryService.recordQuestionAnswer` faz a transação;
- a resposta retornada atualiza maestria, pool compacto e carta do deck;
- a carta exibida não é substituída por uma mudança externa enquanto o snapshot
  está ativo;
- o lock impede nova submissão concorrente;
- o erro desfaz o estado de submetida e mantém a carta disponível.

Ao avançar:

- se ainda houver carta no lote, só o índice avança;
- no fim do lote, busca cinco novas cartas;
- os IDs de todas as cartas já presentes no deck são passados como exclusão;
- as novas cartas são anexadas somente se ainda não existirem no deck;
- se não houver carta elegível, a interface informa que as disponíveis já foram
  vistas na sessão.

Quando o listener recebe uma nova questão, `questionsRef`/`questions` são
atualizados, mas `deckQuestions` não é reescrito automaticamente. A novidade
pode ser escolhida na próxima reposição, sem trocar a carta em exibição. Uma
questão modificada ou removida também não substitui silenciosamente a carta
atual; exclusão manual da carta atual é uma operação separada.

## 5.4 Aba Progresso

`MasteryDashboard` não cria um banco paralelo. No baseline `off`, ele materializa
o view model a partir de três fontes já carregadas pela página:

- `subjects` define a lista e a ordem das matérias;
- `themes` (`masteryList`) fornece total de respostas, acertos, estado e
  pontuação de maestria;
- `bankQuestions`/`QuestionBankIndex` fornece cobertura: total de questões,
  questões vistas, restantes, acurácia recente e vínculo com tema/subtema.

No modo F4 `on`, `buildAdaptiveProgressBaseViewModelFromCoverages` usa
`themes.questionBankCoverage` para inventário e estatísticas observadas e mantém
os campos atuais de `themes` como fonte de maestria. Matéria e global são
agregados em memória; expandir tema usa os resumos de subtema já carregados, sem
consultar `question_bank`. Cobertura ausente, incompatível ou `dirty` não vira
zero: ativa o fallback legado e registra o motivo.

`buildAdaptiveProgressBaseViewModel`,
`buildAdaptiveProgressBaseViewModelFromCoverages` e
`materializeAdaptiveProgressViewModel` preservam a paridade entre os caminhos.
Abrir a aba Progresso no modo `on` com cobertura limpa não lê documentos de
`question_bank`.

Operações que alteram o progresso:

1. responder uma questão atualiza `question_bank`, `themes` e cria um registro em
   `question_answer_history`;
2. o retorno da transação atualiza imediatamente o estado local;
3. com writes da F4 ativos, a cobertura é atualizada na mesma transação ou passa
   por `dirty -> rebuild -> clean`; sua revisão invalida a materialização;
4. reconstruir a maestria por matéria busca questões/documentos e reagrupa o
   progresso, podendo ser uma operação pesada deliberada;
5. renomear subtema ou mover questão pode atualizar localização e exigir nova
   materialização.

### Histórico global dentro da aba Questões

`GlobalQuestionHistoryPanel` é montado na tela inicial da sessão, mesmo antes de
uma carta ser aberta. Ele chama `masteryService.subscribeQuestionAnswerHistory`
com o intervalo do dia atual e `maxResults: 500`:

- a consulta usa `question_answer_history`, `answeredAt` entre início e fim do
  intervalo e `orderBy('answeredAt', 'desc')`;
- o listener permanece ativo enquanto o painel está montado;
- matéria, tema e texto são filtrados localmente em `records`;
- a lista visual é virtualizada, mas os registros do limite da consulta ficam
  em memória;
- atualizar o intervalo ou clicar em atualizar desmonta e instala nova consulta;
- apagar histórico de uma matéria é outra operação, server-side e global no
  histórico, que filtra os registros depois para reconhecer dados legados.

Esse listener é separado do listener integral de `question_bank`, mas faz parte
do custo de abrir a aba Questões e deve ser contado em qualquer diagnóstico de
lentidão ou chamadas Firebase.

## 5.5 Aba Manutenção

`QuestionMaintenancePanel` concentra operações que não são carregamento normal:

- criar/excluir matéria;
- consultar resumo de exclusão;
- apagar questões de uma matéria ou todo o banco;
- apagar histórico de uma matéria;
- resetar progresso de uma matéria ou globalmente;
- reconstruir maestria;
- exportar questões, CSV, backup completo e diagnóstico.

As ações destrutivas usam `dataSafetyService`, safety snapshot e batches. A
maioria das ações de reset/exclusão precisa ler a coleção integralmente ou
carregar o contexto completo para lidar com questões legadas sem `subjectId`.
Essas leituras não devem ser confundidas com o custo da abertura normal, mas
precisam ser preservadas no mapa para que uma otimização não remova a proteção
contra exclusão fora do escopo.

## 5.6 Aba Conquistas

`AdaptiveAchievementsPanel` recebe `masteries` e, no caminho legado, a projeção
de `bankQuestions` já disponível. Ele carrega o histórico semanal por
`weeklyAchievementService` e sincroniza o estado salvo em
`adaptiveAchievementService`. No modo F4 `on`, cobertura em `themes` substitui a
necessidade do pool integral.

### Abertura da aba

- `syncUnlocked` lê primeiro `adaptive_achievement_state/summary`, os estados por
  tema e os documentos de `adaptive_achievements`; cobertura em `themes` fornece
  as contagens observadas necessárias.
- Até 500 registros de `question_answer_history` são lidos somente para migrar
  usuários que ainda não possuem o resumo incremental. Depois da migração, a
  abertura normal não volta a reconstruir o estado a partir desses registros.
- O painel não chama mais `forEachQuestionBankBatch` e não precisa receber um
  `Question[]` global no modo `on`.
- `weeklyAchievementService.getMedalHistory` lê o primeiro registro de
  `question_answer_history` e consulta contagens por semana usando
  `getCountFromServer`.
- O mural lê `adaptive_achievements` para conquistas desbloqueadas.

### Depois de responder

`adaptiveAchievementService.syncAfterAnswer` não refaz a sincronização integral:

- carrega ou reutiliza a sessão de conquistas em memória;
- depois que a sessão está aquecida, lê apenas `summary` e o documento do tema
  atual na transação;
- atualiza esses dois estados incrementais;
- avalia candidatos localmente com a questão/maestria já retornadas;
- grava em `adaptive_achievements` somente conquistas recém-desbloqueadas.

Na primeira resposta de um usuário sem `adaptive_achievement_state/summary`,
`loadAchievementSession` também lê o resumo (se existir), todos os desbloqueios
e até 500 históricos para criar a migração inicial; grava o resumo criado. Essa
é uma exceção de aquecimento/migração, não o custo de cada resposta posterior.

Esse caminho é importante para o controle de custo: a resposta não deve chamar
novamente a leitura integral do banco apenas para atualizar uma conquista.

### Fan-out de uma resposta

O caminho de resposta não é idêntico no web e no Android:

```text
Web useAdaptiveSessionActions
  ├─ masteryService.recordQuestionAnswer
  │    ├─ lê questão + maestria + documento opcional em transação
  │    ├─ atualiza question_bank + themes
  │    └─ cria question_answer_history
  └─ adaptiveAchievementService.syncAfterAnswer (assíncrono)
       ├─ usa sessão de conquistas ou faz aquecimento/migração
       ├─ atualiza estado incremental summary + tema
       └─ grava somente conquistas recém-desbloqueadas

Android MobileQuestions
  └─ masteryService.recordQuestionAnswer
       ├─ lê questão + maestria + documento opcional em transação
       ├─ atualiza question_bank + themes
       └─ cria question_answer_history
```

O fluxo `MobileQuestions` atualmente não chama
`adaptiveAchievementService.syncAfterAnswer` e não monta o painel de Conquistas;
portanto, a atualização incremental de conquistas descrita acima é um
comportamento do fluxo web. Isso é uma lacuna funcional a considerar em qualquer
proposta que pretenda equivalência completa entre web e Android.

## 5.7 Aba Flashcards embutida

`FlashcardsWorkspace embedded` reutiliza o módulo de flashcards dentro da página
de Questões. Ele não usa `question_bank`; possui armazenamento e cache próprios:

```text
FlashcardsWorkspace
 ├─ FlashcardService.getUserDecks() → users/{uid}/decks
 ├─ FlashcardService.getDeckCards()/getDueCards*() → users/{uid}/cards
 ├─ FlashcardMemoryCache (TTL de 60 s e deduplicação de requests)
 └─ DiscursiveFolderService/DiscursiveManager
      ├─ users/{uid}/discursive_folders
      └─ users/{uid}/discursive_questions
```

Comportamentos relevantes:

- decks são lidos com `orderBy('createdAt', 'desc')`, com fallback para leitura
  sem índice e ordenação no cliente;
- cards de um deck são filtrados por `deckId`;
- cards vencidos usam `deckId in [...]`, `nextReview <= now` e ordenação;
- a lista inicial não calcula vencidos; a ação explícita da lista consulta
  somente as árvores do filtro visível e abrir um deck consulta somente sua
  subárvore, usando `getCountFromServer` por deck, cache TTL de 60 s,
  deduplicação e concorrência máxima de seis;
- o gerenciador global usa paginação de 100 cards; backups podem ler todos;
- revisar um card atualiza somente o documento do card e o cache correspondente;
- deletar um deck carrega decks e cards relacionados e exclui em batches;
- importar/substituir backup é deliberadamente global e destrutivo.

Flashcards, portanto, faz parte do aplicativo de Questões visualmente, mas não
compartilha o listener nem o pool de `question_bank`. Qualquer proposta de
otimização precisa declarar se está falando de questões adaptativas ou de
flashcards, para não misturar os dois contratos de cache.

## 5.8 Ciclo de montagem das abas

Um detalhe importante para interpretar o custo: trocar a aba visual não equivale
a montar/desmontar a página inteira.

```text
AdaptiveStudyPage monta uma vez
 ├─ sempre: metadados + useAdaptiveBankController + listener question_bank
 ├─ sempre: índices e view models locais de sessão/progresso
 └─ somente a aba ativa:
      ├─ estudo: sessão e, no início, histórico global em tempo real
      ├─ banco: painel de busca/edição usando o pool já sincronizado
      ├─ progress: MasteryDashboard usando view model local
      ├─ maintenance: resumo de exclusão ao entrar + ações sob demanda
      ├─ achievements: carga do mural e histórico semanal
      └─ flashcards: FlashcardWorkspace e cache próprio
```

Na prática, abrir a aba **Banco** não é o momento em que o listener começa: ele
normalmente já foi instalado quando `AdaptiveStudyPage` montou. Da mesma forma,
abrir **Progresso** não deveria buscar novamente o banco; o trabalho principal é
materialização local. Já **Conquistas**, **Flashcards** e o **Histórico** possuem
leituras próprias quando seus componentes entram no ciclo de montagem.

## 6. Inventário de operações de leitura e escrita

As quantidades abaixo são comportamento esperado, não uma medição de uma conta
específica. “Integral” significa que a consulta não possui filtro de matéria,
tema, deck ou IDs. As primeiras linhas são do núcleo adaptativo; as últimas
linhas registram as abas Progresso, Conquistas e Flashcards.

| Origem/ação | Serviço ou hook | Coleção e método | Fonte/escopo | Dados mantidos | Escritas/efeitos | Risco principal |
| --- | --- | --- | --- | --- | --- | --- |
| Abrir Banco web | `AdaptiveStudyPage` | `subjects`, `documents`, `themes` via `getDocsFromCache` e `getDocsFromServer` | Cache e servidor; sem `question_bank` | Metadados e maestria completos | Atualiza estados de metadados | Repetição das três leituras ao montar a página. |
| Pesquisar/filtrar Banco | `QuestionBankPanel` → `questionBankSearchClient`/`QuestionBankSearchEngine` | Nenhuma consulta Firestore nova | Pool, índices e resumos já recebidos; Worker quando disponível, fallback assíncrono no WebView | IDs/resumos elegíveis e resultado da busca | Atualiza apenas filtros/seleção locais | Custo é CPU, cópia para Worker e renderização; não é leitura Firebase. |
| Abrir Questões mobile | `MobileQuestions.loadQuestions` | Mesmas três coleções via `getDocsFromCache` e `getDocs` | Cache explícito e fonte padrão; sem `question_bank` | Metadados e maestria completos | Atualiza estado mobile | A segunda fonte não é explicitamente server-only. |
| Sincronização normal web/mobile | `questionBankRealtimeRepository` | `onSnapshot(collection(.../question_bank))` | Listener integral por usuário | Snapshot completo no SDK; pool web completo ou pool mobile compacto | `added/modified/removed` no pool/índice | Custo inicial e memória crescem com o banco; qualquer mudança é distribuída aos assinantes. |
| Pool mobile F2.1 | `useMobileQuestionIndexScope`/`questionBankRealtimeRepository` | `onSnapshot` em `question_bank` com `subjectId` | `uid + subjectId`, quando `VITE_MOBILE_SCOPED_BANK=true` | Pool escopado com fallback integral | Atualiza geração/cache do escopo | Ativo no APK final-on do piloto; qualquer divergência retorna ao fallback. |
| Seleção mobile F3 | `questionBankIndexRealtimeRepository` + `questionModeService` | `onSnapshot` em `question_bank_index` com matéria e `componentKeys` | `uid + subjectId + componentes`, fatiado em grupos de até 30 | Candidatos leves; sem conteúdo privado | Seleção local; hidrata cinco IDs por detalhe | Erro, schema incompatível, índice vazio ou revisão divergente ativam fallback F2. |
| Dual-write F3 | `questionBankIndexSync` e escritores adaptativos | `set`/patch/delete pareado em batch/transação | Mesmo usuário e questão do detalhe | Índice v2 derivado; detalhe continua autoritativo | Acrescenta operação de índice por mutação | Ativo no site principal e APK do piloto; contas fora do escopo não são alvo deste release. |
| Atualizar manualmente banco web | `useAdaptiveBankController.loadBankQuestions` | `forEachQuestionBankBatch` com `orderBy(documentId)`, `startAfter`, `limit(250)` | Servidor, todas as páginas | Array completo e índice de busca | Reseta cliente de busca e substitui `bankQuestions` | Leitura integral deliberada; usada para refresh explícito. |
| Exportar diagnóstico | `AdaptiveStudyPage.handleExportAdaptiveDiagnostic` | `forEachQuestionBankBatch` | Servidor, todas as páginas | Resumos sanitizados | Download local do relatório | Não é fluxo normal, mas pode gerar muitas leituras. |
| Abrir lote de sessão | `questionBankIndexSessionRepository` + `questionModeService` | Listener leve por matéria/componentes ou global explícito; depois `getQuestionsByIdsFromBank` | Cache de matéria: até dois escopos por usuário/5 min; global não é retido; detalhes cache-first | Candidatos leves e até cinco detalhes | Preenche apenas LRU/deck no modo `on` | Fallback legado ocorre se cobertura/índice não estiver pronto. |
| Reposição da sessão | `MobileQuestions.handleNextQuestion` ou `useAdaptiveSessionActions` | Seleção local + `getQuestionsByIdsFromBank` quando necessário | Pool atual, excluindo IDs do deck | Próximo lote | Anexa somente IDs novos ao deck | Se o pool global estiver desatualizado, novidades aguardam listener; se estiver atualizado, entram sem repetir o deck. |
| Buscar por ID/prévia | `studyieldService.getQuestionByIdFromBank` | `getDoc` por documento | Memória → `getDocFromCache` → fallback servidor | Uma questão completa | Lembra no LRU | Baixo volume por chamada; fallback pode ocorrer sem IndexedDB. |
| Buscar por material | `getQuestionsByDocumentId` | `where('themeId', '>=', prefix)`, `where('themeId', '<', fim)` | Servidor, um material | Todas as questões do documento | Lembra no LRU, limitado aos 128 mais recentes | Filtrada, mas pode ser grande; depende de `themeId` consistente. |
| Buscar por temas | `getQuestionsByThemeIds` | Uma consulta server por `themeId` (`Promise.all`) | Servidor, temas fornecidos | Questões dos temas informados | Lembra no LRU | Muitas consultas paralelas se houver muitos temas. |
| Importar questões | `saveQuestionsToBank` | `getQuestionsByIdsFromBank(..., 'server')`; depois `getDocsFromServer` por cada `themeId` de destino | IDs do lote e temas de destino; não percorre o banco inteiro para deduplicação | Questões existentes e proprietários de duplicatas | `writeBatch` de até 450 quando as escritas F3 estão desligadas; com dual-write ativo, usa no máximo 220 pares detalhe+índice | Leitura cresce com IDs/temas do lote, não com toda a coleção; reimportação preserva progresso existente. |
| Responder questão | `masteryService.recordQuestionAnswer` | Transação em uma questão, um tema, opcionalmente um documento; grava histórico | Leituras pontuais transacionais | Questão/maestria atuais | Atualiza `question_bank`, `themes`, cria `question_answer_history` e, com `VITE_QUESTION_BANK_INDEX_WRITES=true`, atualiza o índice na mesma transação | Replay idempotente não reescreve; leitura é necessária para validar gabarito e progresso. |
| Atualizar duração | `updateQuestionAnswerDuration` | Transação em questão e histórico por ID | Pontual | Uma questão e um histórico | Atualiza duração e patch estatístico do índice quando habilitado | Segunda operação após resposta se a duração for registrada. |
| Editar questão | `updateQuestionInBank` e ações de banco | `getDoc`/transação por ID, depois update | Pontual | Questão editada | Atualiza conteúdo/progresso, `detailRevision` e patch do índice quando habilitado; atualiza LRU | Listener propaga a modificação aos pools. |
| Mover/organizar/classificar | `useBankComponentActions`, `questionOrganizationService`, `canonicalComponentsService` | Detalhes por IDs; em algumas rotinas `getQuestionDocsForSubject` | Mistura filtrado e integral; ver seção 7 | Questões necessárias à operação | Batches de updates em `question_bank` e patches de localização/componentes do índice quando habilitado | Algumas classificações relêem todo o banco para resolver legado. |
| Excluir questão | `deleteQuestionFromBank` | Documento por ID e `deleteDoc` | Pontual | Nenhum payload após a exclusão | Remove LRU e o índice pareado quando habilitado; listener envia `removed` | O deck atual só é ajustado pela ação explícita. |
| Limpar matéria/documento | `clearSubjectQuestions`, `deleteDocument` | `loadSubjectDeletionContext` inclui `question_bank` inteiro, além de documentos, histórico, temas e componentes | Servidor, integral para localizar legado; filtra depois por matéria | Contexto completo e referências a apagar | Safety snapshot e deletes em batches | Alto custo; necessário para segurança/compatibilidade atual. |
| Limpar banco/progresso global | `clearAllQuestions`, `resetAllQuestionProgress` | `getDocsFromServer(collection(question_bank))` | Servidor, integral | Todos os docs/refêrencias | Safety snapshot, delete ou reset em batch | Operação explicitamente destrutiva e integral. |
| Backup/restauração/manutenção | `fullBackupCollectors`, `fullBackupRestore`, `fetchBankQuestionsByComponent` e painéis auxiliares | `forEachQuestionBankBatch` | Cache ou servidor, todas as páginas | Processamento em lotes | Exportação, restauração ou diagnóstico | Não deve ser confundido com abertura normal; custo proporcional ao banco. |
| Abrir Progresso | `MasteryDashboard` + `progressViewModel` | No modo `on`, somente `subjects`, `documents` e `themes.questionBankCoverage` | Memória | Rollups global/matéria/tema; subtemas já agregados | Nenhuma escrita | Ausente/incompatível/dirty ativa fallback; nunca é mostrado como zero real. |
| Abrir histórico da sessão | `GlobalQuestionHistoryPanel` → `subscribeQuestionAnswerHistory` | `question_answer_history` com `answeredAt`, `orderBy` e limite 500 | Listener filtrado por intervalo do dia; filtros de matéria/tema/texto são locais | Até 500 registros do intervalo | Nenhuma escrita | É uma leitura/listener adicional ao abrir Questões; trocar intervalo reinstala a consulta. |
| Reconstruir progresso | `useAdaptiveMaintenanceActions` → `masteryService` | `getQuestionsByDocumentId`/`getQuestionsByThemeIds` e documentos | Servidor, escopos do material/tema | Questões para reagrupar maestria | Atualiza `themes` em batches | Operação de manutenção pode ler muitos documentos. |
| Abrir Conquistas | `AdaptiveAchievementsPanel` | `adaptive_achievement_state`, temas de atividade, `themes.questionBankCoverage` e conquistas salvas | Estado incremental; histórico limitado somente na migração sem resumo | Progresso de conquistas e histórico semanal | Pode semear o resumo/atividade e gravar novos marcos | Não possui fallback integral próprio de `question_bank`. |
| Atualizar conquista após resposta | `adaptiveAchievementService.syncAfterAnswer` | Transação em `adaptive_achievement_state/summary` e tema; opcional leitura de histórico/estado inicial | Pontual/incremental após aquecimento | Estado de sequência e atividade do tema | Atualiza estado e novas conquistas | Deve permanecer incremental; não reabrir o banco integral. |
| Abrir Flashcards | `FlashcardsWorkspace` → `FlashcardService.getUserDecks` | `users/{uid}/decks`, `getDocs(orderBy createdAt)` com fallback | Cache TTL 60 s; coleção de decks do usuário | Lista/hierarquia de decks | Nenhuma | Quantidade de decks normalmente pequena; fallback sem índice ordena no cliente. |
| Abrir cards de deck | `FlashcardService.getDeckCards` | `users/{uid}/cards`, `where('deckId', '==', id)` | Cache TTL 60 s por deck ou leitura filtrada | Cards do deck | Nenhuma | Volume proporcional ao deck, não ao banco de questões. |
| Revisar flashcard | `FlashcardService.updateCard`/sessão de revisão | `updateDoc` no card por ID | Pontual | Card atualizado no cache | Agenda `nextReview`, histórico e estado | Não deve recarregar todos os cards após cada resposta. |
| Cards vencidos | `getDueCardsByDeckIds`/`getDueCountByDeckIds` | Query por `deckId`, `nextReview`; contagem server somente para IDs explícitos | Cache TTL 60 s, deduplicação e até seis contagens concorrentes | Cards vencidos ou contagens | Nenhuma | Uma subárvore grande ainda gera uma contagem por deck quando solicitada. |
| Gerenciador global/backup Flashcards | `getUserCardsPage`, `getAllUserCards`, `exportFullBackup`, `replaceFromBackup` | `cards` paginado ou coleção inteira | Páginas de 100 ou leitura integral deliberada | Cards + caminho do deck | Batches de até 450 no replace | Operação global; não faz parte da abertura de Questões adaptativas. |

## 7. Leituras integrais ainda existentes

Os pontos abaixo fazem leitura integral de propósito ou por compatibilidade. Eles
precisam aparecer em qualquer plano de economia de leituras, pois trocar somente
o listener não elimina esses caminhos:

### 7.1 Rotinas de serviço

- `loadAllQuestionsFromBank` é usado por `getAllQuestionsFromBank` (cache) e
  `refreshAllQuestionsFromBank` (servidor).
- `forEachQuestionBankBatch` pagina toda a coleção em blocos de até 250, com
  `orderBy(documentId())`; é usado por refresh manual, diagnóstico, backup,
  restauração, conquistas, configurações de leech, IA/debate e ferramentas.
- `loadSubjectDeletionContext` lê em paralelo toda a coleção de questões,
  histórico e temas, além dos documentos/componentes, para filtrar depois e
  proteger operações destrutivas que precisam reconhecer dados legados.
- `canonicalComponentsService.getQuestionDocsForSubject` lê todo o banco e
  todos os documentos porque ainda resolve a matéria pelo documento quando a
  questão não possui `subjectId`.
- `clearAllQuestions` e `resetAllQuestionProgress` explicitamente leem toda a
  coleção no servidor antes de apagar ou resetar.

### 7.2 Chamadores indiretos catalogados

| Arquivo | Uso |
| --- | --- |
| `src/hooks/adaptive/useAdaptiveBankController.ts` | Refresh manual, hidratação por IDs, refresh de uma questão e listener normal. |
| `src/components/features/adaptive/AdaptiveStudyPage.tsx` | Exportação de diagnóstico paginado. |
| `src/components/features/gamification/AdaptiveAchievementsPanel.tsx` | Reconciliação/contagem de conquistas. |
| `src/components/features/python/ai-debate/service.ts` | Fornecimento de questões ao debate. |
| `src/components/features/settings/QuestionLeechSettingsPanel.tsx` | Configuração/varredura de leeches. |
| `src/services/masteryService.ts` | Rebuild de maestria, busca por temas/documentos e ferramentas de seleção. |
| `src/services/questionModeService.ts` | Seleção local e hidratação dos IDs que formarão o deck. |
| `src/services/adaptiveQuestionImportService.ts` | Ponte da importação para `saveQuestionsToBank`. |
| `src/services/canonicalComponentsService.ts` | Catálogo/classificação e compatibilidade de questões legadas. |
| `src/utils/store/fullBackupCollectors.ts` e `fullBackupRestore.ts` | Backup e restauração completos. |
| `src/services/questionOrganizationService.ts` | Organização, movimentação e detalhes por IDs. |
| `src/utils/adaptive/bankThemeOperations.ts` e `bankMoveOperations.ts` | Operações de tema/movimentação que carregam questões por tema ou IDs. |
| `src/hooks/adaptive/useAdaptiveImportActions.ts`, `useAdaptiveMaintenanceActions.ts` e `useBankComponentActions.ts` | Importação/manutenção que carregam somente IDs quando possível. |

### 7.3 Leituras integrais e paginadas do Flashcards embutido

O módulo embutido tem seu próprio conjunto de operações globais:

- `FlashcardService.getAllUserCards` carrega todos os decks e todos os cards para
  o gerenciador completo;
- `getUserCardsPage` usa páginas de 100 cards para a navegação global;
- `exportFullBackup` carrega todos os decks e cards;
- `replaceFromBackup` lê o estado atual completo antes de apagar e recriar em
  batches;
- `deleteDeck` carrega a lista de decks e consulta cards dos decks descendentes
  em grupos de até 30 IDs;
- `getDueCountByDeckIds` faz contagem server somente para IDs explicitamente
  solicitados, com cache TTL de 60 segundos, deduplicação e concorrência máxima
  de seis; montar a lista não chama essa API.

Essas leituras são independentes do listener de `question_bank`. O fato de as
abas aparecerem juntas não significa que abrir Progresso ou Flashcards precise
reler questões adaptativas; a implementação deve preservar essa separação.

## 8. Dependências entre módulos

```text
App
 └─ MobileApp (somente Capacitor nativo)
     └─ MobileQuestions
         ├─ studyieldService
         ├─ masteryService
         ├─ questionModeService
         ├─ questionModeDeck/questionBankIndex (seleção local)
         └─ questionBankRealtimeRepository

AdaptiveStudyPage (web)
 └─ useAdaptiveBankController
     ├─ questionBankRealtimeRepository
     ├─ questionBankSearchClient / questionBankSearchEngine
     ├─ QuestionBankIndexStore / questionBankIndex
     ├─ studyieldService
     ├─ masteryService
     ├─ ações de importação, manutenção e organização
     ├─ useAdaptiveSessionActions/useAdaptiveDeck
     ├─ GlobalQuestionHistoryPanel → masteryService.subscribeQuestionAnswerHistory
     ├─ progressViewModel/MasteryDashboard
     └─ AdaptiveAchievementsPanel

AdaptiveStudyPage (abas embutidas)
 └─ FlashcardsWorkspace
     ├─ FlashcardService
     ├─ FlashcardMemoryCache
     ├─ DeckList/CardList/ReviewSession
     └─ DiscursiveFolderService/DiscursiveManager

studyieldService
 ├─ Firebase Firestore (consultas, transações e batches)
 ├─ questionBankMemoryCache (detalhes LRU)
 ├─ questionBankReadMetrics (contagem local)
 └─ questionSessionPerformanceMetrics (tempo de seleção/hidratação)

Firebase config
 ├─ Auth persistence
 └─ Firestore IndexedDB/memory persistence

questionBankSessionIsolation
 ├─ limpa listener e cache ao logout/troca de usuário
 ├─ limpa índice de busca
 └─ comunica limpeza entre abas via BroadcastChannel/storage event
```

### 8.1 Isolamento de usuário

`installQuestionBankSessionIsolation` é instalado no `App`. Ao trocar de usuário
ou sair, ele limpa:

- listeners do `questionBankRealtimeRepository`;
- `questionBankMemoryCache`;
- índice de busca;
- métricas locais do banco.

O evento entre contextos transporta somente um comando de limpeza, não dados de
questões. Isso evita que pool, detalhes ou índices do usuário anterior sejam
reutilizados pelo próximo usuário.

## 9. Contrato que uma futura solução deve preservar

Este é o comportamento funcional observado e a preocupação de produto que não
pode ser perdida ao reduzir leituras:

1. O lote inicial de sessão contém cinco cartas (`MOBILE_PREFETCH_BATCH_SIZE` no
   mobile e lote equivalente no fluxo adaptativo web).
2. A seleção pode ser feita localmente a partir de pool/índice, mas os detalhes
   completos da carta são hidratados por ID antes de exibi-la.
3. Ao responder, a carta exibida é preservada em snapshot enquanto a transação
   grava; uma alteração externa não pode trocar o enunciado sob o usuário.
4. O ID da questão atual e os IDs já presentes no deck são excluídos da busca de
   reposição.
5. Mudanças do listener atualizam pool, cache/índice e dados de progresso; não
   devem reordenar nem substituir silenciosamente a carta atual.
6. Questões novas podem entrar na fila de reposição depois que o buffer atual
   acabar, sem duplicar IDs que já estão na sessão.
7. A sessão não deve repetir uma questão elegível enquanto houver outra questão
   elegível não utilizada no ciclo, respeitando as regras existentes de cooldown,
   leech, componentes e maestria.
8. Falha de rede durante a resposta não pode perder a carta nem liberar um duplo
   envio acidental.
9. Cache deve ser tentado antes do servidor quando a operação for de detalhe e
   isso não comprometer consistência.
10. Toda operação destrutiva continua exigindo safety snapshot e suas proteções
    existentes.
11. A aba Progresso deve reutilizar a projeção sincronizada e recalcular localmente
    cobertura/maestria sem disparar uma leitura integral apenas ao ser aberta.
12. A resposta deve atualizar o progresso e as conquistas de forma incremental;
    não deve reavaliar o banco inteiro por causa de uma única resposta.
13. Flashcards deve manter seu cache e suas coleções separados do `question_bank`,
    mesmo quando renderizado na mesma página.
14. Quando F3 estiver habilitada, `question_bank` continua autoritativo; o índice
    remoto contém somente o contrato v2 leve, usa `detailRevision` para validar a
    hidratação e volta ao pool F2/integral se houver divergência, erro ou schema
    incompatível.

## 10. Observabilidade existente e limites

### 10.1 `questionBankReadMetrics`

Arquivo: `src/services/questionBankReadMetrics.ts`.

Mantém em `sessionStorage`:

- consultas e documentos vindos de cache;
- consultas e documentos vindos do servidor;
- hits na memória;
- hits no cache de detalhes;
- fallbacks de detalhe para servidor;
- refreshes manuais;
- eventos de listener e documentos contabilizados como server.

É uma contagem do cliente, não uma fatura do Firebase. Ela não mede bytes,
latência de rede, retries internos, leituras feitas por outro contexto nem todos
os custos derivados de uma transação reexecutada.

### 10.2 Métricas do listener

Arquivo: `src/services/questionBankRealtimeRepository.ts`.

Para cada usuário registra snapshot count, quantidade de documentos, quantidade
da última mudança, origem, bytes JSON estimados, delta aproximado de heap e
estimativa de armazenamento. O valor é estimativo: não é um heap profiler nem
uma medição de bytes cobrados pelo Firestore.

### 10.3 Métricas da sessão

Arquivo: `src/services/questionSessionPerformanceMetrics.ts`.

Registra contagem e duração da construção do modelo, seleção, hidratação e
materialização de progresso. A ferramenta de desempenho existente testa massas
de 547, 5.000 e 20.000 questões para o trabalho local, mas não mede o tempo do
listener, rede ou WebView do tablet.

### 10.4 Trace da Fase 0

`src/services/questionBankPhase0Trace.ts` adiciona instrumentação local opt-in
por execução para autenticação, metadados, listener, compactação/índice, seleção,
hidratação, primeira pintura, reposição, storage e painéis. O trace é sanitizado
e limitado, sem enunciados ou respostas. As comparações Web e Android
ligado/desligado e o Usage agregado já foram registrados. Para o piloto restrito,
retry/paridade real e rollback já foram aprovados; troca de segundo UID e perfil
de heap ficam para expansão multiusuário ou investigação de desempenho.
Consultar `specs/0016-instrumentacao-local-fase-0.md` para o protocolo histórico.

## 11. Fatos confirmados e hipóteses

### Fatos confirmados no código

- O modo default de web e mobile continua integral por usuário; F2.1 oferece um
  caminho mobile escopado e F4 oferece o caminho web `shadow|on`. No piloto,
  ambas as flags estão em `on`; fora dele, o fallback integral continua válido.
- No caminho integral, o mobile compacta depois do recebimento; no caminho F2.1/F3
  pode consultar metadados escopados/projetados depois da escolha da matéria.
- Detalhes de cartas são buscados por IDs, com cache-first e fallback por lotes.
- O cache de detalhes é LRU limitado a 128 questões.
- O Firestore nativo tenta cache persistente IndexedDB em aba única.
- O deck é estado separado do pool e possui exclusão de IDs já carregados.
- Respostas usam transação em questão/maestria/histórico.
- Há rotinas administrativas explicitamente integrais.
- Progresso é calculado localmente a partir de maestria + projeção do banco.
- Conquistas possuem estado incremental e caminho específico após resposta.
- Flashcards usa `decks`/`cards` e cache TTL próprio, não o listener de questões.
- `question_bank` permanece a fonte autoritativa; `question_bank_index` é uma
  projeção v2 derivada, reconstruível e sem conteúdo privado.
- A projeção remota e os escritores pareados existem no checkout; no piloto as
  flags de escrita/consumo estão ligadas, e o fallback continua disponível.
- A seleção remota consulta o recorte leve completo, fatia `array-contains-any`
  em grupos de até 30, deduplica IDs e hidrata inicialmente cinco detalhes; não
  usa `limit(5)` como substituto do agendador.
- O pool multi-componente aplica matéria ∩ união dos componentes; a janela
  persistida de respostas tem até 15 eventos temporais, e o adaptador mobile
  preserva a janela efetiva de 10.

### Hipóteses que precisam de medição antes de uma solução

- Qual parte da lentidão do tablet vem de rede, parsing do snapshot, construção
  do índice ou renderização React.
- Quantos documentos existem no banco de cada usuário e qual o tamanho médio do
  documento completo.
- Se o cache IndexedDB do WebView está disponível, aquecido e dentro da quota.
- Quantas mudanças reais ocorrem enquanto uma sessão está aberta.
- Se a consulta por matéria seria suficientemente seletiva para reduzir custo,
  considerando questões sem `subjectId`.

## 12. Lacunas e restrições conhecidas

1. Questões legadas foram localizadas no UID piloto: o censo pós-F1 confirmou
   `legacy_fill=0`, `source_only=0`, `conflict=0`, `unresolved=0` e `orphan=0`.
   Outras contas ainda precisam de censo e backfill individual.
2. O índice composto da consulta F3 foi validado no Emulator, publicado no
   projeto Firebase e conferido em `READY`. As regras também foram publicadas.
3. O listener web continua integral em `off|shadow`; em `on`, fica restrito ao
   Banco ou ao fallback temporário. Sessões usam consulta leve escopada antes da
   hidratação dos detalhes.
4. O índice local e a projeção remota são derivados e reconstruíveis; em caso de
   índice vazio, schema incompatível, erro ou revisão divergente, o fallback
   integral/escopado da F2 deve ser usado.
5. Rotinas de exclusão, reset, backup, diagnóstico e algumas classificações
   precisam localizar dados legados e ainda fazem leituras integrais.
6. A contagem de `questionBankReadMetrics` é por contexto de sessão e pode ser
   limpa na troca de usuário; não é um histórico permanente de cobrança.
7. O baseline real do tablet foi registrado em sete execuções cold, warm e
   offline; o canary shadow abriu uma carta e a recuperação online após retry
   foi confirmada. As métricas de custo continuam agregadas pelo projeto.
8. A aba Flashcards tem operações globais próprias (backup, gerenciamento global
   e exclusão recursiva) que podem ser pesadas, mas não são leituras de questões
   adaptativas.
9. Backfill, duas reconciliações, gate e índice `READY` da F3 já foram
   comprovados no piloto. Paridade real com `nowMs`, recuperação no tablet e
   smoke de rollback foram concluídos antes do final-on.
10. F4 está ativa no piloto pela spec 0022. Na F5, hidratação já é baseline e Conquistas Web foi absorvida pela
    F4; metadados, histórico paginado, Conquistas Android, invalidação de
    hidratação e cache residual de Conquistas Web já possuem specs
    0024/0026/0023/0027/0028 implementadas localmente. Restam gates operacionais
    e medições manuais opcionais. F6 está implementada pelas specs 0029–0031 e
    suas ações seguras foram usadas no piloto; a rota filtrada em `on` ficou para
    release separado. F7 está implementada
    localmente pela spec 0032, sem alterar coleções ou métricas adaptativas. A
    spec 0033 corrige a entrada com metadados legados ausentes; o canary
    autenticado abriu carta e telas principais sem erro `localeCompare`.

## 13. Critérios para futuras propostas

Qualquer alteração posterior no carregamento deverá documentar, antes do código:

- orçamento de leituras por abertura, matéria selecionada, lote e resposta;
- fonte de cada leitura e condição de fallback para servidor;
- comportamento para documentos sem `subjectId`;
- criação/uso de índices Firestore necessários;
- política de invalidação do cache e do listener ao trocar matéria/usuário;
- contrato de sessão estável e reposição de novidades;
- garantia de não repetir IDs enquanto houver candidatos elegíveis;
- impacto sobre importação, edição, organização, backup, reset e exclusão;
- impacto separado nas abas Progresso, Conquistas e Flashcards;
- testes de leitura (cache/server/listener), concorrência de resposta, chegada de
  nova questão durante a sessão, remoção/modificação da carta atual e troca de
  usuário;
- testes de contagem incremental de conquistas, reconstrução de maestria e cache
  TTL/paginação dos flashcards;
- como será comparado o tempo de abertura e a memória no tablet antes/depois.

## 14. Rastreamento e validação desta documentação

O mapa foi conferido contra:

- `src/components/features/adaptive/AdaptiveStudyPage.tsx`;
- `src/hooks/adaptive/useAdaptiveBankController.ts`;
- `src/components/mobile/questions/MobileQuestions.tsx`;
- `src/services/questionBankRealtimeRepository.ts`;
- `src/services/questionBankMemoryCache.ts`;
- `src/services/questionBankReadMetrics.ts`;
- `src/services/questionSessionPerformanceMetrics.ts`;
- `src/services/studyieldService.ts`;
- `src/services/masteryService.ts`;
- `src/services/questionModeService.ts`;
- `src/services/questionBankSessionIsolation.ts`;
- `src/utils/adaptive/questionBankIndex.ts`;
- `src/utils/adaptive/sessionDeckFlow.ts`;
- `src/utils/adaptive/progressViewModel.ts`;
- `src/services/adaptiveAchievementService.ts`;
- `src/services/weeklyAchievementService.ts`;
- `src/components/features/gamification/AdaptiveAchievementsPanel.tsx`;
- `src/components/features/flashcards/service.ts`;
- `src/components/features/flashcards/components/DiscursiveFolderService.ts`;
- `src/services/questionBankIndexProjection.ts`;
- `src/services/questionBankIndexSync.ts`;
- `src/services/questionBankIndexRealtimeRepository.ts`;
- `src/services/questionBankIndexFeatureFlags.ts`;
- `src/services/questionBankCoverageFeatureFlags.ts`;
- `src/services/questionBankCoverageRebuildService.ts`;
- `src/services/questionBankIndexSessionRepository.ts`;
- `src/utils/adaptive/questionBankCoverage.ts`;
- `src/components/mobile/questions/useMobileQuestionIndexScope.ts`;
- `src/services/questionBankPhase0Trace.ts`;
- `src/utils/adaptive/questionLocationResolver.ts`;
- `functions/scripts/question-bank-rollout.js` e seu teste do Emulator;
- `scripts/question-bank-rules-emulator.test.mjs`;
- `src/components/features/adaptive/AdaptiveSessionStartPanel.tsx`;
- `src/components/features/adaptive/GlobalQuestionHistoryPanel.tsx`;
- `src/utils/adaptive/sessionSidePanelData.ts`;
- `functions/scripts/question-bank-index-backfill.js`;
- `firestore.rules` e `firestore.indexes.json`;
- specs `0016`–`0034` e os documentos de fase em
  `docs/fases-matriz-inconsistencias/`;
- testes `question-bank-realtime-repository`, `question-bank-memory-cache`,
  `question-bank-read-metrics`, `question-session-performance`,
  `adaptive-progress-view-model`, `adaptive-achievements`, `weekly-achievements`,
  `adaptive-flashcards-tab`, `flashcards-service` e os testes mobile/adaptativo
  relacionados.

O baseline deste mapa continua descrevendo o comportamento integral/default, mas
o checkout também contém as implementações locais de F0, F1, F2.0, F2.1, F3, F4,
F6 e o orquestrador operacional registrado nas specs 0016–0034. Essas
implementações são compatíveis e ficam protegidas por flags/fallback; o mapa não
afirma que qualquer backfill, deploy, medição de tablet ou ativação de produção
tenha ocorrido. O Emulator e o build Android citados em 14.1 são validações
locais, não evidência de promoção real.

### 14.1 Validações registradas

- 🟢 Testes focados de projeção, seleção, dual-write, batches, cache e escopo
  mobile: aprovados conforme `specs/0021-projecao-remota-consumo-fase-3.md`.
- 🟢 `npm run test:adaptive:ui-data`: aprovado.
- 🟢 `npm run test:question-bank:f7`: aprovado.
- 🟢 `npm run test:question-bank:emulator`: 13 testes administrativos/regras/
  perfis aprovados, incluindo snapshot v2 corrompido, tombstone do gate,
  concorrência real, gate obsoleto, backfill, reconciliação e isolamento.
- 🟢 `npm run test:adaptive:progress`: 10 testes aprovados, incluindo a
  regressão de metadados legados da spec `0033`.
- 🟢 `npm run test:adaptive:ui`: 14 arquivos e 130 testes aprovados.
- 🟢 `npm run test:ai-debate`: aprovado para o protocolo dos prompts.
- 🟢 `npm run build`: aprovado, com avisos existentes de imports dinâmicos.
- 🟢 `npm run build:android`: APK debug de 90,24 MiB gerado e layout validado,
  sem dados órfãos.
- 🟢 `git diff --check`: aprovado para as alterações verificadas.
- 🟢 `npm run test:adaptive` agregado aprovado após a correção das auditorias:
  0 ciclos adaptativos, `MobileQuestions` em M=20, zero hotspots acima de 20 e
  mutation testing adaptativo em 100% (18/18 mutantes eliminados).
- 🟢 Regras Firestore publicadas no projeto `estudospro-e6f78`.
- 🟢 Índice `question_bank_index(subjectId, componentKeys)` publicado e conferido
  em `READY`; o UID piloto também tem índice populado e reconciliado.
- 🟢 Snapshot v2, backfill F1, índice, cobertura, duas reconciliações e gate do
  UID piloto: executados e verificados; o canal Web foi republicado com allowlist
  técnica e a observação autenticada aprovou carta, Progresso, Histórico e
  Conquistas/Medalhas.
- 🟢 O APK `shadow` correto abriu a carta sem limpar dados; uma perda curta de
  rede exibiu o erro e o controle de atualização. Após a rede voltar, o retry
  recuperou a lista e a carta abriu; escopo e índice registraram paridade inicial
  e incremental em cache/servidor, `2.174/2.174`, sempre sem divergência. O deck
  integral retornou `5/5`, sem resposta, escrita, crash ou `localeCompare`. O
  artefato `rollback` foi gerado, teve manifesto conferido (`newReads=off`,
  dual-write ligado), layout validado e smoke integral/fallback aprovado.
- ⏸️ A rotação da credencial de proxy local permanece uma pendência de segurança
  externa; ADC/preflight está aprovado e esse item não entra no percentual
  funcional do Banco de Questões.

## 15. Matriz de inconsistências, falhas e melhorias possíveis

Esta tabela é uma avaliação do desenho atual, não uma especificação de mudança.
“Falha” indica divergência funcional confirmada; “gargalo no desenho” indica que
o código comprovadamente percorre um caminho de alto volume, mas a participação
dele na lentidão real do tablet ainda precisa ser medida; “trade-off” indica uma
escolha deliberada que só deve ser alterada junto com as garantias oferecidas.

As linhas abaixo continuam sendo o plano e a matriz de dependências. Para saber
o que já foi implementado no checkout e o que ainda está bloqueado, prevalece a
seção **Estado atual das fases** no início deste documento e as specs vinculadas;
não leia a palavra “criar” de uma linha histórica como prova de que o artefato
esteja ausente.

Para consultar cada fase separadamente, registrar opiniões de outras IAs e
consolidar a decisão antes de alterar o código, use a pasta
[`docs/fases-matriz-inconsistencias/`](fases-matriz-inconsistencias/README.md).

### 15.1 Fases de alteração: o que pode mudar junto ou separadamente

As fases abaixo servem para agrupar as melhorias da matriz em entregas seguras.
“Sozinha” quer dizer que a fase pode ser entregue sem alterar o contrato das
outras; “junto” identifica mudanças que precisam ser coordenadas para não
quebrar seleção, progresso, compatibilidade de dados ou segurança de manutenção.
Cada fase continua exigindo uma spec própria antes de qualquer implementação.

#### Ordem recomendada — começar pela Fase 0

**Sim: o roteiro começa na Fase 0.** As fases F0 a F4 formam o caminho
recomendado para reduzir o carregamento de `question_bank`; F5, F6 e F7 são
trilhas independentes e não precisam aguardar o fim desse caminho.

| Ordem | Fase | Alterações da matriz que entram nesta fase | Regra de execução |
| --- | --- | --- | --- |
| 0 | **F0 — Medição e diagnóstico** | **Observabilidade**: medir autenticação, metadados, primeiro snapshot, compactação, índice, seleção, hidratação e primeira pintura. | Baseline Web/Android, comparações on/off, contratos, Usage agregado e retry/paridade foram registrados. |
| 1 | **F1 — Saneamento e contrato de dados** | **Questões legadas**: preencher `subjectId`, `sourceDocId` e campos consultáveis; **Índices Firestore**: definir e criar os índices das consultas escolhidas. | Compatibilização, censo, revisão C2, snapshot v2, backfill, índice, cobertura, duas reconciliações e gate do piloto estão concluídos; outras contas foram adiadas. |
| 2 | **F2 — Sessão mobile por escopo** | **Abertura de Questões no mobile**; **Sessão por matéria**; **Estabilidade do deck**; **Novas questões durante a sessão**. | F2.0/F2.1 estão ativas no APK final-on do piloto; fallback continua disponível para contas fora do escopo. |
| 3 | **F3 — Menos bytes e filtro por componente** | **Peso dos documentos**: `question_bank_index` v2; **Sessão por componente**: `componentKeys`; **Baixar somente cinco questões**: selecionar IDs leves e hidratar cinco detalhes. | Projeção, dual-write, regras, índice `READY`, fallback, cobertura, reconciliações e paridade do piloto estão concluídos. |
| 4 | **F4 — Web e progresso sem pool integral** | **Abertura da página web**; **Progresso global**: agregados por matéria/tema. | Implementação na spec 0022, flags final-on ativas no piloto, Emulator, cobertura, reconciliações e gate validados. |
| Paralela | **F5 — Otimizações locais e paridade** | **Hidratação residual**, **Metadados web**, **Histórico da aba Questões**, **custos residuais de Conquistas Web** e **Conquistas no Android**. | Implementações e testes locais estão concluídos; stress adicional é observação futura e não bloqueia o piloto. |
| Depois de F1 | **F6 — Manutenção segura** | **Manutenção e exclusões**: substituir varreduras por consultas por matéria, quando seguras; avaliar job administrativo. | Ferramentas seguras, gate e perfil final-on foram usados no piloto; backup, reset global e restauração continuam integrais. |
| Independente | **F7 — Flashcards e rotas adjacentes** | **Flashcards vencidos** e **Rotas adjacentes**. | Pode ser feito sozinho, em qualquer momento. Não faz parte da redução de leituras de `question_bank`. |

Em resumo: F0–F7 estão implementadas e os gates do piloto estão concluídos.
F2.1/F3/F4/F6 estão ativas em `final-on` para o piloto; contas adicionais
permanecem fora do escopo por decisão administrativa, sem bloquearem este
rollout restrito.

| Fase | Itens da matriz | Pode ser alterada sozinha? | Deve ser alterada junto com | Limite da fase |
| --- | --- | --- | --- | --- |
| F0 — Medição e diagnóstico | Observabilidade; métricas de listener, sessão e cache. | **Sim.** Não altera consultas nem dados de produto. | Nenhuma; é recomendada antes de fases que prometem ganho de desempenho. | Medir sem enviar enunciados ou dados pessoais; os números do cliente não substituem a fatura do Firebase. |
| F1 — Saneamento e contrato de dados | Questões legadas; campos `subjectId`, `sourceDocId` e campos consultáveis; índices Firestore. | **Sim**, como migração auditável e compatível com o leitor atual. | F2, F3 e F6, quando elas passarem a depender de consultas por matéria ou componente. | Não remover o fallback legado nem restringir leituras antes de relatório, backfill e tratamento dos casos ambíguos. |
| F2 — Pool por escopo e sessão estável (mobile) | Abertura mobile; sessão por matéria; estabilidade do deck; novas questões durante a sessão. | **Sim, por plataforma.** F2.0/F2.1 estão ativas no APK final-on do piloto; promoção de outra conta é separada. | Consulta por escopo + cache do escopo + `deckQuestions` estável + exclusão de IDs devem mudar **juntos**. Para depender só de `subjectId`, requer F1. | Não usar apenas `limit(5)` como substituto do agendador; manter reposição, cooldown, leech, maestria e não repetição. |
| F3 — Projeção leve e filtro por componente | Peso dos documentos; sessão por componente; baixar somente cinco questões. | **Sim**, em modo sombra/protegido; implementação remota v2 já existe no checkout. | A adoção pela sessão deve ocorrer junto com F2; a escrita/atualização da projeção deve cobrir importação, resposta, edição, movimentação e exclusão. Emulator, regras e índice `READY` já foram validados. | Não tornar a projeção fonte única sem backfill, reconciliação e recuperação de divergências. |
| F4 — Web e progresso por agregados | Abertura da página web; progresso global; contagens/resumos por matéria e tema. | **Ativa no piloto** pela spec 0022; cobertura e gate verificados. | Abertura por escopo, agregados, consumidores, isolamento e rollback foram entregues juntos. Expansão para outra conta requer gate próprio. | Reconstrução/verificação, atualização consistente e fallback para cobertura ausente/`dirty` permanecem obrigatórios. |
| F5 — Otimizações locais e paridade funcional | Hidratação residual; metadados web; histórico; custos residuais de conquistas ao abrir; conquistas no Android. | **Sim.** Cada item tem escopo e spec próprios. | A paridade de conquistas Android só deve ser agrupada com F2 se a navegação/resposta mobile também estiver sendo remodelada; caso contrário, pode ser uma entrega isolada. | Cache-first não pode mascarar edição; histórico legado precisa de fallback; não reintroduzir reconstrução ampla de Conquistas Web já removida pela F4. |
| F6 — Manutenção segura após saneamento | Manutenção e exclusões; consultas filtradas por matéria; jobs administrativos. | **Não para a redução de varreduras.** A interface pode mudar isoladamente, mas trocar leitura integral por filtrada requer F1 concluída e validada. | F1 e os testes de safety snapshot; pode aproveitar F3/F4, mas não depende delas. | Backup, reset global e restauração continuam integrais por definição; não reduzir proteções destrutivas em troca de custo. |
| F7 — Flashcards e rotas adjacentes | Flashcards vencidos; rotas adjacentes. | **Sim.** São coleções e caches separados de `question_bank`. | Somente com outras mudanças de Flashcards, se houver alteração de contratos de `decks`/`cards`. | Não incluir essa fase no cálculo de ganho das fases F1–F6 nem misturar seus agregados com o progresso adaptativo. |

Combinações recomendadas, quando o objetivo for reduzir o carregamento inicial sem
perder funcionalidades, são: **F0 → F1 → F2 (mobile ou web) → F4**, e, quando
for necessário selecionar muitos candidatos com poucos bytes, **F0 → F1 → F2 +
F3**. F5 e F7 podem seguir em paralelo como entregas independentes. F6 só deve
reduzir varreduras depois de F1 estar concluída. Nenhuma dessas combinações
autoriza desligar o listener integral, retirar o fallback legado ou alterar o
deck estável antes de a spec da entrega registrar os critérios de aceite e a
estratégia de reversão.

### 15.2 Fase atribuída a cada linha da matriz

Esta é a referência direta da matriz abaixo: itens na mesma fase podem ser
planejados juntos somente quando a coluna “Alteração” disser **junto**; os demais
podem ser entregues separadamente, respeitados os pré-requisitos indicados.

| Área da matriz | Fase(s) | Alteração |
| --- | --- | --- |
| Abertura de Questões no mobile | F1 + F2 | **Junto:** saneamento dos dados antes de restringir a consulta por matéria. |
| Abertura da página web | F4 | **Junto:** abertura por escopo e agregados de progresso antes de desligar o pool integral. |
| Sessão por matéria | F1 + F2 | **Junto:** consulta por matéria, cache do escopo e contrato do deck. |
| Peso dos documentos | F3 | **Sozinha** em modo sombra/protegido quando houver ambiente e autorização; **junto com F2** ao passar a usá-la na sessão. |
| Sessão por componente | F1 + F3 | **Junto:** campos normalizados, índices e projeção; integra com F2 no consumo. |
| Baixar somente cinco questões | F2 + F3 | **Junto:** não separar redução de detalhes da regra de seleção/reposição. |
| Questões legadas | F1 | **Sozinha**, como migração auditável compatível com o fluxo atual. |
| Estabilidade do deck | F2 | **Junto** com qualquer troca de listener/pool da plataforma afetada. |
| Progresso global | F4 | **Junto** com a abertura web por escopo para remover o listener global; agregados podem nascer sozinhos. |
| Índices Firestore | F1 | **Sozinha**, depois de definir as consultas de F2/F3/F5. |
| Hidratação de detalhes | F5 | **Sozinha.** |
| Metadados web | F5 | **Sozinha.** |
| Histórico da aba Questões | F5, com F1 se houver filtro por matéria | **Sozinha** com fallback legado, ou **junto com F1** para depender de `subjectId`. |
| Conquistas ao abrir | F4/F5 residual | **State-first absorvido pela F4;** somente custos residuais podem virar uma entrega isolada da F5. |
| Conquistas no Android | F5 | **Sozinha**, exceto se a resposta/navegação mobile também mudar em F2. |
| Novas questões durante a sessão | F2 | **Junto** com a troca de listener/pool por escopo. |
| Manutenção e exclusões | F1 + F6 | **Junto** para substituir varreduras integrais por consultas filtradas. |
| Flashcards vencidos | F7 | **Sozinha.** |
| Observabilidade | F0 | **Sozinha** e recomendada antes das fases de desempenho; Web e Android comparados no baseline. |
| Rotas adjacentes | F7 | **Sozinha**; não depende do banco adaptativo. |

Na tabela detalhada, o marcador no início da coluna **Área** indica o estado
atual da evidência: 🟢 contrato/implementação verificada; 🟡 em andamento,
atrás de flag ou aguardando validação; 🔴 ainda não iniciado; 🔵 depende de ação
externa ou autorização.

| Área detalhada | Estado |
| --- | --- |
| Abertura de Questões no mobile | 🟢 Final-on no piloto; fallback integral preservado |
| Abertura da página web | 🟢 F4 final-on no piloto |
| Sessão por matéria | 🟢 Caminho escopado/indexado ativo no piloto |
| Peso dos documentos | 🟢 Projeção F3 ativa no piloto |
| Sessão por componente | 🟢 Projeção/consulta ativa no piloto; Emulator e paridade validados |
| Baixar somente cinco questões | 🟢 Contrato ativo e testado no piloto |
| Questões legadas | 🟢 Piloto saneado; demais contas adiadas e fora do escopo atual |
| Estabilidade do deck | 🟢 Contrato preservado e testado |
| Progresso global | 🟢 Agregados F4 ativos; cobertura/gate piloto verificados |
| Índices Firestore | 🟢 Emulator validado, regras publicadas e índice composto conferido em `READY` |
| Hidratação de detalhes | 🟢 Cache-first/LRU e invalidação implementados/testados; stress manual é opcional |
| Metadados web | 🟢 Cache SWR implementado/testado; stress de TTL é opcional |
| Histórico da aba Questões | 🟢 Paginação implementada/testada e tela observada no canary |
| Conquistas ao abrir | 🟢 State-first/cache implementados e tela observada no canary |
| Conquistas no Android | 🟢 Sincronização assíncrona implementada/testada; mural fora do contrato |
| Novas questões durante a sessão | 🟢 Reposição sem troca da carta atual |
| Manutenção e exclusões | 🟢 Segurança operacional usada no piloto; rota filtrada é opcional e não bloqueia o escopo ativo |
| Flashcards vencidos | 🟢 Contagem sob demanda implementada localmente pela spec 0032 |
| Observabilidade | 🟢 Baseline, coleta Web/Android, retry/paridade e rollback concluídos |
| Rotas adjacentes | 🟢 Separação de escopo preservada |

| Prioridade | Área | Classificação e evidência atual | Melhoria possível | Ganho esperado | Contras, riscos e impacto |
| --- | --- | --- | --- | --- | --- |
| Alta | Abertura de Questões no mobile | **Final-on no piloto:** `MobileQuestions` usa o caminho escopado/indexado após a matéria, com fallback legado quando necessário. O baseline integral continua disponível para contas fora do escopo. | Manter `where('subjectId', '==', subjectId)` e fallback legado; nova conta só entra após seu próprio gate. | Reduz leituras, bytes, parsing, memória e tempo até a tela inicial, principalmente em bancos grandes. | Questões legadas sem `subjectId` ficam invisíveis no escopo até serem migradas ou consultadas por fallback. Trocar de matéria passa a abrir outra consulta. Progresso global continua independente. |
| Alta | Abertura da página web | **Final-on no piloto:** no modo `on`, Home/Progresso/Conquistas usam cobertura e não instalam o listener integral; Banco o instala somente enquanto ativo. Cobertura piloto aplicada e reconciliada. | Manter o fallback por cobertura ausente/incompatível/`dirty`; nova conta só entra após seu próprio gate. | Evita processar todo o banco apenas para abrir telas que usam metadados/agregados. | O baseline `off|shadow` continua disponível para rollback e contas fora do escopo. |
| Alta | Sessão por matéria | **Final-on no piloto:** a sessão consulta candidatos leves por matéria/componentes, mantém até dois escopos por cinco minutos e hidrata cinco detalhes; o backfill piloto está concluído. | Manter paridade, revisões, fallback e recuperação; nova conta só entra após seu próprio gate. | Mantém seleção ampla sobre metadados leves e reduz detalhes baixados ao deck. | Depende da projeção derivada e de localização confiável; divergência, índice vazio ou legado ativa fallback. O escopo global explícito não é retido. |
| Alta | Peso dos documentos | **Final-on no piloto:** a compactação continua sendo o baseline; a projeção v2 mantém somente metadados/estatísticas e `detailRevision`; o índice e a cobertura do piloto foram populados e verificados. | Manter `question_bank` como fonte autoritativa; outras contas permanecem fora do escopo até backfill próprio. | Reduz bytes, parsing e memória do pool, além de permitir conhecer candidatos sem baixar enunciados. | Duplica dados e acrescenta escrita em importação, resposta, edição, movimentação e exclusão. |
| Alta | Sessão por componente | **Final-on no piloto:** `componentKeys` normalizado, união intersectada com matéria, consulta fatiada e deduplicada; Emulator, índice e paridade foram validados. | Manter F2, paridade do agendador e fallback; `array-contains-any` é fatiado em até 30 valores. | Permite baixar somente candidatos dos componentes escolhidos em vez da matéria inteira ou do banco inteiro. | Exige consistência entre detalhe e índice e testes de movimentação/renomeação em qualquer nova conta. |
| Alta | Baixar somente cinco questões | **Final-on no piloto:** o seletor examina candidatos leves, não usa `limit(5)` no Firestore e hidrata cinco detalhes iniciais; o buffer é de IDs. | Manter paridade ordenada e fallback quando um detalhe some ou a revisão diverge. | É o menor volume possível de detalhes e oferece transição rápida entre cartas. | A projeção acrescenta escritas e complexidade de concorrência; novas contas exigem backfill e reconciliação próprios. |
| Alta | Questões legadas | **Piloto saneado:** o censo pós-F1 confirmou zero `legacy_fill`, `source_only`, `conflict`, `unresolved` e `orphan`; demais contas permanecem fora do escopo. | Manter a migração auditável e o fallback; só repetir por UID se o administrador ativar outra conta. | Desbloqueia consultas confiáveis por matéria e simplifica exclusão, progresso, histórico e manutenção. | Migração pode classificar incorretamente registros ambíguos. Precisa de relatório, backup, execução em lotes e política para casos sem correspondência. |
| Alta | Estabilidade do deck | **Contrato que já funciona e não deve ser perdido:** listener altera o pool, mas não substitui a carta exibida; reposição exclui IDs do deck. | Preservar `deckQuestions` e o snapshot da resposta separados do pool consultado. Novos snapshots da matéria/componente alimentam somente futuras reposições. | Permite reduzir a consulta sem travar a questão atual, sem repetição imediata e com entrada de questões novas depois do buffer. | A implementação terá mais estados: pool ativo, deck estável, cache por escopo e geração da consulta. Mudança/remoção da carta atual precisa continuar sendo tratada explicitamente. |
| Alta | Progresso global | **Final-on no piloto:** `themes.questionBankCoverage` mantém inventário, observações, revisão e subtemas; a cobertura foi aplicada e verificada; o modo `on` agrega em memória sem pool integral. | Manter fallback para cobertura ausente/incompatível/`dirty`; nova conta exige cobertura própria. | Progresso pode abrir com poucas leituras, sem conservar milhares de questões no cliente. | Dados agregados são desnormalizados; toda mutação precisa manter dual-write ou `dirty -> rebuild -> clean`. |
| Alta | Índices Firestore | **Implementação F1/F3 verificada:** regras publicadas no projeto `estudospro-e6f78`, consulta e regras validadas no Emulator, e índice composto de matéria + `componentKeys` conferido em `READY`. | Manter fallback se houver erro e registrar o índice no manifesto operacional de cada promoção. | Evita que a solução proposta falhe em produção e torna o custo previsível. | Índice não corrige dados legados nem reduz sozinho o tamanho de uma matéria; cada combinação adicional pode aumentar armazenamento. |
| Média | Hidratação de detalhes | **Spec 0027 implementada localmente:** memória → IndexedDB → servidor continua com LRU de 128; o snapshot/listener web agora invalida e atualiza o LRU por UID junto do mapa local. | Medir taxa de acerto, memória e latência antes de ajustar limite, prefetch ou retenção; pré-hidratar somente o próximo pequeno buffer. | Evita detalhe antigo após edição em outra aba sem voltar a baixar todo o banco. | Limpar no snapshot inicial pode causar uma hidratação extra; cache maior consome memória e prefetch antecipa leituras de questões que talvez não sejam exibidas. |
| Média | Metadados web | **Spec 0024 implementada localmente:** cache por UID/coleção, TTL padrão de cinco minutos e revalidação server-only; mutações administrativas forçam servidor. | Validar cold/warm/offline no Web e comparar acertos/revalidações com o trace F0; manter ação forçada nas rotinas administrativas. | Reduz consultas repetidas em reaberturas próximas sem ocultar falha de rede com lista vazia. | Pode exibir matéria/maestria remota stale até TTL ou refresh; cache é memória local e não substitui a validação do servidor. |
| Média | Histórico da aba Questões | **Spec 0026 implementada localmente:** primeira página de 200 respostas por intervalo fica em tempo real; páginas antigas usam cursor e ação explícita, com matéria/tema/texto filtrados no cliente. | Medir intervalos grandes e, após os gates da F1, avaliar consulta por `subjectId`; manter listener somente para os registros mais recentes. | Menos documentos em memória e menos releituras ao consultar períodos grandes. | Filtro local pode exigir várias páginas para uma matéria escassa; registros legados sem `subjectId` continuam suportados; pesquisa textual permanece local. |
| Média | Conquistas ao abrir | **Specs 0022 e 0028 implementadas localmente:** o painel consome primeiro `adaptive_achievement_state` e cobertura; os 500 históricos ficam restritos à migração sem resumo; atividades por tema e semanas têm cache curto por UID, sem fallback integral de `question_bank`. | Medir TTL, troca de usuário, falha semanal e custos residuais; manter reconciliação sem duplicar a migração state-first. | Abertura normal deixa de crescer com `question_bank`, não relê histórico limitado após a migração e evita fan-out repetido de semanas/temas. | Cache curto pode exibir outra aba stale até expirar; estado incremental ainda precisa de validação operacional e recuperação. |
| Média | Conquistas no Android | **Spec 0023 implementada localmente:** `MobileQuestions` sincroniza `syncAfterAnswer` em segundo plano; o mobile ainda não exibe mural. | Validar rede, retry, troca de UID e custo da primeira migração; manter a sincronização fora do caminho crítico. | O estado persistido de Conquistas passa a acompanhar respostas Android sem alterar a navegação. | Adiciona trabalho assíncrono após cada resposta; falha deve permanecer não bloqueante. Mural e assets Android continuam fora do contrato. |
| Média | Novas questões durante a sessão | **Trade-off atual bem definido:** novidades entram no pool pelo listener e só aparecem na reposição. | No listener por matéria/componente, mesclar apenas IDs novos no conjunto de candidatos e manter os IDs usados/existentes como exclusão. | Continua trazendo questões novas sem trocar a carta atual nem repetir as já presentes no deck. | Se a questão nova não pertencer ao escopo atualmente assinado, ela só aparecerá ao trocar de matéria/componente. Exclusões e mudanças de classificação exigem atualizar o pool sem corromper o deck. |
| Média | Manutenção e exclusões | **Leitura integral deliberada:** rotinas percorrem banco/histórico para proteger dados legados e criar safety snapshot. | Após a migração de `subjectId`, substituir parte das varreduras por consultas filtradas; manter operações globais paginadas e explícitas. Para bancos muito grandes, considerar job administrativo no servidor. | Reduz custo de manutenção por matéria sem enfraquecer a proteção de exclusão. | Não deve ser aplicado antes de garantir a completude dos campos. Jobs de servidor adicionam infraestrutura, permissões, acompanhamento de progresso e custo próprio. Backup/reset global continuará integral por definição. |
| Média | Flashcards vencidos | **Spec 0032 implementada localmente:** a abertura da lista não conta decks; a ação explícita usa o filtro visível e abrir um deck usa sua subárvore. | Manter IDs explícitos, estado desconhecido até carga completa, TTL de 60 s, deduplicação e até seis contagens concorrentes. | Remove o fan-out da abertura e limita o pico quando a contagem é solicitada. | Uma subárvore grande ainda custa uma agregação por deck; o primeiro resultado é preguiçoso e não afeta a latência nem as métricas de `question_bank`. |
| Alta para diagnóstico | Observabilidade | **Instrumentação local F0 implementada:** baseline real Web/Android, comparações on/off, retry/paridade no tablet, smoke de rollback e Usage agregado foram registrados. | Troca real de UID e perfil de heap só voltam em rollout multiusuário ou investigação específica. | Permite decidir com dados se o maior custo está em rede, Firestore, CPU, memória ou renderização do tablet. | As métricas de cobrança são agregadas pelo projeto e não provam custo por UID/plataforma; o trace deve continuar sem conteúdo privado. |
| Baixa | Rotas adjacentes | **Possível confusão de escopo:** `/review` usa `review-cards` e o gerador Python usa `user_cartoes_config`; não pertencem às seis abas adaptativas. | Manter mapas separados ou uma seção de integração explícita caso essas áreas passem a compartilhar progresso. | Evita agentes misturarem coleções e sugerirem otimizações no módulo errado. | Mais documentação para manter. Uma integração futura exigirá contrato de dados e migração, não apenas reutilização visual. |

## 16. Resumo objetivo de conclusão

O cálculo anterior de **16/24 = 66,7%** foi aposentado porque misturava código,
validação do piloto, produção, outras contas e módulos adjacentes. A partir de
2026-08-25 existem dois indicadores separados:

- **implementação disponível no checkout: 100%** para F0–F7, sem significar que
  todas as flags estão ativas;
- **prontidão operacional do piloto: 11/11 gates = 100%**, com os gates do
  piloto concluídos.
- **escopo ativo confirmado: 1 conta piloto = 100%**; quatro contas com
  questões pessoais permanecem fora do rollout e não foram alteradas.

| Gate do piloto | Estado | Observação |
| --- | --- | --- |
| Release/testes | ✅ | Fluxo protegido e builds aprovados |
| Emulator/regras/índice | ✅ | Infraestrutura validada e índice `READY` |
| Censo/revisão | ✅ | Zero conflitos, não resolvidos e órfãos |
| Snapshot v2 | ✅ | Snapshot real `ready` e checksum conferido; restauração exata validada no Emulator |
| F1/índice/cobertura | ✅ | Aplicados e sem operações pendentes |
| Reconciliações/gate | ✅ | Duas limpas; gate elegível |
| Canary/allowlist | ✅ | Canal shadow restrito ao piloto |
| Smoke Web funcional | ✅ | Carta e telas principais aprovadas |
| Retry/paridade Web | ✅ | Trace do canary confirmou cache e servidor, 12.952/12.952 sem divergência |
| Retry/paridade tablet | ✅ | Perda de rede exibiu erro; retry recuperou a lista e a carta, com escopo/índice `2.174/2.174` e deck `5/5` |
| Rollback/fallback | ✅ | APK/manifesto `rollback` e smoke integral/fallback verificados sem publicação ou escrita |
| **Total** | **11/11 = 100%** | **0/11 pendente** |

O alvo atual está concluído no escopo autorizado: piloto pronto e `final-on`
ativo no site principal e no APK. Uma expansão para outras contas será um novo
rollout, com censo, snapshot e reconciliação próprios.

| Fora do percentual atual | Motivo |
| --- | --- |
| Segundo UID e demais contas | Fora do escopo atual; reabrir somente se o administrador ativar essas contas |
| Produção | Concluída para o escopo do piloto; expansão futura exige novo gate |
| Usage por UID | Métrica não disponível de forma confiável; usar agregado/trace |
| F6 `on` | Ativo no final-on do piloto |
| Stress F5/F7 | Observação futura, sem bloquear o piloto |
| Rotação do proxy | Pendência de segurança externa, não gate funcional do módulo |

O detalhamento, tempos e regra de atualização estão no
[mapa complementar de pendências](MAPA_OPERACIONAL_BANCO_DE_QUESTOES_PENDENCIAS.md).
