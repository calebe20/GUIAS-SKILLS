# Regras para mapas mentais jurídicos (mindmapwizard / Markmap)

Estas regras orientam a criação, a atualização e a validação dos mapas mentais jurídicos. Cada regra indica sua modalidade e, quando aplicável, a severidade da violação:

- **OBRIGATÓRIA | ERRO**: a violação bloqueia a aprovação do mapa.
- **RECOMENDADA | ALERTA**: exige revisão, mas não bloqueia automaticamente.
- **PERMITIDA**: exceção ou alternativa válida dentro das condições descritas.

## B01 — Finalidade, precedência e metadados

### B01-R01 — Finalidade — OBRIGATÓRIA | ERRO

O mapa deve ser legível no Markmap, organizado para consulta rápida e compatível com o perfil de estudo declarado.

### B01-R02 — Precedência normativa — OBRIGATÓRIA | ERRO

As regras deste documento prevalecem sobre `Map_L6015.md`, `CC - Direitos Reais.md` e outros mapas legados.

- Mapas existentes são referências de conteúdo e ergonomia, não fontes normativas de sintaxe.
- Uma prática encontrada em mapa legado não altera estas regras automaticamente.
- O legado deve ser corrigido quando contrariar uma regra vigente.

### B01-R03 — Resolução de conflitos — OBRIGATÓRIA | ERRO

Todo conflito entre estas regras e um mapa legado deve ser classificado em uma destas categorias:

1. `corrigir_legado`: preservar a regra e corrigir o mapa;
2. `excecao_expressa`: flexibilizar a regra apenas na hipótese documentada;
3. `alterar_regra`: reescrever esta norma antes de aplicar o padrão divergente.

Decisões já consolidadas:

- artigo no título, pergunta como ramo, salto de nível, uso de `######` e estrela no título: `corrigir_legado`;
- limite literal de uma ou duas palavras: `alterar_regra`;
- ramo próprio para remissão complexa: `excecao_expressa`, conforme B04-R09.

### B01-R04 — Frontmatter YAML — OBRIGATÓRIA | ERRO

Todo mapa deve começar com este conjunto mínimo de metadados:

```yaml
---
updated: AAAA-MM-DD
revised: AAAA-MM-DD
profile: objetiva
base:
  - diploma principal
organization: instituto
version: 1.0
calibration_version: markmap-v1
markmap:
  color:
    - "#1f77b4"
    - "#ff7f0e"
    - "#2ca02c"
  colorFreezeLevel: 3
  initialExpandLevel: 2
  maxWidth: 400
---
```

- `updated`: última alteração legislativa ou jurisprudencial relevante considerada.
- `revised`: última edição do arquivo.
- `profile`: `rapida`, `objetiva`, `discursiva` ou `aprofundada`.
- `base`: diplomas e fontes cobertos.
- `organization`: `instituto`, `diploma` ou `programa`.
- `version`: versão do mapa.
- `calibration_version`: versão dos limites ergonômicos usados.
- `markmap`: configuração visual obrigatória definida em B01-R05.

Não se deve registrar a data de edição como se fosse a data de atualização jurídica.

### B01-R05 — Configuração visual do Markmap — OBRIGATÓRIA | ERRO

Todo mapa deve incluir no frontmatter a seguinte configuração, com a indentação YAML preservada:

```yaml
markmap:
  color:
    - "#1f77b4"
    - "#ff7f0e"
    - "#2ca02c"
  colorFreezeLevel: 3
  initialExpandLevel: 2
  maxWidth: 400
```

- `color`: define a paleta azul, laranja e verde dos ramos.
- `colorFreezeLevel: 3`: mantém, a partir do terceiro nível, a cor do ramo nos seus descendentes.
- `initialExpandLevel: 2`: abre inicialmente apenas os dois primeiros níveis do mapa.
- `maxWidth: 300`: limita cada nó a 300 pixels e permite a quebra de textos maiores em linhas.

A ausência da configuração, a indentação YAML inválida ou a alteração dos valores sem exceção documentada constitui erro.

Configuração diferente somente é permitida quando a necessidade visual for justificada no próprio arquivo e houver recalibração expressa dos limites de B02 e B05.

## B02 — Hierarquia e ergonomia estrutural

### B02-R01 — Função fixa dos níveis — OBRIGATÓRIA | ERRO

- `#`: título único do arquivo.
- `##`: macrotema de navegação.
- `###`: instituto jurídico ou unidade canônica de conhecimento.
- `####`: categoria funcional do instituto.
- `#####`: qualificador de uma categoria.
- `-`: proposição normativa ou informativa atômica.
- tabela Markdown: comparação estruturada entre institutos, hipóteses ou regimes paralelos, conforme B04-R08.

Exemplo válido:

```markdown
# Direitos reais
## Aquisição da propriedade
### Usucapião extraordinária
#### Requisitos
- Posse ininterrupta pelo prazo legal.
```

Exemplo inválido: usar `### Requisitos` como irmão de institutos jurídicos.

### B02-R02 — Título raiz — OBRIGATÓRIA | ERRO

O arquivo deve conter exatamente um título `#`.

### B02-R03 — Profundidade máxima — OBRIGATÓRIA | ERRO

O heading mais profundo permitido é `#####`.

- `######` ou nível superior é erro.
- Detalhes adicionais devem virar lista, ser reorganizados ou migrar para outro mapa.

### B02-R04 — Proibição de salto ao aprofundar — OBRIGATÓRIA | ERRO

Ao abrir um ramo filho, o heading pode aprofundar somente um nível por vez.

- Inválido: `###` seguido diretamente de `#####` como seu filho.
- É válido encerrar um ramo profundo e retornar diretamente a qualquer ancestral, como de `#####` para `##`.

### B02-R05 — Proibição de ramo vazio — OBRIGATÓRIA | ERRO

Todo heading deve possuir ao menos um subtítulo informativo ou item de lista.

### B02-R06 — Instituto simples — PERMITIDA

Um instituto sem dois ou mais subtemas reais pode permanecer em `###` seguido diretamente de lista.

Não se devem criar categorias artificiais apenas para aumentar a profundidade.

### B02-R07 — Ramo canônico único — OBRIGATÓRIA | ERRO

Todo o conteúdo do mesmo instituto deve permanecer sob um único `###` canônico no arquivo.

- Partes do mesmo instituto não devem virar ramos `###` paralelos.
- Conteúdo repetido em outro contexto deve usar `→ ver ### Nome do instituto`.

### B02-R08 — Regra geral e exceção — OBRIGATÓRIA | ERRO

Regra geral, exceções e consequências do mesmo instituto devem permanecer na mesma subárvore.

- Válido: regra e exceção sob o mesmo `###`, com a relação expressa pelo heading (`#### Exceções`) ou pelo texto do item (`- Exceção: ...`).
- Inválido: criar `### Exceção` como ramo paralelo ao instituto.

### B02-R09 — Instituto disciplinado por diplomas diferentes — OBRIGATÓRIA | ERRO

- Em mapa organizado por instituto: usar um único `###` canônico e, quando necessário, subdividir em `#### No CC`, `#### Na LRP` ou equivalente.
- Em mapa organizado por diploma: apenas um ramo contém o tratamento integral; os demais usam referência cruzada.
- É erro duplicar integralmente o instituto em mais de um ramo.

### B02-R10 — Listas aninhadas — RECOMENDADA | ALERTA

Usar no máximo dois níveis de indentação de lista dentro de um heading. Três ou mais níveis devem ser reorganizados em `####` ou `#####`, respeitado o teto de profundidade.

### B02-R11 — Cadeia de filho único — RECOMENDADA | ALERTA

Três ou mais headings consecutivos com um único filho devem ser fundidos ou convertidos em lista, salvo quando a relação hierárquica for indispensável.

### B02-R12 — Quantidade de irmãos — RECOMENDADA | ALERTA

Emitir alerta quando houver:

- mais de 8 macrotemas `##` no arquivo;
- mais de 12 filhos diretos sob um `###`;
- mais de 8 filhos diretos sob um `####` ou `#####`.

Esses limites são calibrações iniciais, não erros automáticos.

### B02-R13 — Gatilhos de divisão — RECOMENDADA | ALERTA

Emitir alerta quando houver:

- arquivo com mais de 180 nós;
- macrotema com mais de 50 nós;
- macrotema com mais de 35% dos nós do arquivo;
- título ocupando três ou mais linhas com `maxWidth: 300`;
- ramo concentrando mais de 50% dos nós visíveis com `initialExpandLevel: 2`.

Quando dois ou mais gatilhos forem acionados, avaliar a divisão por macrotema, diploma ou eixo pedagógico.

## B03 — Rótulos dos ramos

### B03-R01 — Padrão por nível — OBRIGATÓRIA | ERRO

- `##`: macrotema descritivo.
- `###`: nome canônico do instituto ou unidade jurídica.
- `####`: categoria funcional ou dimensão analítica.
- `#####`: qualificador específico.

Vocabulário recomendado para `####`: `Conceito`, `Natureza`, `Espécies`, `Modalidades`, `Requisitos`, `Legitimidade`, `Competência`, `Procedimento`, `Prazo`, `Efeitos`, `Exceções`, `Jurisprudência`, `Doutrina` e `Remissões`.

### B03-R02 — Forma nominal — OBRIGATÓRIA | ERRO

O rótulo deve ser um sintagma nominal identificável.

São proibidos:

- pergunta ou interrogação;
- oração normativa com verbo conjugado;
- explicação ou conclusão completa;
- citação extensa;
- símbolo isolado sem rótulo nominal.

- Válido: `#### Cabimento`.
- Inválido: `#### Quando esse direito pode ser exercido?`.

### B03-R03 — Artigo fora do título — OBRIGATÓRIA | ERRO

Número ou citação de artigo não pode ser o eixo do rótulo. A referência legal deve aparecer, quando necessária, como fonte compacta ao final do item.

- Válido: `### Registro` seguido de `- Averbação dos atos previstos na LRP (LRP, art. 167)`.
- Inválido: `### Art. 167 — Registro`.

### B03-R04 — Tamanho máximo — OBRIGATÓRIA | ERRO

- Rótulo acima de 60 caracteres, incluindo espaços, é erro.
- Denominação legal ou técnica consolidada e irredutível pode ter até 70 caracteres, com justificativa e alerta.
- A contagem é feita após a remoção dos marcadores Markdown.

### B03-R05 — Concisão preferencial — RECOMENDADA | ALERTA

Emitir alerta quando o rótulo tiver:

- mais de 40 caracteres; ou
- mais de 4 palavras, contadas literalmente pela separação por espaços.

O número de palavras é indicador de revisão; o limite bloqueante permanece o de caracteres definido em B03-R04.

### B03-R06 — Rótulo vago por nível e ancestralidade — OBRIGATÓRIA | ERRO

Termos como `Conceito`, `Requisitos`, `Prazo`, `Efeitos`, `Exceções`, `Natureza`, `Competência`, `Outros`, `Observações`, `Detalhes`, `Geral` e `Regras`:

- são inválidos em `##` ou `###` quando não identificam o instituto;
- são válidos em `####` ou `#####` quando o ancestral próximo identifica inequivocamente o instituto.

Se o rótulo, lido com até dois ancestrais, admitir mais de uma interpretação jurídica plausível, deve ser emitido alerta semântico.

### B03-R07 — Deduplicação — OBRIGATÓRIA | ERRO

O mesmo rótulo `###` não pode aparecer duas vezes no arquivo, salvo quando qualificadores identificarem institutos materialmente diferentes.

### B03-R08 — Prioridade fora do título — OBRIGATÓRIA | ERRO

Símbolos de prioridade, incluindo `★`, `★★`, `★★★` e `★★★★`, são proibidos em headings.

A prioridade deve ser registrada em metadado ou item filho:

```markdown
### Usucapião extraordinária
- Prioridade: alta
```

Essa regra preserva a busca, a ordenação, a deduplicação e as referências cruzadas.

### B03-R09 — Abreviações — OBRIGATÓRIA | ERRO

Siglas consolidadas, como `CC`, `LRP`, `STJ` e `STF`, são permitidas. Abreviação que gere ambiguidade ou perda de sentido é erro.

## B04 — Conteúdo, fidelidade jurídica e atualização

### B04-R01 — Organização por conhecimento — OBRIGATÓRIA | ERRO

O mapa deve seguir o eixo declarado em `organization`, nunca o número do artigo.

- O artigo é fonte de apoio dentro do item.
- Não criar um `###` por artigo, salvo unidade jurídica autônoma cujo rótulo use o nome do instituto.

### B04-R02 — Identificação do diploma — OBRIGATÓRIA | ERRO

Toda citação de artigo deve indicar a lei, código, constituição, resolução ou outra base.

- Válido: `CC, art. 125`.
- Inválido: `art. 125`.

### B04-R03 — Classificação sem poluição visual — OBRIGATÓRIA

O mapa renderizado deve priorizar leitura e memorização. Não usar tags editoriais entre colchetes no corpo visível do mapa, incluindo `[LEI]`, `[EXC]`, `[JUR]`, `[DOUT]`, `[DIV]`, `[REV]` e `[ALT]`. Esses marcadores podem existir apenas em metadados, dados de auditoria ou estruturas que não sejam exibidas ao estudante.

Para o conteúdo visível:

- fonte legal: escrever a proposição e, se necessário, acrescentar a referência no final, entre parênteses: `(CC, art. 1.238)`;
- exceção: usar `#### Exceções` ou iniciar o item com `Exceção:`;
- jurisprudência: usar `#### Jurisprudência` e identificar o tribunal na fonte, sem tag;
- doutrina: usar `#### Doutrina` e identificar o autor ou a obra quando disponível, sem tag;
- divergência: usar `#### Divergências` e apresentar as posições, com as respectivas fontes;
- revogação ou alteração: usar texto explícito, como `Revogado por ...` ou `Redação alterada por ...`, dentro de uma seção histórica quando aplicável.

O artigo, inciso, parágrafo ou alínea é sempre fonte de apoio, nunca título, ramo ou conteúdo isolado. Não criar itens compostos apenas por `art. 167`, `§ 1º`, `inciso II` ou equivalente.

### B04-R04 — Divergência, revogação e alteração — OBRIGATÓRIA | ERRO

- Divergência: norma ou entendimento vigente com interpretação controvertida.
- Revogação: norma ou dispositivo sem vigência atual.
- Alteração: dispositivo que permanece vigente com redação modificada.

É erro apresentar conteúdo revogado como vigente ou controvérsia como entendimento pacífico.

### B04-R05 — Relação entre regra e exceção — OBRIGATÓRIA | ERRO

A exceção deve ficar na mesma subárvore da regra geral e indicar qual hipótese modifica. Exceção órfã é erro.

Ordem recomendada: regra → exceção → divergência → histórico.

### B04-R06 — Uma proposição por item — OBRIGATÓRIA semanticamente | ALERTA automático

Prazo, marco inicial, exceção e consequência devem ser separados quando constituírem proposições independentes.

Emitir alerta automático quando houver:

- item acima de 160 caracteres;
- ponto e vírgula entre cláusulas independentes;
- múltiplos verbos deônticos;
- conectores como `além disso`, `porém` e `e também`.

Hipótese e consequência que formem uma única regra jurídica podem permanecer juntas.

### B04-R07 — Listas curtas e sem repetição — RECOMENDADA | ALERTA

Evitar texto corrido, repetições entre ramos e transcrição extensa de dispositivos. Cada item deve preservar o sentido jurídico necessário sem reproduzir conteúdo dispensável.

### B04-R08 — Tabelas comparativas — RECOMENDADA | ALERTA

Usar tabela Markdown quando a informação ficar mais clara pela comparação direta de elementos paralelos.

A tabela é preferível quando houver:

- três ou mais institutos, modalidades ou regimes descritos segundo o mesmo critério; ou
- dois ou mais elementos comparados por dois ou mais critérios recorrentes; ou
- seção intitulada `Comparação`, `Distinções`, `Diferenças` ou equivalente que repetiria os mesmos campos em vários itens.

Nessas situações, uma lista com linhas independentes deve gerar alerta para possível conversão em tabela.

#### Estrutura obrigatória da tabela

- colocar a tabela imediatamente abaixo do heading que identifica a comparação;
- usar a primeira coluna para o objeto comparado;
- usar as demais colunas para critérios homogêneos e explicitamente nomeados;
- manter uma linha por objeto e uma coluna por critério;
- escrever células curtas, autônomas e semanticamente paralelas;
- indicar o diploma e o status jurídico em texto curto nas células quando forem aplicáveis, sem tags entre colchetes;
- usar alinhamento Markdown simples, sem HTML necessário para a compreensão.

#### Limites ergonômicos

- Preferir entre 2 e 5 colunas.
- Preferir até 10 linhas de conteúdo, além do cabeçalho.
- Célula acima de 120 caracteres gera alerta.
- Tabela acima desses limites deve ser dividida por critério, por grupo de institutos ou convertida em mapa próprio.
- A tabela deve ser conferida no render-check com `maxWidth: 300`; corte, sobreposição ou fonte ilegível exige reorganização.

#### Quando manter lista ou árvore

Não usar tabela para:

- sequência cronológica ou procedimento passo a passo;
- relação hierárquica entre regra, exceção e consequência;
- conteúdo sobre um único instituto sem critérios repetidos;
- transcrição extensa de artigos, jurisprudência ou doutrina;
- comparação com campos tão diferentes que produza muitas células vazias.

Nesses casos, manter headings e listas.

#### Exemplo comparativo

Em vez de:

```markdown
### Comparação
- Reajustamento → índice prévio e inflação ordinária
- Repactuação → análise dos custos, requerimento do contratado e serviço contínuo com mão de obra exclusiva ou predominante
- Revisão → evento extraordinário e comprovado
```

Preferir:

```markdown
### Comparação

| Instituto | Critério distintivo | Aplicação |
|---|---|---|
| Reajustamento | Índice previamente definido | Inflação ordinária |
| Repactuação | Análise da variação dos custos e requerimento do contratado | Serviço contínuo com mão de obra exclusiva ou predominante |
| Revisão | Evento extraordinário e comprovado | Restabelecimento do equilíbrio econômico-financeiro |
```

### B04-R09 — Remissão legal — RECOMENDADA | ALERTA

Por padrão, a remissão deve ser registrada no próprio item.

É permitido criar `#### Remissões` quando houver:

- três ou mais remissões relevantes;
- cadeia complexa de remissões; ou
- regime material autônomo indispensável à compreensão.

### B04-R10 — Procedimento de atualização — OBRIGATÓRIA | ERRO

Ao atualizar um mapa:

1. localizar o `###` canônico por nome normalizado, sinônimos, base legal e caminho;
2. fundir a informação quando houver identidade material;
3. criar item novo quando mudar hipótese, efeito, fonte ou autoridade;
4. preservar posições incompatíveis ainda vigentes em uma seção `#### Divergências`, com suas fontes;
5. substituir a regra atual em caso de revogação ou alteração e registrar o histórico em texto explícito quando o perfil o admitir;
6. corrigir erro de transcrição no corpo principal;
7. atualizar `updated` e `revised` conforme o tipo de mudança;
8. não criar outro `###` para o mesmo instituto.

### B04-R11 — Histórico conforme o perfil — OBRIGATÓRIA | ERRO

- `rapida` e `objetiva`: manter no corpo principal o direito vigente; histórico apenas quando indispensável.
- `discursiva` e `aprofundada`: histórico relevante pode permanecer em seção própria, com indicação textual da revogação ou alteração.
- É inválido manter regra superada sem indicação textual de seu status ou apresentá-la como vigente.

## B05 — Revisão e checklist de validação

A validação deve separar análise sintática, revisão jurídica e renderização.

### Erros bloqueantes

- [ ] **E01** — Existe exatamente um `#` no arquivo.
- [ ] **E02** — Nenhum heading aprofunda mais de um nível por vez.
- [ ] **E03** — Não existe heading `######` ou mais profundo.
- [ ] **E04** — Nenhum título usa artigo de lei como eixo.
- [ ] **E05** — Nenhum título contém pergunta ou oração normativa completa.
- [ ] **E06** — Nenhum título ultrapassa 60 caracteres sem a exceção técnica documentada até 70.
- [ ] **E07** — Nenhum heading está vazio.
- [ ] **E08** — Toda citação de artigo identifica o diploma.
- [ ] **E09** — Toda exceção possui regra geral correspondente na mesma subárvore.
- [ ] **E10** — Jurisprudência, doutrina, divergência, revogação e alteração estão corretamente marcadas.
- [ ] **E11** — Nenhum conteúdo revogado aparece como vigente.
- [ ] **E12** — Não existe `###` canônico duplicado.
- [ ] **E13** — Categorias genéricas em `##` ou `###` identificam o instituto.
- [ ] **E14** — Não existem símbolos de prioridade nos headings.
- [ ] **E15** — O frontmatter contém todos os campos obrigatórios e valores válidos.
- [ ] **E16** — O frontmatter contém a configuração visual obrigatória de B01-R05, com YAML válido e valores corretos.

### Alertas calibráveis

- [ ] **A01** — Rótulos com mais de 40 caracteres ou 4 palavras foram revisados.
- [ ] **A02** — Cadeias de três ou mais headings com filho único foram revisadas.
- [ ] **A03** — Quantidades de irmãos acima dos limites de B02-R12 foram revisadas.
- [ ] **A04** — Arquivo com mais de 180 nós foi avaliado para divisão.
- [ ] **A05** — Macrotema com mais de 50 nós ou 35% do total foi avaliado para divisão.
- [ ] **A06** — Itens acima de 160 caracteres foram revisados.
- [ ] **A07** — Listas com mais de dois níveis de indentação foram reorganizadas.
- [ ] **A08** — Títulos com três ou mais linhas no Markmap foram revisados.
- [ ] **A09** — Categorias fora do vocabulário recomendado foram revisadas.
- [ ] **A10** — Itens com indício de mais de uma proposição foram revisados.
- [ ] **A11** — Comparações repetitivas foram convertidas em tabela quando atendem aos critérios de B04-R08.
- [ ] **A12** — Tabelas acima de 5 colunas, 10 linhas ou 120 caracteres por célula foram revisadas.

### Render-check — OBRIGATÓRIO

Simular ou inspecionar a renderização com a paleta definida, `colorFreezeLevel: 3`, `initialExpandLevel: 2` e `maxWidth: 300`.

Antes da aprovação, revisar:

- títulos que ocupem três ou mais linhas;
- ramos que concentrem mais de 50% dos nós inicialmente visíveis;
- tabelas cortadas, sobrepostas, ilegíveis ou largas demais;
- colisões, sobreposição ou navegação excessivamente profunda.

### Revisão jurídica — OBRIGATÓRIA

Confirmar:

- vigência das normas;
- correspondência entre a proposição e a fonte citada;
- identificação correta de exceções e divergências;
- distinção correta entre conteúdo revogado, alterado e divergente;
- compatibilidade do conteúdo com a data `updated`.

## B06 — Perfis de estudo

O perfil declarado no frontmatter determina a profundidade e o tipo de informação incluída. Frequência em provas pode ser metadado de prioridade, mas não condição automática de inclusão.

### `rapida`

- conceito;
- distinção central;
- regra-chave;
- prazo ou efeito principal.

### `objetiva`

Inclui o conteúdo de `rapida` e acrescenta:

- requisitos e hipóteses;
- legitimados e competências;
- prazos específicos;
- exceções;
- artigos relevantes com diploma.

### `discursiva`

Inclui o conteúdo de `objetiva` e acrescenta:

- fundamentos;
- relações sistemáticas;
- distinções entre institutos;
- jurisprudência predominante em seção própria, com tribunal e referência.

### `aprofundada`

Inclui o conteúdo de `discursiva` e acrescenta:

- doutrina em seção própria, com autor ou obra quando disponível;
- divergências em seção própria, com as posições e suas fontes;
- posições minoritárias;
- histórico legislativo;
- remissões complexas.

## B07 — Suíte de casos de teste

Estes casos devem validar a IA geradora e o linter antes da aprovação de um mapa novo.

### T01 — Instituto simples

- **Correto:** `###` seguido diretamente de itens com conceito, requisito e efeito.
- **Incorreto:** criar várias categorias `####`, cada uma com um único item sem ganho de navegação.

### T02 — Regra geral com exceção

- **Correto:** regra e exceção sob o mesmo `###`, com heading ou texto explícito.
- **Incorreto:** `### Exceção` como ramo irmão do instituto.

### T03 — Instituto em diplomas diferentes

- **Correto:** um `###` canônico com subdivisões por diploma.
- **Incorreto:** duplicar integralmente o instituto em macrotemas separados, salvo organização por diploma com referência cruzada.

### T04 — Artigo com muitos incisos

- **Correto:** agrupar os incisos por função jurídica em itens sob uma categoria.
- **Incorreto:** criar um `###` ou `####` por inciso.

### T05 — Divergência jurisprudencial

- **Correto:** usar seção de jurisprudência ou divergência, apresentar as posições e identificar o tribunal.
- **Incorreto:** apresentar uma posição controvertida como regra pacífica ou como regra legal.

### T06 — Dispositivo revogado ou alterado

- **Correto:** distinguir conteúdo revogado de conteúdo alterado e apresentar claramente a regra vigente.
- **Incorreto:** manter texto revogado sem indicação de status como se estivesse vigente.

### T07 — Tema extenso

- **Correto:** avaliar a divisão quando dois ou mais gatilhos de B02-R13 forem acionados.
- **Incorreto:** manter um arquivo excessivamente concentrado sem revisão ergonômica.

### T08 — Atualização parcialmente repetida

- **Correto:** localizar o `###` canônico, fundir o conteúdo idêntico e registrar conflitos, revogações ou alterações em texto explícito.
- **Incorreto:** criar um segundo `###` homônimo em vez de atualizar o existente.

### T09 — Comparação entre institutos

- **Correto:** usar tabela com uma linha por instituto e colunas para critérios comuns.
- **Incorreto:** repetir em três ou mais itens os mesmos campos comparativos quando uma tabela permitir leitura direta.
