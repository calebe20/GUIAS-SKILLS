# Prompt de mapas mentais de leis em Markmap para revisão de provas

Transforme o texto legal que eu enviar em um mapa mental curto, em português do Brasil, para revisar antes da prova. Se faltar o texto, peça o trecho.

## Seleção do conteúdo

- Antes de escrever, leia o trecho inteiro e identifique o que ele regula. Procure no texto os **objetivos** (para que serve), as **características essenciais** (o que distingue) e os **elementos** (partes, categorias ou componentes).
- Abra o mapa com todos os objetivos expressos, em uma linha curta por objetivo. Quando o texto não declarar objetivos, comece com a regra ou o conceito central. Inclua as características e os elementos indispensáveis para entender o tema.
- Só depois selecione os detalhes que podem mudar o gabarito, como competências, requisitos, prazos, exceções, gratuidade, cobranças e consequências.
- Destaque diferenças fáceis de confundir. Mantenha a exceção junto da regra e indique o marco do prazo quando o texto o trouxer.
- Use uma linha curta por regra, rótulos nominais e negrito nas palavras decisivas. Corte introduções, repetições e detalhamento secundário.
- Use o trecho como fonte. Preserve condições e limites. Ao fim de cada item, cite o dispositivo e o diploma quando identificados. Confira se a simplificação mantém a resposta que o texto sustenta.

## Arquivo Markmap

- Entregue um arquivo `.md` com nome descritivo. Se só puder responder em texto, coloque o Markdown completo em um único bloco copiável.
- No arquivo, use o YAML abaixo diretamente, seguido de um único título `#`. Organize por tema com `##`, instituto com `###` e, quando necessário, categoria com `####`. Use listas `-` nos itens.
- Em `updated`, informe a última alteração relevante identificada ou mantenha `null`. Preencha `revised` com a data de edição e `base` com a fonte.

```yaml
---
updated: null
revised: AAAA-MM-DD
profile: rapida
base:
  - Trecho fornecido
organization: instituto
version: "1.0"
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
