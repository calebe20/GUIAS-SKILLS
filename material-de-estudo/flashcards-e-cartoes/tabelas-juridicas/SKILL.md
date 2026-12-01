---
name: tabelas-juridicas
description: >
  Gera cartões de estudo jurídico no formato físico 3×5 polegadas (paisagem) em HTML print-ready para impressão e revisão de concursos públicos brasileiros. Use SEMPRE que o usuário pedir tabela, cartão, card, índex card, 3x5, resumo em tabela, ou quiser visualizar conteúdo jurídico estruturado. A IA decide o corte de conteúdo por cartão. Output obrigatório: widget HTML via visualize:show_widget com dimensões 720×432px (preview) e @media print 5in×3in.
---

# Skill: Cartões de Estudo Jurídico 3×5

## 1. DIMENSÕES OBRIGATÓRIAS

| | Preview (tela) | Impressão |
|---|---|---|
| Largura | 720px | 5 polegadas |
| Altura | 432px (FIXA) | 3 polegadas |
| Margem | ~19px | 5mm |
| Área útil tbody | ~362px altura | — |

- `@media print`: `width:5in; height:3in; page-break-after:always`
- Altura do cartão é FIXA — o conteúdo não pode ultrapassá-la

---

## 2. FONTE — REGRA ABSOLUTA

- **Família obrigatória: `Helvetica, Arial, sans-serif`** em TODO o cartão
- Título do cartão (`.title`): **mínimo 10px, bold**
- Subtítulo (`.sub`): mínimo 8px
- Cabeçalho de colunas (`thead th`): mínimo 9px, bold
- Coluna Categoria (`td.cat`): mínimo 8px, bold
- Coluna Item (`td.item`): mínimo 8px, bold
- Corpo / Descrição (`td`, `td.merged`): **mínimo 8px**
- Rodapé: 8px
- **Se não couber com fonte ≥ 8px → DIVIDIR EM MAIS CARTÕES**

---

## 3. OVERFLOW — REGRA CRÍTICA

- `table-layout: fixed` SEMPRE
- `overflow: hidden` + `word-break: break-word` em todas as células
- Texto nunca ultrapassa a borda do cartão
- Se o conteúdo não couber → dividir, nunca reduzir fonte

---

## 4. ESTRUTURA DA TABELA

### Escolha do tipo

| Situação | Estrutura |
|----------|-----------|
| Tema único (princípios, procedimento, visão geral) | 3 colunas: **Categoria · Item · Descrição** |
| Comparação entre institutos | N+1 colunas: **Aspecto · Instituto A · B · ...** |

### Larguras — tema único (3 colunas)

- Categoria: **19%**
- Item: **21%**
- Descrição: **60%**

### Mesclagem OBRIGATÓRIA — nunca célula em branco

| Situação | Solução |
|----------|---------|
| Várias linhas da mesma Categoria | `rowspan` vertical na td.cat |
| Linha sem Item específico | `colspan="2"` em Item+Descrição → `td.merged` |
| Dados iguais em todas as colunas de comparativo | `colspan` total nas colunas de dados → `td.merged` |

---

## 5. CORTE POR CARTÃO

- Altura disponível para tbody: **~362px**
- Linha simples (1 linha de texto): ~28px
- Linha com texto médio (2–3 linhas): ~38–48px
- Estimar ANTES de gerar; se não couber → dividir em Cartão A / Cartão B

---

## 6. ESTILO VISUAL COMPLETO

```css
/* === BASE === */
* { box-sizing: border-box; margin: 0; padding: 0;
    font-family: Helvetica, Arial, sans-serif; }
body { background: #d8d8d8; padding: 20px;
       display: flex; flex-direction: column; align-items: center; gap: 20px; }

/* === CARTÃO === */
.card { width: 720px; height: 432px; background: #fff;
        border: 1px solid #aaa; border-radius: 2px;
        box-shadow: 0 2px 8px rgba(0,0,0,.2);
        display: flex; flex-direction: column; overflow: hidden; }

/* === CABEÇALHO === */
.card-hdr { background: [COR DO RAMO]; height: 34px;
            padding: 5px 10px 4px;
            display: flex; justify-content: space-between; align-items: center; flex-shrink: 0; }
.title  { color: #fff; font-size: 11px; font-weight: 700; }
.sub    { color: rgba(255,255,255,.6); font-size: 8px; white-space: nowrap; margin-left: 8px; flex-shrink: 0; }

/* === TABELA === */
.card-body { flex: 1; overflow: hidden; }
table  { width: 100%; height: 100%; border-collapse: collapse; table-layout: fixed; }
thead th { background: [COR RAMO ESCURA]; color: #fff; font-size: 9px; font-weight: 700;
           padding: 3px 7px; text-align: left; height: 22px;
           border-right: 1px solid rgba(255,255,255,.2); }
thead th:last-child { border-right: none; }

/* === CÉLULAS === */
tbody td { font-size: 8px; line-height: 1.45; color: #111;
           border: 0.4px solid #cdd3da; padding: 3px 7px;
           vertical-align: top; overflow: hidden; word-break: break-word; }
td.cat    { font-size: 8px; font-weight: 700; color: #1a3550;
            background: #d6e8f7 !important;
            text-align: center; vertical-align: middle; line-height: 1.4; }
td.item   { font-size: 8px; font-weight: 700; color: #2c3e50;
            background: #eaeff6 !important; vertical-align: top; }
td.merged { font-size: 8px; line-height: 1.45;
            background: #f0f5fb !important; color: #111; }
td.warn   { background: #fff3cd !important; color: #6d4c00; }

/* Zebra apenas nas colunas de descrição */
tr:nth-child(even) td:not(.cat):not(.item):not(.merged) { background: #f5f7fa; }
tr:nth-child(odd)  td:not(.cat):not(.item):not(.merged) { background: #fff; }

/* === RODAPÉ === */
.card-foot { border-top: 0.5px solid #dde; padding: 3px 9px; height: 18px;
             display: flex; justify-content: space-between;
             background: #f4f5f7; flex-shrink: 0; }
.card-foot span { font-size: 8px; color: #888; line-height: 1; }

/* === PRINT === */
@media print {
  body { background: #fff; padding: 0; gap: 0; }
  .label { display: none; }
  .card { width: 5in; height: 3in; box-shadow: none; border: none; page-break-after: always; }
}
```

---

## 7. PALETA POR RAMO

| Ramo | Cor cabeçalho | Cor thead |
|------|--------------|-----------|
| Processual Civil | `#1a5276` | `#154360` |
| Penal / CPP | `#922b21` | `#7b241c` |
| Civil | `#1e8449` | `#196f3d` |
| Constitucional | `#784212` | `#6e2c00` |
| Administrativo | `#6c3483` | `#5b2c6f` |
| Geral / Misto | `#2c3e50` | `#1a252f` |

---

## 8. PROMPT PADRÃO PARA O USUÁRIO

Quando o usuário colar um texto de resumo, a IA deve:

1. **Analisar** o conteúdo e identificar quantos cartões são necessários
2. **Decidir** a estrutura de cada cartão (tema único ou comparativo)
3. **Calcular** se o conteúdo cabe com fonte ≥ 8px; se não, dividir
4. **Gerar** todos os cartões em sequência no mesmo widget
5. **Mesclar** automaticamente células em branco — nunca deixar célula vazia
6. **Manter** todas as frases e títulos originais do resumo, sem alterar
