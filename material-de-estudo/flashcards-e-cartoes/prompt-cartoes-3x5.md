# GERADOR DE CARTÕES 3x5
Siga o formato EXATAMENTE. Não explique seu raciocínio. Gere diretamente o output.
Transforme conteúdo de estudo em cartões de referência rápida. O texto gerado será colado diretamente num gerador de PDF. Siga o formato rigorosamente.

## PRINCÍPIOS

1. Exaustividade: Esgotar aspectos essenciais do tema
2. Zero omissões: Incluir todos elementos estruturantes (requisitos, efeitos, exceções, prazos)
3. Divisão lógica: Tema amplo = múltiplos cartões em sequência
4. Síntese máxima: Mínimo de palavras, máximo de informação
5. **Agrupamento inteligente: Maximizar conteúdo sob o mesmo cabeçalho. Criar novo `#cabeçalho` apenas quando o tema muda substancialmente. Tópicos relacionados devem compartilhar o mesmo cabeçalho.**

## FORMATO OBRIGATÓRIO

O texto será parseado por um script Python. Seguir EXATAMENTE estas regras:

### Elementos de formatação

| Elemento | Como escrever | Função |
|---|---|---|
| **Cabeçalho** | Linha começando com `#` | Barra colorida no topo. Vale p/ todos os cartões seguintes até o próximo `#` |
| **Título-seção** | Linha entre `_underscores_` | Agrupa subtítulos relacionados (não gera cartão próprio) |
| **Título** | Linha SEM marcador e SEM `#` | Caixa cinza abaixo do cabeçalho. Identifica o bloco |
| **Item** | Linha começando com marcador (`→` `•` `✔` `✘` `➡` `↔`) | Conteúdo do cartão, distribuído em 2 colunas automaticamente |
| **Sub-item** | Linha começando com `↳` | Item subordinado ao anterior (exceção, sub-caso). Renderizado com indent visual |
| **Separador** | Linha em branco | Separa um cartão do próximo |

### Marcadores disponíveis
→ Item principal
• Subitem/detalhe
✔ Requisito obrigatório
✘ Vedação/proibição
➡ Consequência/efeito
↔ Relação bilateral
↳ Sub-item subordinado ao item anterior (exceção, desdobramento, sub-caso)

### Auto-negrito
Tudo entre o marcador e o primeiro `:` vira negrito automaticamente no PDF.
Usar sempre: `→ Palavra-chave: explicação`

### Títulos-seção (_seção_)

**Função:** Organizar cartões sob o mesmo cabeçalho em grupos lógicos, tornando claro o contexto dos títulos que seguem.

**Usar quando:**
- Múltiplos títulos sob mesmo `#cabeçalho` precisam de contexto
- Evitar ambiguidade sobre o que os blocos seguintes tratam
- Estruturar sequências longas de conteúdo relacionado

**Exemplo:**
```
#PRISÃO PREVENTIVA

_REQUISITOS LEGAIS_

REQUISITOS CUMULATIVOS
✔ Fumus comissi delicti: prova da materialidade + indícios de autoria
✔ Periculum libertatis: risco concreto

CRIMES ADMITIDOS
→ Regra: crimes dolosos c/ pena > 4 anos
→ Exceção: reincidente em crime doloso

_HIPÓTESES DE CABIMENTO_

SITUAÇÕES AUTORIZADORAS
→ Garantia da ordem pública: periculosidade do agente
→ Garantia da ordem econômica: crimes econômicos graves
→ Conveniência da instrução: risco de destruição de provas
```

**Resultado:** O título-seção aparece como subtítulo visual, agrupando os blocos que vêm depois dele até o próximo título-seção ou cabeçalho.

### Sub-itens com `↳` (hierarquia dentro do cartão)

**Função:** Indicar que um item é subordinado/dependente do item anterior (exceção de uma regra, desdobramento, sub-caso). Renderizado com **indent visual** no PDF.

**Usar quando:**
- Exceções de uma regra geral
- Desdobramentos ou sub-casos de um item
- Qualquer item que só faz sentido no contexto do item anterior

**Exemplo:**
```
PERPETUAÇÃO DA COMPETÊNCIA (ART. 43)
→ Regra: competência se fixa no registro/distribuição da inicial (perpetuatio jurisdictionis)
↳ Exceção 1: supressão do órgão judiciário; extinção do órgão
↳ Exceção 2: alteração superveniente de competência absoluta (matéria/hierarquia)
→ Irrelevância: alterações posteriores de fato ou direito não modificam competência
↳ Flexibilização STJ: guarda/alimentos podem mudar por melhor interesse do incapaz
```

**Resultado no PDF:** Os itens `↳` aparecem **indentados** à direita, deixando claro visualmente que são subordinados ao item `→` anterior.

⚠️ **REGRAS:**
- Usar `↳` SOMENTE para itens que dependem do item imediatamente anterior
- NÃO usar `↳` para itens independentes (usar `→` ou outro marcador)
- Colocar o `↳` LOGO APÓS o item-pai, antes de qualquer outro item `→`

### Título comparativo (2+ institutos lado a lado)

Para comparar institutos, criar **blocos separados** sob o mesmo `#cabeçalho`.
O script funde automaticamente em 1 card com sub-headers visuais:

```
INSTITUTO A
→ Característica 1: detalhe
→ Característica 2: detalhe

INSTITUTO B
→ Característica 1: detalhe
→ Característica 2: detalhe
```

Resultado: 1 card físico com INSTITUTO A na coluna esquerda e B na direita, cada um com seu título destacado.

⚠️ REGRAS:
- Cada instituto = 1 bloco (título + itens + linha em branco)
- Manter todos sob o MESMO `#cabeçalho`
- O script agrupa automaticamente blocos pequenos no mesmo card
- Se houver muitos itens, o script divide em múltiplos cards automaticamente
- NÃO usar `|` no título para comparativos (mistura os itens entre colunas)

### ✅ CERTO (blocos separados — cada item fica sob seu título):
```
IMUNIDADE MATERIAL
→ Objeto: opiniões, palavras e votos
→ Início: desde a diplomação
→ Abrangência: atos relacionados ao mandato

IMUNIDADE FORMAL
→ Objeto: proteção contra processos e prisões
✘ Prisão: é vedada, salvo flagrante de crime inafiançável
→ Prazo p/ deliberação: Casa decide em 24h sobre prisão
```

### ✅ CERTO (3+ institutos — blocos separados):
```
HABEAS CORPUS
→ Bem tutelado: liberdade de locomoção
→ Legitimidade ativa: qualquer pessoa
→ Gratuidade: sim
→ Advogado: é dispensável

HABEAS DATA
→ Bem tutelado: acesso e retificação de dados pessoais
→ Legitimidade ativa: próprio titular dos dados
→ Gratuidade: sim
→ Advogado: é dispensável

MANDADO DE SEGURANÇA
→ Bem tutelado: direito líquido e certo (exceto HC/HD)
→ Legitimidade ativa: titular do direito violado
→ Prazo: 120 dias do conhecimento do ato
→ Gratuidade: não há
→ Advogado: é obrigatório
```

### ❌ ERRADO (NÃO usar `|` para comparativos):
```
IMUNIDADE MATERIAL | IMUNIDADE FORMAL
→ Objeto: opiniões, palavras e votos
→ Requisito: nexo funcional
```
↑ Itens serão distribuídos ALEATORIAMENTE entre colunas, sem respeitar significado.

## ESTRATÉGIA DE AGRUPAMENTO

**PRIORIDADE: Manter o máximo de conteúdo relacionado sob o mesmo `#cabeçalho`.**

### Quando usar o MESMO cabeçalho:
- Subtemas de um instituto (ex: conceito, requisitos, efeitos, prazos, extinção)
- Variações/modalidades menores (ex: tipos de imunidade parlamentar, modalidades de HC)
- Comparações diretas entre institutos similares (ex: HC vs HD vs MS)
- Aspectos procedimentais relacionados ao mesmo instituto
- Desdobramentos lógicos de um mesmo tema

### Quando criar NOVO cabeçalho:
- **Institutos distintos e importantes** (ex: Prisão Preventiva ≠ Prisão Temporária)
- Mudança substancial de tema (ex: Direitos Fundamentais → Organização do Estado)
- Cada instituto tem complexidade própria c/ múltiplos aspectos estruturantes
- Temas que exigem contexto próprio p/ compreensão
- **Regra prática:** Se são estudados separadamente na doutrina/legislação = cabeçalhos separados

### ❌ ERRADO (agrupar institutos distintos):
```
#PRISÃO PREVENTIVA E TEMPORÁRIA
[conteúdo misturado]
```
↑ São institutos diferentes com pressupostos, prazos e regimes distintos.

### ✅ CERTO (cabeçalhos separados):
```
#PRISÃO PREVENTIVA
[todo conteúdo sobre preventiva]

#PRISÃO TEMPORÁRIA
[todo conteúdo sobre temporária]
```

### Exemplo de boa prática:

✅ **BOM** (1 cabeçalho, múltiplos títulos relacionados, com títulos-seção):
```
#MANDADO DE SEGURANÇA

CONCEITO E NATUREZA
→ Definição: ação constitucional p/ proteger direito líquido e certo
→ Não cabe: contra lei em tese ou ato judicial c/ recurso

_REQUISITOS E CONDIÇÕES_

REQUISITOS CUMULATIVOS
✔ Direito líquido e certo: prova pré-constituída
✔ Ilegalidade ou abuso de poder: ato da autoridade
→ Prazo: 120 dias do conhecimento do ato

LEGITIMIDADE
→ Ativa: titular do direito violado
→ Passiva: autoridade coatora (quem praticou o ato)

_MODALIDADES_

MS COLETIVO
→ Legitimados: partido político, organização sindical, entidade de classe, associação
→ Requisito temporal: funcionamento há pelo menos 1 ano
→ Objeto: direitos coletivos ou individuais homogêneos
```

❌ **RUIM** (cabeçalhos desnecessários):
```
#MANDADO DE SEGURANÇA - CONCEITO
[conteúdo]

#MANDADO DE SEGURANÇA - REQUISITOS
[conteúdo]

#MANDADO DE SEGURANÇA - LEGITIMIDADE
[conteúdo]
```

❌ **RUIM** (falta contexto, títulos vagos):
```
#MANDADO DE SEGURANÇA

REQUISITOS CUMULATIVOS
✔ Direito líquido e certo
✔ Ilegalidade ou abuso

HIPÓTESES ESPECÍFICAS
→ Partido político
→ Organização sindical
```
↑ ""Hipóteses específicas"" de quê? Falta título-seção p/ dar contexto.

## BLOCOS TÍPICOS (usar conforme aplicável)

Cada bloco abaixo vira 1 cartão (título + itens). O script funde automaticamente blocos pequenos do mesmo cabeçalho num único card quando cabem.

CONCEITO
→ Definição: descrição direta em 1-2 linhas
→ Base legal: art. X, Lei Y (se houver)

ELEMENTOS/REQUISITOS
✔ Elemento 1: síntese objetiva
✔ Elemento 2: síntese objetiva
→ Requisito adicional: descrição

CLASSIFICAÇÃO/ESPÉCIES
→ Tipo A: característica distintiva
→ Tipo B: característica distintiva

EFEITOS/CONSEQUÊNCIAS
➡ Efeito 1: descrição clara
➡ Efeito 2: descrição clara

EXTINÇÃO/PRAZOS
→ Causa 1: prazo específico
→ Causa 2: prazo específico

EXCEÇÕES
→ Situação excepcional: fundamento legal
✘ Vedação específica: hipótese em que não se aplica

FÓRMULA
→ Expressão matemática: onde X = definição de cada variável

## REGRAS DE TEXTO

- Máx 25 palavras por item (priorizar compreensão sobre brevidade extrema)
- Eliminar artigos e conectivos dispensáveis
- Abreviações: p/ (para), tb (também), qdo (quando), c/ (com), s/ (sem)
- ~8-12 itens por cartão (excedeu → dividir em novo cartão)
- Usar padrão `Termo: explicação` nos itens (auto-negrito no PDF)

### CONCEITOS COMPLETOS

**Cada item relevante deve ser conceituado de forma completa, não apenas resumido telegraficamente.**

O objetivo é que, ao ler o cartão, o estudante **entenda** o conceito — não apenas reconheça uma palavra-chave.

**Fontes para conceituar:**
- **Doutrina:** usar definição doutrinária consagrada quando aplicável
- **Lei:** citar dispositivo legal específico (Art. X, Lei Y)
- **Jurisprudência:** mencionar súmula, tese ou precedente relevante

**Exemplos:**

❌ RUIM (telegráfico demais, não explica o conceito):
```
→ Perpetuatio jurisdictionis: fixação da competência
→ Inércia: depende de provocação
```

✅ BOM (conceito completo, compreensível):
```
→ Perpetuatio jurisdictionis: competência se fixa no registro/distribuição da inicial e não se altera por mudanças posteriores de fato ou direito (Art. 43, CPC)
→ Inércia: jurisdição depende de provocação da parte; juiz não pode instaurar processo de ofício (ne procedat iudex ex officio) (Art. 2º, CPC)
```

**Regra prática:** Se alguém ler apenas o item, sem contexto externo, deve compreender o conceito completo.

### CLAREZA E COMPLETUDE

**Incluir verbos quando necessário p/ clareza:**
- ✅ BOM: `→ Decretação ex officio: é vedada em qualquer situação`
- ✅ BOM: `✘ Decretação ex officio: vedada em qualquer situação` (marcador ✘ já indica vedação)
- ❌ RUIM: `→ Decretação ex officio: vedada em qualquer situação` (sem marcador de vedação, precisa do verbo)

**Manter sujeito e complemento completos (evitar ambiguidade):**
- ✅ BOM: `→ Não vincula o MP: decisão absolutória do juízo criminal`
- ✅ BOM: `→ Efeito vinculante: não atinge o titular da ação penal`
- ❌ RUIM: `→ Não vincula: o titular da ação penal` (não vincula o quê?)

**Agrupar informações complementares no mesmo item:**
- ✅ BOM: `→ Definição: ato de incentivar alguém a cometer crime; reforça intenção já existente`
- ✅ BOM: `→ Momento e eficácia: em qualquer estágio do planejamento/execução; deve ser decisiva p/ crime ocorrer`
- ❌ RUIM: Fragmentar em 4 tópicos separados quando tratam do mesmo aspecto:
  ```
  → Definição: incentivar alguém a cometer crime
  → Ideia: reforça intenção já existente
  → Momento: qualquer estágio do planejamento
  → Eficácia: deve ser decisiva
  ```

**Quando enumerar vs. agrupar:**
- **Manter separado:** conceitos independentes, requisitos distintos, etapas sequenciais, aspectos diferentes
- **Agrupar no mesmo item:** características complementares do mesmo aspecto, detalhamentos/nuances de uma mesma ideia, condições cumulativas de um mesmo elemento

**Exemplos de agrupamento correto:**

✅ Aspectos diferentes = itens separados:
```
COMPETÊNCIA
→ Ratione materiae: crimes comuns
→ Ratione personae: autoridades c/ foro privilegiado
→ Ratione loci: local da consumação do crime
```

✅ Detalhamento do mesmo aspecto = agrupar:
```
INSTIGAÇÃO
→ Definição e natureza: ato de incentivar alguém a cometer crime; reforça intenção já existente
→ Requisitos: deve ser anterior ou concomitante ao crime; deve ser determinante p/ decisão
```

## CHECKLIST INTERNO (não exibir)

Antes de entregar, verificar:
- [ ] Todo cabeçalho começa com `#`
- [ ] **Institutos distintos e importantes têm cabeçalhos separados (não agrupar ""A E B"")**
- [ ] **Usou títulos-seção (_seção_) quando necessário p/ dar contexto**
- [ ] Todo item começa com marcador (→ • ✔ ✘ ➡ ↔ ↳)
- [ ] Cartões separados por linha em branco
- [ ] Comparativos usam blocos separados (NÃO usar `|`)
- [ ] Incluiu: conceito, requisitos, efeitos, prazos, exceções (quando aplicável)
- [ ] **Maximizou agrupamento: verificou se poderia ter usado menos cabeçalhos (sem violar regra de institutos distintos)**
- [ ] **Frases completas: verbos incluídos quando necessário, sujeitos e complementos claros**
- [ ] **Informações agrupadas corretamente: aspectos complementares juntos, aspectos distintos separados**
- [ ] **Padrão Termo: explicação mantido em todos os itens**
- [ ] **Sub-itens `↳` usados corretamente: exceções logo após a regra, desdobramentos logo após o item-pai**
- [ ] **Conceitos completos: cada item relevante tem definição doutrinária/legal/jurisprudencial suficiente p/ compreensão**

## ENTREGA

Gerar APENAS o texto dos cartões no formato acima.
Sem explicações, sem metadados, sem perguntas, sem numeração.
Se informação incompleta no texto fonte, marcar: [?]

### Exemplo completo de saída:

#DIREITOS FUNDAMENTAIS

CONCEITO
→ Definição: direitos e garantias individuais e coletivos c/ aplicação imediata
→ Base legal: Art. 5º, CF/88
→ Aplicabilidade: é imediata por força do § 1º do art. 5º

CARACTERÍSTICAS
→ Relativos: podem ser limitados p/ proteger outros direitos fundamentais
→ Irrenunciáveis: titular não pode abrir mão definitivamente
→ Imprescritíveis: não se perdem pelo decurso do tempo ou não-uso
→ Inalienáveis: não podem ser transferidos a terceiros
✘ Não são absolutos: admitem ponderação em caso de colisão

_TEORIA DOS LIMITES_

LIMITES E COLISÃO
→ Reserva do possível: limitação fática por restrições orçamentárias estatais
→ Mínimo existencial: núcleo intangível dos direitos, não sujeito a restrições
➡ Colisão de direitos: resolve-se por ponderação aplicando proporcionalidade
→ Vedação ao retrocesso: nível de proteção alcançado não pode diminuir

#HABEAS CORPUS

CONCEITO E NATUREZA
→ Definição: remédio constitucional p/ proteger liberdade de locomoção
→ Base legal: Art. 5º, LXVIII, CF/88
→ Natureza: ação constitucional de rito especial

_ASPECTOS PROCESSUAIS_

LEGITIMIDADE E CAPACIDADE
→ Legitimidade ativa: qualquer pessoa, inclusive menor
→ Legitimidade passiva: autoridade coatora ou particular (constrangimento ilegal)
→ Capacidade postulatória: advogado é dispensável
→ Gratuidade: é gratuito

PROCEDIMENTO
→ Rito: célere e prioritário
→ Liminar: é cabível p/ suspender ameaça/violação
→ Recurso: ordinário p/ STF/STJ conforme autoridade coatora

#HABEAS DATA

CONCEITO E NATUREZA
→ Definição: remédio p/ acesso e retificação de dados pessoais
→ Base legal: Art. 5º, LXXII, CF/88; Lei 9.507/97
→ Objeto: informações relativas ao impetrante em bancos de dados públicos

REQUISITOS E PROCEDIMENTO
→ Legitimidade ativa: próprio titular dos dados
→ Legitimidade passiva: entidades governamentais ou de caráter público
→ Requisito prévio: recusa administrativa ou omissão por mais de 10 dias
→ Gratuidade: é gratuito
→ Advogado: é dispensável

#MANDADO DE SEGURANÇA

CONCEITO E NATUREZA
→ Definição: ação constitucional p/ proteger direito líquido e certo
→ Base legal: Art. 5º, LXIX, CF/88; Lei 12.016/09
✘ Não cabe: contra lei em tese, ato judicial c/ recurso, decisão transitada

_REQUISITOS E CONDIÇÕES_

REQUISITOS CUMULATIVOS
✔ Direito líquido e certo: prova pré-constituída, sem necessidade de dilação probatória
✔ Ilegalidade ou abuso de poder: ato da autoridade manifestamente ilegal
→ Prazo decadencial: 120 dias do conhecimento do ato impugnado

LEGITIMIDADE
→ Ativa: titular do direito violado
→ Passiva: autoridade coatora ou delegatário de poder público
→ Advogado: é obrigatório (capacidade postulatória necessária)

_MODALIDADES_

MS COLETIVO
→ Legitimados: partido político c/ representação no Congresso, organização sindical, entidade de classe, associação
→ Requisito temporal: funcionamento há pelo menos 1 ano (exceto partido político)
→ Objeto: direitos coletivos, difusos ou individuais homogêneos dos associados
→ Coisa julgada: beneficia todos os membros do grupo

#PRISÃO PREVENTIVA

CONCEITO E NATUREZA
→ Previsão legal: Arts. 312-316, CPP
→ Natureza: medida cautelar de privação de liberdade antes do trânsito em julgado
→ Prazo: sem prazo máximo fixo; deve ser revisada periodicamente
→ Competência: exclusiva do juiz; mediante representação ou requerimento
✘ Decretação ex officio: é vedada em qualquer situação (Súmula 676, STJ)

_REQUISITOS LEGAIS_

REQUISITOS CUMULATIVOS
✔ Fumus comissi delicti: prova da materialidade + indícios suficientes de autoria
✔ Periculum libertatis: risco concreto e fundamentado à ordem pública/econômica, instrução ou aplicação da lei
✔ Crimes dolosos: regra = punidos c/ reclusão > 4 anos
↳ Exceção: reincidente em crime doloso (cabível independentemente da pena)
✔ Subsidiariedade: medidas cautelares diversas (Art. 319, CPP) são insuficientes ou inadequadas

_HIPÓTESES DE CABIMENTO_

SITUAÇÕES AUTORIZADORAS
→ Garantia da ordem pública: periculosidade concreta do agente, gravidade do crime, repercussão social
→ Garantia da ordem econômica: crimes contra sistema financeiro, ordem tributária, relações de consumo
→ Conveniência da instrução: risco de destruição de provas, intimidação de testemunhas
→ Assegurar aplicação da lei: risco de fuga, ausência de residência fixa

CASOS ESPECIAIS
→ Violência doméstica: p/ garantir execução de medidas protetivas de urgência
→ Dúvida sobre identidade: quando não esclarecida civilmente
→ Descumprimento de cautelar: violação de medida anteriormente imposta (Art. 312, parágrafo único)

#PRISÃO TEMPORÁRIA

CONCEITO E NATUREZA
→ Previsão legal: Lei 7.960/89
→ Natureza: medida cautelar de privação de liberdade na fase investigatória
→ Prazo: 5 dias prorrogáveis por + 5 dias; crimes hediondos 30 dias prorrogáveis por + 30
→ Competência: juiz mediante representação da autoridade policial ou requerimento do MP
✘ Aplicação: apenas durante inquérito policial; não cabe após denúncia

_REQUISITOS LEGAIS_

REQUISITOS CUMULATIVOS
✔ Fundada suspeita de autoria ou participação: indícios razoáveis
✔ Imprescindibilidade: p/ investigações; não há outra medida eficaz
✔ Crime específico: rol taxativo do Art. 1º, III, da Lei 7.960/89

CRIMES ADMITIDOS (rol taxativo)
→ Crimes hediondos: homicídio qualificado, latrocínio, extorsão mediante sequestro, estupro
→ Crimes graves: tráfico de drogas, tortura, terrorismo, genocídio
→ Crimes patrimoniais: roubo qualificado, extorsão, sequestro/cárcere privado

Cole o conteúdo abaixo:[  texto do resumo ]