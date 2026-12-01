---
name: plataforma-estudos-guidelines
description: "Regras OBRIGATÓRIAS da Plataforma de Estudos Pro. Leia antes de criar ou modificar qualquer componente, modal, confirmação ou UI."
risk: critical
---

# Plataforma de Estudos Pro — Diretrizes Obrigatórias do Projeto

> ⛔ Este arquivo é MANDATÓRIO. Leia na íntegra antes de qualquer alteração de código.
> As regras aqui definidas têm prioridade sobre qualquer preferência pessoal ou padrão genérico.

---

## 🚨 REGRA #0 — DESIGN SYSTEM: REUTILIZAR, NÃO REINVENTAR

**NUNCA invente botão, chip, tag, filtro, painel ou KPI com classes Tailwind soltas.**

Componentes prontos: `src/components/ui/design-system/` · import `@/ui/design-system` · doc `docs/DESIGN_SYSTEM.md` · regras em `.agent/Agents.md`.

```tsx
import {
  DsButton,
  DsChipButton,
  DsIconChip,
  DsFilterChip,
  DsChipGroup,
  DsChipLabel,
  DsSegmentedControl,
  DsStatCard,
  DsStatCardGrid,
  DsPanel,
  DsBadge,
  StudyPill,
  EmptyState,
  TabNavButton,
} from '@/ui/design-system';
```

| Precisa de… | Use |
|---|---|
| Ação toolbar | `DsChipButton` |
| Ícone só | `DsIconChip` |
| Filtro | `DsFilterChip` + `DsChipGroup` |
| Alternância | `DsSegmentedControl` |
| KPI | `DsStatCard` |
| Container | `DsPanel tone="soft"` / `"sunken"` |
| Tag | `DsChipLabel` / `StudyPill` |
| CTA | `DsButton` |

### Mobile

Em `src/components/mobile`, pills já usam `mobilePill.tsx` → `StudyPill`. **Não reescreva** botões/tags/modos que já estão corretos. Só migre cascas legadas com `DsPanel` quando necessário.

### ❌ NUNCA faça:
- Copiar `className="inline-flex h-7 rounded-full border..."` de outro arquivo
- Criar chip/botão “parecido” com Tailwind em vez de importar o DS
- Trocar controles mobile já padronizados por variantes desktop

---

## 🚨 REGRA #1 — MODAIS: USE SEMPRE `StandardModal`

**NUNCA crie um modal do zero.** O projeto possui um componente único padronizado:

```tsx
import { StandardModal, useModalStyles } from '@/components/ui/modals/StandardModal';

<StandardModal
  open={isOpen}
  onClose={handleClose}
  title="Título do Modal"
  icon={<IconName size={18} />}
  headerGradient="orange"  // ou "purple", "blue", "green"
  width={500}
>
  {/* conteúdo */}
</StandardModal>
```

Use o hook `useModalStyles()` para obter estilos padronizados de inputs, labels e botões:

```tsx
const { isDark, inputClass, labelClass, primaryButtonClass, secondaryButtonClass, infoBoxClass, errorBoxClass, successBoxClass, cardClass } = useModalStyles();
```

### ❌ NUNCA faça:
- Criar um `<div>` com `fixed inset-0` simulando um modal
- Usar `Dialog.Root` / `Dialog.Content` do Radix diretamente sem ser via `StandardModal`
- Criar modais com estilos customizados hardcoded
- Usar `Modal` ou `Drawer` do Ant Design

---

## 🚨 REGRA #2 — UI: USE SEMPRE RADIX UI

O projeto foi **100% migrado para Radix UI**. Ant Design está proibido.

### Imports corretos:
```tsx
// Toasts / feedback
import { useToast } from '@/components/ui/radix';
const toast = useToast();
toast.success('Mensagem');
toast.error('Erro');
toast.info('Info');

// Modais → StandardModal (ver Regra #1)
// Confirmações → StandardPopconfirm (ver Regra #3)
```

### ❌ NUNCA importe:
- `import { message } from 'antd'`
- `import { Modal } from 'antd'`
- `import { notification } from 'antd'`
- `import { App } from 'antd'`
- `const { message } = App.useApp()`

---

## 🚨 REGRA #3 — CONFIRMAÇÕES: USE SEMPRE `StandardPopconfirm`

**NUNCA use `window.confirm()`, `confirm()`, ou qualquer modal de confirmação nativo do browser.**

```tsx
import { StandardPopconfirm } from '@/components/ui/modals/StandardPopconfirm';

<StandardPopconfirm
  title="Excluir Item"
  description="Tem certeza que deseja excluir este item?"
  onConfirm={handleDelete}
>
  <button className="p-1 text-red-500 hover:bg-red-50 dark:hover:bg-red-900/30 rounded">
    <Trash2 size={14} />
  </button>
</StandardPopconfirm>
```

### ❌ NUNCA use:
- `window.confirm(...)` — bloqueante, visualmente inconsistente
- `confirm(...)` — mesmo que acima
- `modal.confirm()` do Ant Design
- `Modal.confirm()` do Ant Design
- `Popconfirm` do Ant Design sem o wrapper `StandardPopconfirm`
- Qualquer outro componente de confirmação customizado

---

## 🎨 PALETA DE CORES DO PROJETO

| Token       | Valor       | Uso                          |
|-------------|-------------|------------------------------|
| `primary`   | `#C15F3C`   | Botões de ação primária      |
| `accent`    | `#ba7359`   | Destaques / terracota suave  |
| `bg`        | `#2c2c2c`   | Fundo principal dos painéis  |
| `panel`     | `#363636`   | Fundo de cards/headers       |
| `textMain`  | `#e4e4e7`   | Texto principal              |
| `textMuted` | `#a1a1aa`   | Texto secundário / rótulos   |
| `border`    | `rgba(255,255,255,0.10)` | Bordas sutis |

---

## 📐 DESIGN MINIMALISTA (OBRIGATÓRIO)

### Tamanho de texto:
- Use `text-xs`, `text-[10px]`, `text-[11px]` na UI
- Títulos de seção: `text-xs uppercase font-bold`

### Padding e Espaçamento:
- ✅ **OBRIGATÓRIO:** Use o MÍNIMO de padding/espaçamento possível para maximizar o espaço útil da tela e deixar a interface enxuta.
- ❌ **PROIBIDO:** Não fique adicionando espaçamentos desnecessários. Evite margens e paddings excessivos (ex: `p-6`, `p-8`, `gap-8`).
- Máximo `p-2`, `px-3`, `py-1.5` para blocos (ou menos).
- Máximo `p-1` para botões de ícone.

### Textos e Explicações na UI:
- ❌ **PROIBIDO:** Nunca crie blocos de textos desnecessários com o intuito de "explicar" ou "ensinar" o funcionamento de algo no site (ex: descrições longas abaixo de um gráfico). A interface deve ser limpa e profissional.
- ✅ **REGRA:** Se uma explicação for estritamente necessária, utilize um **Tooltip** (balão flutuante que aparece ao passar o mouse) ou um ícone `Info` ao lado do título. O layout nunca deve ser empurrado por textos de ajuda.

### Botões:
- ✅ **Padrão de Botões Principais (Top Actions/Header)**: OBRIGATÓRIO usar `rounded-[20px] py-[4px] px-[12px] text-[11px] font-bold shadow-sm` com ícone de `size={14}`. Ex: `Registrar Atividade`, `Nova Matéria`, `Limpar`.
- ❌ `width: 100%` → PROIBIDO
- ❌ `flex: 1` em botão → PROIBIDO
- ❌ `padding` maior que `6px 16px` → PROIBIDO
- ❌ `fontSize` maior que `13px` → PROIBIDO
- ✅ Use `inline-flex` ou `alignSelf: flex-start`

### Blocos de Listagem (Matérias, Edital, Histórico):
- ✅ **Padrão de Container**: Use `<div className="rounded-2xl overflow-hidden border border-white/[0.07]">` para containers de lista.
- ✅ **Espaçamento de Linha**: Rows de lista usam `px-3 py-2`, não grids fixos com `min-w-[N]`.
- ✅ **Nome flexível**: Sempre `min-w-0 flex-1 truncate` no nome; elementos à direita com `shrink-0`.

### Tabelas e Grades Compactas:
- ❌ **PROIBIDO:** Não use `overflow-x-auto` como primeira solução para listas/tabelas de painel. A UI deve compactar, truncar ou ocultar detalhes secundários antes de criar scroll horizontal.
- ✅ **REGRA:** Crie uma linha de cabeçalho para identificar colunas e mantenha as células apenas com valores curtos. Ex: cabeçalho `Apr.` + célula `7/10`, não `7/10 aprendidos` em toda linha.
- ❌ **PROIBIDO:** Não repita prefixos como `Banco:`, `Total:` ou `Aprendidos:` dentro de cada célula. O rótulo pertence ao cabeçalho; a explicação completa vai em `title`/tooltip quando necessário.
- ✅ **REGRA:** Use `min-w-0`, `max-w-full`, `overflow-hidden`, `truncate`, `gap` mínimo e colunas `minmax(0, ...)` para a largura se adaptar sem barra horizontal.

### Visual Polish — Evitar Aspecto Genérico:

> Interfaces com estilos "padrão de IA" têm vícios reconhecíveis. Corrija-os aplicando as regras abaixo.

**Chips e Tags:**
- ❌ PROIBIDO: inventar chip com Tailwind (`rounded border px-1.5`, `rounded-full bg-...` solto)
- ✅ OBRIGATÓRIO: `DsChipButton`, `DsFilterChip`, `DsChipLabel`, `StudyPill` — ver Regra #0 e `docs/DESIGN_SYSTEM.md`
- Só adicione componente novo em `design-system/` se não existir equivalente

**Barras de status/indicadores:**
- ❌ PROIBIDO: `h-8 rounded-md` com ícone dentro de badge quadrado `rounded-md`
- ✅ OBRIGATÓRIO: `h-7 rounded-full` com ícone inline (sem wrapper), separador `w-px h-3`

**Arredondamento de containers:**
- `rounded-2xl` → card principal / painel de lista
- `rounded-xl` → badge de ícone destaque, subcard
- `rounded-full` → todos os chips, tags, pílulas de status
- ❌ PROIBIDO usar `rounded-lg` ou `rounded-md` em chips

**Hierarquia de ações:**
- Ação global (ex: Motor Adaptativo) → card separado com gradiente accent `rgba(193,95,60,0.07)`
- Ações por item → lista neutra no card padrão abaixo
- Nunca misture ação global e itens individuais no mesmo container

**Layouts de lista:**
- ❌ PROIBIDO: `overflow-x-auto` com grid `min-w-[Npx] grid-cols-[...]`
- ✅ OBRIGATÓRIO: `flex items-center gap-2` com `flex-1 truncate` no nome e `shrink-0` nas ações

**Valores numéricos com semântica:**
- ❌ PROIBIDO: porcentagem/score sempre `text-slate-400`
- ✅ OBRIGATÓRIO: use a cor do estado — `#ef4444` fraco · `#f59e0b` em progresso · `#10b981` dominado · `#52525b` sem dados

### Scrollbars:
- ✅ **REGRA:** Use somente o scrollbar global de `src/styles/globals.css`, que já é slim, moderno e adaptável ao modo claro/escuro.
- ❌ **PROIBIDO:** Não crie outro tipo de scroll/scrollbar em componentes, páginas, modais ou CSS local. Não adicione regras próprias de `::-webkit-scrollbar`, `scrollbar-color`, `scrollbar-width` ou novas classes de scrollbar.
- ✅ **REGRA:** Classes existentes como `adaptive-slim-scrollbar`, `custom-scrollbar` e `wq-custom-scroll` devem apenas herdar o padrão global; não podem redefinir cor, largura ou formato.
- ⚠️ **EXCEÇÃO:** Esconder completamente o scrollbar só quando a experiência exigir isso claramente, como navegação lateral fixa ou carrossel controlado, e sem prejudicar acessibilidade.

### Emojis:
- ❌ NUNCA use emojis Unicode na UI (ex: `⚠️`, `✅`, `📖`)
- ✅ Use sempre ícones do Lucide React: `<AlertTriangle />`, `<CheckCircle2 />`, `<BookOpen />`

### Dark Mode:
- Sempre use classes Tailwind com `dark:` prefix
- Ex: `bg-white dark:bg-gray-900 text-gray-900 dark:text-white`
- Hovers: `hover:bg-slate-100 dark:hover:bg-slate-800`
- ❌ **PROIBIDO:** NUNCA crie dropdowns, popovers, selects ou menus brancos/claros no modo noturno (ex: não esqueça de tratar o `dark:bg-...`). Eles DEVEM ter fundo escuro (ex: `dark:bg-zinc-800` ou `dark:bg-[#2c2c2c]`), pois a fonte clara do modo noturno fica ilegível em fundos brancos.
- ✅ **REGRA PARA SELECTS NATIVOS (<select>):** Ao criar selects nativos da web, sempre estilize a tag `<option>` explicitamente para herdar a cor no dark mode. No Windows e Chrome, o dropdown fica branco e quebra a UI se não tiver isso definido. 
  - **Padrão OBRIGATÓRIO para `<select>` / `<option>`:**
    ```tsx
    <select className="bg-black/[0.04] dark:bg-slate-900 text-slate-900 dark:text-[#F5F5DC] appearance-none ...">
      <option value="..." className="bg-white dark:bg-slate-900 text-slate-900 dark:text-[#F5F5DC]">
        Opção 1
      </option>
    </select>
    ```

---

## 📁 ORGANIZAÇÃO DE CÓDIGO

1. Um componente por arquivo
2. Imports organizados: React → Context/Hooks → Services → Types → Componentes locais → Libs externas
3. Remova sempre: imports não utilizados, console.logs desnecessários, código comentado obsoleto
4. Comente o código em **português**
5. Componentes com mais de 250 linhas devem ser divididos
6. Páginas com mais de 500 linhas devem usar tabs/estados

---

## ✅ CHECKLIST OBRIGATÓRIO ANTES DE FINALIZAR

- [ ] Usou `@/ui/design-system` (não reinventou botão/chip/painel)?
- [ ] No mobile, preservou pills/botões/tags já corretos?
- [ ] Usou `StandardModal` para qualquer modal novo ou editado?
- [ ] Usou `StandardPopconfirm` para qualquer confirmação?
- [ ] Usou `useToast` do Radix UI para feedback ao usuário?
- [ ] Removeu imports não utilizados?
- [ ] Testou dark mode?
- [ ] Usou padding/spacing mínimo?
- [ ] Substituiu emojis por ícones Lucide?
- [ ] Rodou `npm run build` para confirmar ausência de erros?

---

## 📎 Referência Completa

- Design system: `docs/DESIGN_SYSTEM.md`
- Diretrizes do agente: `.agent/Agents.md`
- Mobile: `docs/DESIGN_MOBILE.md`
