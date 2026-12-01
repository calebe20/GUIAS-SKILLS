# Design System — EstudoPro

Componentes padronizados em `src/components/ui/design-system/`.

**Regra:** não repita classes Tailwind para botões, chips, tags ou filtros. Importe o componente.

**Catálogo visual (ao vivo):** com o app rodando, abra `#/design-system` — renderiza os componentes reais de `@/ui/design-system` para validação.

**Catálogo HTML para o Conselho de IA:** [`design-system-catalog.html`](../design-system-catalog.html) — versão standalone para colar em um projeto do tipo "Componente de UI" e dividir em blocos com marcadores HTML invisíveis.

```tsx
import {
  DsAlert,
  DsButton,
  DsIconButton,
  DsChipButton,
  DsFilterChip,
  DsChipGroup,
  DsChipLabel,
  DsChipSelect,
  DsToolbarSlot,
  DsDropdownSelect,
  DsSegmentedControl,
  DsFlowToggle,
  DsFlowChip,
  DsField,
  DsInput,
  DsSelect,
  DsStatCard,
  DsStatCardGrid,
  DsPanel,
  DsBadge,
  DsSwitch,
  EmptyState,
  TabNavBar,
  TabNavButton,
  TabNavPanel,
} from '@/ui/design-system';
```

Documentação mobile complementar: [DESIGN_MOBILE.md](./DESIGN_MOBILE.md)

Plano de migração completo: [DESIGN_SYSTEM_MIGRATION_PLAN.md](./DESIGN_SYSTEM_MIGRATION_PLAN.md)

---

## Princípio visual

Chips e botões compactos são **preenchidos**, sem borda visível. Diferencie estados por cor de fundo e texto, não por `border`, `ring` ou `outline`.

Referência cromática do catálogo consolidado: Inter como fonte, superfícies
`#f7f4ee` (claro) e `#24231f` (escuro), coral de marca `#c15f3c`, coral forte
`#a94f30` e coral de seleção `#f0b094`.

---

## Quando usar cada componente

| Situação | Componente | Exemplo |
|---|---|---|
| Ação de toolbar (ícone + texto) | `DsChipButton` | Importar, JSON, Processar Dia |
| Ação só com ícone | `DsIconButton` ou `DsIconChip` | Ações gerais ou compactas, como renomear/excluir |
| Filtro toggle / segmentado | `DsFilterChip` + `DsChipGroup` | Todas / Pendentes, filtros do banco |
| Alternância de abas / modos | `DsSegmentedControl` | Semana/Mês/Ano, Horas/Questões |
| Toggle com fluxo de cor L↔R | `DsFlowToggle` | Adaptativo / Modo Questões, Timer / Pomodoro |
| Tag/label com o mesmo fluxo | `DsFlowChip` | LEI SECA em Últimos Estudos |
| Bloco de métrica / KPI | `DsStatCard` + `DsStatCardGrid` | Ofensiva, Aprendidos, Total de horas |
| Campo de texto / select compacto | `DsInput` + `DsDropdownSelect` | Título do estudo, disciplina |
| Container / seção sem borda | `DsPanel` (`tone="soft"` ou `"sunken"`) | Formulário flashcard, editor, sub-decks |
| Tag informativa (não clicável) | `DsChipLabel` ou `DsBadge` | Ciclo #3, GPT_5.2 |
| Trigger de dropdown compacto | `DsChipSelect` | Seletor CARTÓRIO no header |
| Select com menu customizado | `DsDropdownSelect` | Matéria, tema, filtros IA |
| Ação principal / formulário | `DsButton` | Gerar Ciclo, Salvar |
| Abas de página | `TabNavBar` + `TabNavButton` (+ `TabNavPanel`) | Python, Settings, Dashboard, Accuracy |
| Callout / alerta em modal | `DsAlert` (`info` \| `success` \| `error` \| `warning`) | BulkImport, AIAnalysis |
| Rodapé de modal | `ModalFooter` + `ModalCancelButton` / `ModalConfirmButton` | Rename/Create theme |
| Switch on/off | `DsSwitch` | AiSettings, Timer auto-start |
| Estado vazio | `EmptyState` | Nenhuma sessão, nenhum resultado |
| Divisor redimensionável entre colunas | `useDsColumnResize` + `DsColumnResizeHandle` | Banco de questões, sessão adaptativa |

---

## Exemplos

### Botões e ações de ícone

Use `DsButton` para ações principais e de formulário; use `DsIconButton` para
ações compostas apenas por ícone. Em toolbars densas, agrupe os controles em
uma superfície de aproximadamente **36px** de altura, com ícones de 20px e
ações compactas de 24px. O estado ativo deve ser preenchido em coral ou no
tom semântico correspondente, sem criar uma sequência de bordas individuais.

```tsx
<DsButton variant="primary" size="sm" leftIcon={<Save size={13} />}>
  Salvar
</DsButton>

<DsIconButton
  variant="subtle"
  size="icon-xs"
  icon={<Pencil size={12} />}
  aria-label="Editar"
/>
```

### Toolbar de ações

```tsx
<DsChipButton tone="brand" leadingIcon={<Upload size={11} />} onClick={onImport}>
  Importar
</DsChipButton>

<DsChipButton tone="emerald" leadingIcon={<Plus size={11} />} onClick={onCreate}>
  + Assunto
</DsChipButton>
```

**Tons:** `brand` | `emerald` | `sky` | `red` | `amber` | `neutral` | `warning` | `orange`

### Divisor redimensionável de colunas

```tsx
const {
  width,
  isResizing,
  minWidth,
  maxWidth,
  onResizeStart,
  onResizeKeyDown,
  onResizeReset,
} = useDsColumnResize({
  storageKey: 'estudopro:meu-painel-width',
  defaultWidth: 560,
  minWidth: 400,
  maxWidth: 900,
});

<div className="flex min-h-0 overflow-hidden">
  <div className="flex-shrink-0" style={{ width }}>{/* coluna esquerda */}</div>
  <DsColumnResizeHandle
    label="Ajustar largura"
    width={width}
    minWidth={minWidth}
    maxWidth={maxWidth}
    isResizing={isResizing}
    onResizeStart={onResizeStart}
    onResizeKeyDown={onResizeKeyDown}
    onResizeReset={onResizeReset}
  />
  <div className="min-w-0 flex-1">{/* coluna direita */}</div>
</div>
```

Duplo clique no handle restaura a largura padrão. Setas ←/→, Home e End também ajustam.

### Filtros segmentados

```tsx
<DsChipGroup>
  <DsFilterChip selected={filter === 'all'} tone="sky" onClick={() => setFilter('all')}>
    Todas {count}
  </DsFilterChip>
  <DsFilterChip selected={filter === 'starred'} tone="amber" onClick={() => setFilter('starred')}>
    Destacadas
  </DsFilterChip>
</DsChipGroup>
```

- `variant="soft"` (padrão) — fundo suave no item ativo; use para estados
  secundários, como Pendentes e Pausadas.
- `variant="solid"` — item ativo preenchido; o catálogo usa verde esmeralda
  para Ativas e coral para Revisão.
- O estado selecionado pode receber um micro-glow semântico discreto; não use
  borda, `ring` ou `outline` para simular seleção.

O grupo mantém os chips em uma superfície suave, com espaçamento compacto.
Para filtros com destaque forte, preserve o contraste entre o item sólido
selecionado e os itens suaves não selecionados.

### Campos compactos (`DsInput` e `DsDropdownSelect`)

Campos de texto e selects devem compartilhar a mesma geometria: **32px de
altura**, `rounded-lg`, padding horizontal compacto e rótulo em 10px, negrito,
em caixa alta e com espaçamento entre letras. O foco usa apenas a troca de
borda para o coral de marca e uma superfície coral quase imperceptível — sem
glow neon.

```tsx
<DsField label="Título do estudo" htmlFor="study-title">
  <DsInput id="study-title" value={title} onChange={onTitleChange} />
</DsField>

<DsDropdownSelect
  value={subject}
  onValueChange={setSubject}
  aria-label="Disciplina"
  options={subjectOptions}
/>
```

Use `DsDropdownSelect` quando o menu customizado, grupos ou estados de
seleção forem necessários; para um `<select>` nativo, use `DsSelect` mantendo
a mesma altura e tratamento de foco.

### Switch (liga/desliga)

O `DsSwitch` aprovado é slim: trilho de **28×12px**, thumb branco de 16px
ligeiramente sobreposto ao trilho e deslocamento horizontal curto entre os
estados. O estado ligado usa o coral `#c15f3c`; o desligado usa uma superfície
stone discreta. Mantenha o rótulo à esquerda e o switch alinhado à direita em
linhas de configuração.

### Alertas densos (`DsAlert`)

Para avisos inline e status de sincronização, use a variante densa do alerta:
padding aproximado de **6px 10px**, raio de 6px, texto de 11px e fundo
preenchido de baixa intensidade. O conteúdo deve permanecer em uma linha com
elipse quando for um status transitório; preserve os tons semânticos
`info`, `success`, `error` e `warning` para erros e confirmações que exigem
mais destaque.

### Alternância de abas / modos

Use `DsSegmentedControl` para qualquer toggle entre 2+ opções com a mesma forma visual.

```tsx
<DsSegmentedControl
  value={periodo}
  onValueChange={setPeriodo}
  tone="brand"
  size="sm"
  shape="pill"
  aria-label="Período de visualização"
  options={[
    { value: 'semana', label: 'Semana' },
    { value: 'mes', label: 'Mês' },
    { value: 'ano', label: 'Ano' },
  ]}
/>
```

**Props úteis:** `tone` (`brand` | `neutral` | `emerald` | …), `size` (`xs` | `sm` | `md` | `lg` | `xl`), `shape` (`rounded` | `pill`), `fullWidth`, `uppercase`. Use `lg` ou `xl` quando o controle fizer parte da interação principal, especialmente em telas touch.

**Cor por opção:** passe `activeStyle` na opção quando uma aba precisa de cor diferente (ex.: Lei Seca em verde).

Na referência aprovada, `shape="pill"` usa item `sm` com 28px de altura para
controles principais e item `xs` com 24px para controles auxiliares. A opção
ativa coral usa texto branco e sombra curta; as demais permanecem neutras,
com mudança de fundo apenas no hover.

### Toggle com fluxo de cor (`DsFlowToggle`)

Use `DsFlowToggle` quando o modo ativo precisa do gradiente animado compartilhado (laranja indo e voltando).
O fluxo cobre o grupo inteiro; cada botão só abre uma janela nele. **Não reimplemente** — importe do DS.

```tsx
import { DsFlowToggle } from '@/ui/design-system';

<DsFlowToggle
  value={sessionMode}
  onValueChange={setSessionMode}
  aria-label="Modo da sessão"
  options={[
    { value: 'adaptive', label: 'Adaptativo', icon: <Brain size={11} /> },
    { value: 'bank-only', label: 'Modo Questões', icon: <Library size={11} /> },
  ]}
/>
```

**Props:** `durationSec` (padrão `16`), `options` (`value` | `label` | `icon?` | `disabled?`).

Na versão refinada, prefira `size="md"` quando o toggle fizer parte da
interação principal: altura de 40px, selo circular de 24px para o ícone e
label/subtítulo alinhados à esquerda quando o contexto exigir uma instrução
curta (por exemplo, “toque para pausar”). O gradiente continua compartilhado
por todo o grupo e não deve ser recriado por botão.

Para um único label/tag com o mesmo fluxo (ex.: LEI SECA):

```tsx
import { DsFlowChip } from '@/ui/design-system';

<DsFlowChip>{study.tag}</DsFlowChip>
```

Para filtros/períodos simples sem o fluxo, continue com `DsSegmentedControl`.

### Abas de página (padrão Python)

Use `TabNavBar` + `TabNavButton` para abas de tela. Opcionalmente `TabNavPanel` para o conteúdo com o mesmo fundo.

```tsx
import { TabNavBar, TabNavButton, TabNavPanel } from '@/ui/design-system';

<TabNavBar aria-label="Seções">
  <TabNavButton isActive={tab === 'a'} label="Aba A" icon={IconA} onClick={() => setTab('a')} />
  <TabNavButton isActive={tab === 'b'} label="Aba B" icon={IconB} onClick={() => setTab('b')} />
</TabNavBar>

<TabNavPanel>
  {/* conteúdo */}
</TabNavPanel>
```

Não reimplemente a barra com `div`/`button` + Tailwind — use estes componentes.

A barra e o painel compartilham uma superfície tokenizada clara/escura, com
raios somente nos cantos externos e divisor inferior sutil. A aba ativa usa o
coral de marca e um indicador inferior de 2px; não recupere a antiga superfície
cinza fixa (`#d6d2cc`) em novas implementações.

### Blocos de métrica (KPI)

Use `DsStatCard` para cards de estatística. A referência aprovada usa padding
de **12px** no card compacto, ícone proporcional de **20px** e label em 10px
com caixa alta. O card pode usar fundo elevado com contorno stone sutil; a
borda não deve virar o elemento principal da hierarquia visual.

```tsx
<DsStatCardGrid columns="overview">
  <DsStatCard
    label="Ofensiva"
    value="12 dias"
    icon={<Flame size={16} />}
    iconTone="rose"
  />
  <DsStatCard
    size="sm"
    label="Aprendidos"
    value={42}
    hint="80%+ com 10 respostas"
  />
</DsStatCardGrid>
```

**Layouts:** `vertical` (padrão) | `horizontal` (banner com `trailing`)

**Tamanhos:** `sm` | `md`

**Grids prontos:** `columns="overview"` | `columns="compact"`

Para cards com progresso, mantenha a barra fina, o percentual em destaque e
o comparativo em texto menor. Use o coral apenas como acento de marca e tons
semânticos (como esmeralda) para variações positivas.

### Containers (`DsPanel`)

Painéis de conteúdo são **sem borda** — use `tone="soft"` (fundo suave, como stat cards) ou `tone="sunken"` (rebaixado/inset). Evite `padding="none"` + classes `p-*` conflitantes; prefira `padding="sm"` | `"md"` | `"lg"`.

```tsx
<DsPanel tone="soft" padding="sm">
  <CardList deckId={deckId} />
</DsPanel>

<DsPanel tone="sunken" padding="md">
  {/* seção interna mais escura */}
</DsPanel>
```

**Tons:** `default` (com borda — legado) | `soft` | `sunken` | `flat`

### Dropdown compacto no header

```tsx
<DsChipSelect
  active={Boolean(selected)}
  leadingIcon={<Trophy size={12} />}
  trailingIcon={<ChevronDown size={11} />}
  onClick={toggleMenu}
>
  {selected?.name ?? 'Todos os concursos'}
</DsChipSelect>
```

### Slot de toolbar (ícone + select embutido)

```tsx
<DsToolbarSlot leadingIcon={<Bot size={11} />}>
  <DsDropdownSelect variant="embedded" value={filter} onValueChange={setFilter} options={options} />
</DsToolbarSlot>
```

### Tag de status

```tsx
<DsChipLabel tone="emerald">Ciclo #3</DsChipLabel>
<DsChipLabel tone="brand">{selectedCount} selecionadas</DsChipLabel>
```

---

## Aliases legados

Código antigo pode ainda importar:

- `BankTextButton` → use `DsChipButton`
- `BankIconButton` → use `DsIconChip`

Novos arquivos devem usar os nomes `Ds*`.

---

## Migração

Ao encontrar padrões como:

```tsx
className="inline-flex h-7 items-center gap-1 rounded border ..."
className="bg-white/[0.04] border border-white/[0.06] ..."
```

Substitua pelo componente equivalente desta tabela. O estilo vive em `design-system.css` (classes `ds-*`).

---

## Modelos de blocos (copiar e colar)

Use estes modelos em vez de criar `div` com `border`, `background` e `borderRadius` inline.

### Modelo 1 — Linha de KPIs (4 colunas)

Para totais, precisão, sequência, horas etc.

```tsx
<DsStatCardGrid columns="compact" className="grid-cols-2 lg:grid-cols-4">
  <DsStatCard
    size="sm"
    label="Total de Horas"
    value="378h"
    hint="1.170 sessões"
    hintClassName="text-emerald-400"
  />
  <DsStatCard
    size="sm"
    label="Precisão Atual"
    value="72%"
    hint="taxa de acerto"
    hintClassName="text-emerald-400"
  />
  {/* ...mais cards */}
</DsStatCardGrid>
```

**Quando usar:** topo de abas do dashboard, resumos de sessão, mural de maestria.

**Não use:** `style={{ border: '1px solid ...', background: GD.S2 }}`.

---

### Modelo 2 — Painel com gráfico ou tabela

Container grande para evolução, horas, matérias, consistência.

```tsx
<DsPanel tone="soft" padding="md">
  <div className="mb-4 flex flex-wrap items-start justify-between gap-3">
    <div className="flex min-w-0 items-center gap-3">
      <span className="ds-stat-card__icon ds-stat-card__icon--amber shrink-0">
        <Target size={18} />
      </span>
      <div>
        <p className="m-0 text-[15px] font-bold text-slate-100">Título do painel</p>
        <p className="m-0 mt-0.5 text-[11px] text-slate-500">Subtítulo opcional</p>
      </div>
    </div>

    <div className="flex flex-wrap gap-2">
      <DsBadge variant="success" size="sm">+12pp no período</DsBadge>
      <DsBadge variant="brand" size="sm">+8% crescimento</DsBadge>
    </div>
  </div>

  {/* gráfico, tabela ou conteúdo */}
  <ResponsiveContainer width="100%" height={270}>
    {/* ... */}
  </ResponsiveContainer>
</DsPanel>
```

**Quando usar:** `DashboardEvolutionPanel`, `HorasPanel`, qualquer seção com chart.

**Padding:** `sm` (compacto) | `md` (padrão) | `lg` (formulários).

---

### Modelo 3 — Painel com lista interna

Sub-blocos dentro de um painel sem borda extra.

```tsx
<DsPanel tone="soft" padding="md" className="space-y-3">
  <SectionLabel as="h3">Matérias</SectionLabel>

  <DsPanel tone="sunken" padding="sm">
    {/* linha de lista, ranking, item */}
  </DsPanel>

  <DsPanel tone="sunken" padding="sm">
    {/* outro item */}
  </DsPanel>
</DsPanel>
```

**Quando usar:** listas de decks, rankings, histórico agrupado.

---

### Modelo 4 — Banner horizontal (1 métrica + ação)

```tsx
<DsStatCard
  layout="horizontal"
  size="sm"
  icon={<Brain size={14} />}
  iconTone="brand"
  label="Maestria global"
  hint="42 temas fracos"
  value="68%"
  trailing={<DsChipButton tone="brand" size="xs">Abrir</DsChipButton>}
/>
```

**Quando usar:** cabeçalho de seção com CTA, mural de maestria.

---

### Modelo 5 — Estado vazio

```tsx
<DsPanel tone="soft" padding="md">
  <EmptyState
    icon={<BookOpen size={20} />}
    title="Nenhum dado ainda"
    description="Registre sessões para ver o gráfico."
  />
</DsPanel>
```

`EmptyState` é o componente correspondente ao bloco de estado vazio do
catálogo; não use o nome `DsEmptyState`, que não faz parte da API pública. O
estado deve permanecer centralizado, com ícone discreto e mensagem curta.

---

## Checklist ao criar um bloco novo

1. Precisa de número + label? → `DsStatCard`
2. Precisa de vários KPIs em linha? → `DsStatCardGrid`
3. Precisa envolver gráfico/lista/form? → `DsPanel tone="soft"`
4. Precisa de tag de status no header? → `DsBadge` ou `DsChipLabel`
5. Evite `border: 1px solid` e `GD.BORDER` em novos arquivos
6. Timer/pomodoro e Arco Dourado → **não migrar** (estilo próprio)

---

## Arquivos já migrados (referência)

| Área | Componentes |
|---|---|
| Dashboard visão geral | `DsStatCardGrid` + `DsStatCard` |
| Dashboard evolução | `DsStatCardGrid` + `DsPanel` + `DsBadge` |
| Dashboard matérias | `DsPanel` + `DsStatCard` + `DsBadge` |
| Dashboard consistência | `DsPanel` + `DsStatCardGrid` |
| Dashboard horas | `DsPanel tone="soft"` + `DsStatCard` |
| Estudo adaptativo — cascas | `DsPanel` em QuestionBank, Mastery, Session, Browser, History |
| Estudo adaptativo — toolbars/modais | `DsChipButton`, `DsBadge`, `DsButton` em laterais e modais |
| Raio-X — núcleo cartório | `DsPanel`, `DsSegmentedControl`, `EmptyState`, `SectionLabel` em CartorioUI/Dashboard/Assuntos/ContestSelector |
| Raio-X — detalhe/rankings | `DsPanel` em PerformanceDetail/Summary, SubjectSidebar/Header/Ranking, TopicsRanking, ExtraSections |
| Timer / Accuracy / Errors | `DsPanel`, `DsChipButton`, `DsFilterChip`, `DsButton` em formulários, histórico e modais |
| Mural de maestria | `DsStatCard`, `DsBadge`, `DsChipButton` |
| Banco de questões | `DsChipButton`, `DsFilterChip`, `DsBadge`, `useDsColumnResize`, `DsColumnResizeHandle` |
| Sessão adaptativa | `DsPanel`, `useDsColumnResize`, `DsColumnResizeHandle` |
| Flashcards | `DsPanel tone="soft"` |
| Metas semanais | `DsChipButton`, `DsFilterChip` |

## Pendente de migração

- Fase 6+ — ver `DESIGN_SYSTEM_MIGRATION_PLAN.md` (Settings, Mobile, Cycle, etc.)
- Resíduos adaptativo: divisores de tabela em `CanonicalComponentsModal`, `AiSettingsPanel`, renderers de explicação
