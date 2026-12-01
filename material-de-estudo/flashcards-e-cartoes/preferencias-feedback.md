# Preferências e feedback — flashcards Q&A

Este arquivo complementa o [Manual de Flashcards Q&A](manual-flashcards-qa.md).
Ele é editável pelo usuário e funciona como memória de preferências para as
próximas gerações.

## Preferências permanentes atuais

- Criar flashcards em formato de pergunta e resposta, com recuperação ativa.
- Priorizar o essencial para domínio em prova oral ou subjetiva; não converter
  cada frase do texto em card.
- Formular a frente com contexto mínimo, rápido e funcional e um único alvo de
  recuperação claramente delimitado; o enquadramento é dispensável quando a
  própria pergunta e o campo `ASSUNTO` já identificam o alvo.
- Usar, quando ajudarem, introduções como “Em relação a...”, “No que diz
  respeito a...”, “Considerando...”, “Na hipótese de...”, “Quanto ao tema...” e
  “Acerca de...”, sem transformá-las em prefixos obrigatórios ou repetitivos.
- Tratar “pergunta conceitual” como categoria ampla: conceito, função,
  finalidade, condição, consequência, requisito, exceção, distinção, relação e
  aplicação são operações válidas; não concentrar os cards apenas em
  definições.
- Segmentar textos e resumos extensos em blocos semânticos antes de selecionar
  e formular os cards; o usuário pode fornecer a divisão, mas não precisa fazê-la.
- Manter o formato operacional exclusivamente Q&A. Pesquisas que mencionem
  cloze ou outros formatos são referência metodológica, não autorização para
  gerá-los.
- Dividir perguntas com recuperações independentes, mesmo que tenham apenas um
  ponto de interrogação.
- Usar respostas nucleares, verificáveis, fiéis ao texto e sem conteúdo
  externo desnecessário.
- Evitar cards sobre ano, lei, artigo, doutrinador, localização normativa ou
  detalhes periféricos, salvo instrução expressa em sentido contrário.
- Entregar os cards em bloco de código, um por linha, no formato
  `|ASSUNTO|FRENTE|VERSO||`, com a fonte vazia.
- Quando o verso contiver uma lista, enumeração ou vários itens distintos,
  apresentar cada item em uma linha usando `<br>`; não inserir `<br>` em uma
  resposta narrativa de item único.
- Rejeitar cards tautológicos, óbvios ou que apenas repitam a tese do texto sem
  ensinar ou diagnosticar uma relação, distinção, consequência, condição ou
  qualificador relevante. Cards curtos continuam válidos quando forem centrais
  e realmente diagnosticáveis.
- Não inferir efeitos causais, funcionais ou jurídicos pela mera proximidade de
  ideias no texto; o nexo entre premissa e resposta deve ser explicitamente
  sustentado pela fonte.
- Rejeitar consequências econômicas ou institucionais genéricas quando a
  pergunta não exigir mecanismo, condição ou relação específica verificável.
- Gravar a entrega em `docs/cards/cads` quando essa for a solicitação.

## Como registrar um novo feedback

Quando o usuário disser que não gostou de um card, o coordenador deve:

1. identificar o card ou a regra afetada;
2. registrar o problema e o motivo indicado pelo usuário;
3. registrar a alteração desejada ou a decisão tomada;
4. indicar o escopo: `este card`, `este texto`, `tema semelhante` ou
   `preferência geral`;
5. aplicar a regra nas próximas gerações sem apagar o histórico;
6. atualizar as instruções da sessão dos agentes antes de continuar.

Uma crítica só vira preferência geral quando o usuário a apresenta como tal ou
quando confirma que deseja aplicá-la a casos futuros. Caso contrário, ela vale
apenas para o escopo registrado.

## Registro de feedback

### FB-000 — Preferências iniciais do usuário

- **Data:** 2026-08-31
- **Origem:** instruções do usuário nesta conversa
- **Escopo:** preferência geral
- **Regra:** cards devem induzir resposta ativa, cobrir o fundamental para
  provas orais/subjetivas e evitar trivia normativa ou conteúdo irrelevante.
- **Decisão aplicada:** usar o Manual como contrato de criação; selecionar,
  formular, revisar e consolidar antes de entregar.
- **Status:** vigente

### FB-001 — Itens de listas em linhas separadas

- **Data:** 2026-08-31
- **Origem:** comentário do usuário nesta conversa
- **Escopo:** preferência geral
- **Regra:** quando uma resposta tiver lista ou vários itens, cada item deve
  aparecer em sua própria linha usando `<br>`, pois o destino suporta HTML.
- **Decisão aplicada:** atualizar o manual, a skill e os agentes; regenerar os
  versos enumerativos dos cards atuais com `<br>`.
- **Status:** vigente

### FB-002 — Card tautológico sobre o sistema alemão

- **Data:** 2026-09-01
- **Origem:** crítica do usuário nesta conversa
- **Escopo:** preferência geral
- **Card ou regra afetada:** “Quanto ao efeito da inscrição no sistema alemão,
  que efeito ela produz...?” / “A inscrição constitui...”
- **Problema apontado:** a pergunta é considerada lixo e a resposta não ensina
  nada; limita-se a repetir uma afirmação isolada do texto.
- **Motivo do usuário:** o card não oferece valor diagnóstico nem ajuda a
  compreender o ponto essencial.
- **Alteração ou regra resultante:** rejeitar perguntas tautológicas ou
  excessivamente óbvias; preferir relações, distinções, consequências,
  condições ou qualificadores que demonstrem compreensão, sem alongar a
  resposta artificialmente.
- **Decisão aplicada:** acrescentar a Regra 24 ao manual e remover o card; o
  conteúdo relevante já está coberto por cards próprios de presunção e sistema
  misto.
- **Status:** vigente

### FB-003 — Perguntas abertas e contextualização excessiva

- **Data:** 2026-09-01
- **Origem:** crítica do usuário nesta conversa e sínteses das rodadas 1 e 3
- **Escopo:** preferência geral
- **Card ou regra afetada:** “Quanto às aquisições entre vivos no sistema
  brasileiro, como o título e o registro participam da produção do efeito
  real?” e a regra que exigia enquadramento em toda frente.
- **Problema apontado:** a pergunta é aberta e admite vários recortes; “no
  sistema brasileiro” e outras contextualizações podem ser desnecessários; a
  interpretação anterior concentrou a geração em perguntas de conceito.
- **Motivo do usuário:** a introdução deve ser rápida e certeira, e perguntas
  conceituais não devem significar apenas perguntas de definição. Textos
  extensos também precisam ser separados antes da geração.
- **Alteração ou regra resultante:** usar contexto mínimo e funcional; remover
  qualificadores já estabelecidos; reprovar relações sem dimensão e resposta
  limitadas; variar os alvos conceituais conforme a fonte; segmentar o material
  em núcleos semânticos antes de formular.
- **Decisão aplicada:** atualizar o manual e o skill; tratar a rodada 1 como
  pesquisa ampla de referência e manter Q&A como decisão operacional específica
  consolidada pela rodada 3 e pelo feedback atual. A segmentação passa a ser
  responsabilidade da IA, sem exigir preparação manual do usuário.
- **Status:** vigente

### FB-004 — Efeito não sustentado no card sobre titulares e ônus

- **Data:** 2026-09-01
- **Origem:** crítica do usuário nesta conversa
- **Escopo:** preferência geral
- **Card ou regra afetada:** “Que efeito jurídico do registro de titulares e
  ônus é destacado para o imóvel?” / “Assegura a disponibilidade do bem.”
- **Problema apontado:** a pergunta atribui ao registro de titulares e ônus um
  efeito específico sem que o texto estabeleça esse nexo.
- **Motivo do usuário:** esse tipo de questão é ruim; a resposta não ensina e
  testa apenas uma associação artificial.
- **Alteração ou regra resultante:** não inferir relações causais, funcionais
  ou jurídicas pela mera proximidade entre ideias. O card deve recuperar apenas
  uma relação explicitamente sustentada pela fonte.
- **Decisão aplicada:** remover o card sem substituí-lo e aplicar a regra a
  futuras gerações e revisões.
- **Status:** vigente

### FB-005 — Consequência econômica genérica sem valor diagnóstico

- **Data:** 2026-09-01
- **Origem:** crítica do usuário nesta conversa
- **Escopo:** preferência geral
- **Card ou regra afetada:** “Que resultado econômico a segurança jurídica da
  atividade registral pode favorecer?” / “A circulação de riquezas.”
- **Problema apontado:** a resposta é uma consequência ampla e isolada; a
  pergunta não exige mecanismo, condição ou explicação da relação.
- **Motivo do usuário:** a questão é “burra de ponta a ponta” e não testa o
  conhecimento do estudante.
- **Alteração ou regra resultante:** rejeitar cards cuja única recuperação seja
  uma consequência econômica ou institucional genérica, quando o texto não
  sustenta um mecanismo ou relação específica que possa ser diagnosticada.
- **Decisão aplicada:** remover o card sem substituí-lo e aplicar a regra a
  futuras gerações e revisões.
- **Status:** vigente

## Regras de conflito e manutenção

- Uma instrução explícita e mais recente do usuário prevalece sobre uma
  preferência anterior, e a mudança deve ser registrada com data e motivo.
- O manual define o padrão geral; este arquivo define preferências e exceções
  do usuário.
- Feedback pontual não deve ser generalizado silenciosamente.
- Regras conflitantes devem ser sinalizadas ao coordenador, que decide apenas
  dentro do escopo autorizado pelo usuário.
- O histórico não deve ser apagado; uma regra superada deve ser marcada como
  `substituída` e vinculada à regra nova.

## Modelo para novos registros

```markdown
### FB-XXX — Título curto

- **Data:** AAAA-MM-DD
- **Origem:** comentário do usuário / revisão de card / outra
- **Escopo:** este card | este texto | tema semelhante | preferência geral
- **Card ou regra afetada:** descrição suficiente para localizar
- **Problema apontado:** o que não funcionou
- **Motivo do usuário:** por que não funcionou, quando informado
- **Alteração ou regra resultante:** o que fazer daqui em diante
- **Decisão aplicada:** como o card ou processo foi ajustado
- **Status:** vigente | pontual | substituída
```
