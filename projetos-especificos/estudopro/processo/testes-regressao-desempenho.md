# Testes de regressão e desempenho

Em cada funcionalidade desenvolvida ou corrigida, execute testes que cubram o comportamento alterado. Se os testes existentes não cobrirem o cenário, crie ou amplie um teste específico. Ao corrigir um defeito relevante, reproduza a situação e verifique o resultado observável. Inclua falhas e dados selecionados quando forem parte do problema. Registre comando e resultado na spec. Se não houver teste automatizado viável, registre o motivo e a verificação alternativa ou pendente.

Em cada funcionalidade desenvolvida ou corrigida, avalie a operação específica que mudou: identifique onde o usuário espera, o volume de dados e as consultas envolvidas. Execute uma medição existente que cubra esse caminho ou crie uma nova com dados e tamanhos representativos. Meça antes e depois em ambientes comparáveis quando possível e registre tamanhos, comando, tempos e condições na spec. Preserve o resultado funcional na medição. Quando não houver referência anterior, registre a primeira medição como referência, sem afirmar que houve melhora. Se uma medição não for significativa ou viável, explique na spec e registre eventual validação pendente.

## Comandos existentes

Os comandos abaixo cobrem somente os caminhos indicados. Por exemplo, o benchmark de movimentação não mede importação ou geração de prompts; para essas funcionalidades, escolha ou crie uma medição própria.

- `npm run benchmark:question-move`: executa a movimentação real da aplicação com serviços simulados para 10, 100 e 334 questões. Exibe o maior tempo de cinco execuções por lote, confere a movimentação e limita a 1.500 ms por execução para detectar travamentos locais. Verifica também que o retorno não espera o recálculo de maestria. O limite é conservador e pode variar conforme a máquina; uma falha deve ser investigada no mesmo ambiente.
- `npm run benchmark:catalog-prompt`: mede o handler de proposta de catálogo até chamar o clipboard simulado para 10, 100 e 334 questões sintéticas, em cinco execuções. Confere o conteúdo e limita o tempo local a 1.500 ms para detectar travamentos. Não mede permissão de clipboard, rede ou Firestore reais.
- `npm run benchmark:question-bank:index` e `npm run benchmark:question-session`: medem índice, busca e sessão em massas maiores.
- `npm run benchmark:question-bank`: coleta medições em Chromium para operações representativas do banco; consulte sua saída para as condições do ambiente.
- `npx vitest run --config vitest.performance.config.ts scripts/adaptive-ui.test.tsx -t 'copies the selected questions or source text'`: cobre a regressão de cópia da proposta de catálogo.

O benchmark de movimentação não acessa o Firestore nem mede renderização de tela, tempo de rede ou latência real percebida pelo usuário. Para essas etapas, complemente com uma medição no navegador autenticado, registrando dados, dispositivo e conexão, sem usar dados pessoais em relatórios. Não trate medições locais simuladas como promessa de tempo em produção.
