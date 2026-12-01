# Dark UI — Padrões de Visual Polish (Plataforma de Estudos)

Este arquivo documenta os padrões visuais específicos da Plataforma de Estudos, que usa **Tailwind CSS + Radix UI** em tema escuro. As regras aqui complementam o guia geral de styling e devem ser aplicadas em qualquer componente da interface adaptativa.

---

## 1. Chips e Tags de Status

### Regra: SEMPRE pílula (`rounded-full`), NUNCA retângulo

```tsx
// ❌ Parece IA — boxy, com borda visible
<span className="inline-flex rounded border border-emerald-400/15 bg-emerald-400/[0.06] px-1.5 text-[9px] font-semibold">
  Adaptativo
</span>

// ✅ Refinado — pílula sem borda
<span className="inline-flex rounded-full bg-emerald-500/[0.09] px-2.5 py-0.5 text-[9px] font-semibold text-emerald-300/90">
  Adaptativo
</span>

// ✅ Variante de cobertura/alerta
<span className="inline-flex rounded-full bg-[#C15F3C]/15 px-2.5 py-0.5 text-[9px] font-semibold text-[#e8956b]">
  Cobertura: 5 subtemas
</span>
```

**Nunca adicione `border` em chips de modo/status.** O fundo translúcido + `rounded-full` já cria separação visual suficiente.

---

## 2. Indicadores de Status de Fundo (Supply, Fila, Worker)

### Regra: pílula horizontal compacta, ícone inline

```tsx
// ❌ Parece alerta genérico — h-8 roundedMd, badge quadrado ao redor do ícone
<div className="flex h-8 items-center gap-2 rounded-md border border-white/[0.07] bg-white/[0.025] px-2.5">
  <span className="inline-flex h-5 w-5 items-center justify-center rounded-md border border-emerald-400/15 text-emerald-200">
    <CheckCircle2 size={11} />
  </span>
  <span className="text-[10px] font-black text-white/80">Fila preparada</span>
  <span className="text-[10px] text-white/38">3 jobs</span>
</div>

// ✅ Refinado — pílula h-7, ícone direto com classe de cor
<div className="flex h-7 items-center gap-2 rounded-full border border-white/[0.07] bg-white/[0.025] pl-2 pr-2.5">
  <CheckCircle2 size={11} className="shrink-0 text-emerald-300/80" />
  <span className="shrink-0 text-[10px] font-bold text-white/70">Fila pronta</span>
  <span className="h-3 w-px shrink-0 bg-white/10" />
  <span className="min-w-0 flex-1 truncate text-[10px] text-white/35">3 jobs na fila</span>
</div>
```

**Padrão de separador:** use `<span className="h-3 w-px shrink-0 bg-white/10" />` em vez de `·` como texto.

---

## 3. Arredondamento Hierárquico

| Nível | Classe | Uso |
|---|---|---|
| Card principal | `rounded-2xl` | Container de lista, painel de sessão, card de destaque |
| Subcard / badge de ícone grande | `rounded-xl` | Ícone de destaque (Brain, etc.) em cards de ação global |
| Badge de ícone pequeno | `rounded-lg` | Ícones de 5x5 em listas compactas |
| Pílulas / chips | `rounded-full` | Todo chip de modo, tag de status, indicador de cobertura |
| Botões de ação | `rounded-full` | Botões "Iniciar", "Abastecer" — nunca `rounded-md` |

---

## 4. Layouts de Lista — Flex Fluido

### Regra: sem grid fixo em listas de painel

```tsx
// ❌ Grid rígido — cria scroll horizontal, parece planilha
<div className="grid min-w-[690px] grid-cols-[minmax(210px,1fr)_82px_156px_48px_78px] gap-2 px-2 py-1.5">
  ...
</div>

// ✅ Flex fluido — se adapta ao espaço disponível
<div className="flex items-center gap-2 px-3 py-2">
  <button className="h-5 w-5 shrink-0">...</button>       {/* chevron */}
  <span className="h-1.5 w-1.5 shrink-0 rounded-full" /> {/* dot de status */}
  <span className="min-w-0 flex-1 truncate text-[11px] font-semibold">{name}</span>
  <span className="shrink-0 text-[9px] text-slate-600">{count} assuntos</span>
  <div className="flex shrink-0 items-center gap-2">
    <ModeChip />
    <MasteryPct />
    <StartButton />
  </div>
</div>
```

**Regra:** `flex-1 min-w-0 truncate` no campo de nome; `shrink-0` em TUDO à direita.

---

## 5. Hierarquia Visual entre Ação Global e Itens

Quando há uma ação "geral" (ex: Motor Adaptativo, Sessão Completa) e ações por item (ex: por matéria), elas devem estar em containers separados com visual distinto.

```tsx
{/* Card de ação global — accent laranja sutil */}
<div
  className="rounded-2xl border overflow-hidden"
  style={{
    borderColor: 'rgba(193,95,60,0.18)',
    background: 'linear-gradient(135deg, rgba(193,95,60,0.07) 0%, rgba(38,38,36,0.9) 60%)'
  }}
>
  <div className="flex items-center gap-3 px-3 py-2.5">
    <span className="flex h-7 w-7 shrink-0 items-center justify-center rounded-xl border border-[#C15F3C]/25 bg-[#C15F3C]/[0.12] text-[#ba7359]">
      <Brain size={14} />
    </span>
    <span className="text-[12px] font-semibold text-slate-100">Motor Adaptativo</span>
    {/* ... chip, %, botão ... */}
  </div>
</div>

{/* Lista de itens — card neutro separado */}
<div className="rounded-2xl border overflow-hidden" style={{ borderColor: 'rgba(255,255,255,0.07)', backgroundColor: '#242422' }}>
  {items.map(item => (
    <div key={item.id} className="border-b border-white/[0.04] last:border-b-0">
      {/* row de item */}
    </div>
  ))}
</div>
```

---

## 6. Valores Numéricos com Cor Semântica

Valores de progresso/maestria/cobertura devem usar a cor do estado da entidade, nunca cinza fixo.

```tsx
// ❌ Cinza genérico — não comunica nada
<span className="text-[10px] font-bold text-slate-400">{mastery}%</span>

// ✅ Cor semântica por estado
const color = status === 'fraco' ? '#ef4444'
  : status === 'em_progresso' ? '#f59e0b'
  : status === 'dominado' ? '#10b981'
  : '#52525b'; // sem dados

<span className="text-[10px] font-bold tabular-nums" style={{ color }}>
  {mastery}%
</span>
```

**Paleta de estados:**
- `#ef4444` → fraco / com erros
- `#f59e0b` → em progresso / atenção
- `#10b981` → dominado / ok
- `#52525b` → sem dados / desconhecido

---

## 7. Botões de Ação em Listas

```tsx
// Padrão para botões "Iniciar" em listas de painel
const startButtonClass = 'inline-flex h-6 shrink-0 items-center justify-center gap-1 rounded-full border border-emerald-300/20 bg-emerald-500/[0.15] px-3 text-[10px] font-bold text-emerald-100 transition-colors hover:border-emerald-300/35 hover:bg-emerald-500/[0.25] disabled:cursor-not-allowed disabled:opacity-35';
```

**Regra:** `rounded-full`, `h-6`, `px-3`. Nunca `h-7` ou `px-4` — mantém proporcional à linha.

---

## Checklist de Visual Polish

Antes de considerar um componente de lista/painel pronto:

- [ ] Chips de modo/status usam `rounded-full`?
- [ ] Barras de status são pílula `h-7 rounded-full`, não `h-8 rounded-md`?
- [ ] Containers principais usam `rounded-2xl`?
- [ ] O layout usa `flex` fluido sem `min-w-[N]` ou `overflow-x-auto`?
- [ ] Ação global está em card separado do restante da lista?
- [ ] Valores de progresso usam cor semântica?
- [ ] Botões de ação são `rounded-full h-6`?
