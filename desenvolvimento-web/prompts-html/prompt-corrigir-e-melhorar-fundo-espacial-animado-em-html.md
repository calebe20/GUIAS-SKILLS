# Prompt para corrigir e melhorar um fundo espacial animado existente em HTML

Copie **tudo** abaixo da linha `---` e cole em qualquer IA. Depois, **substitua** o bloco `[COLE SEU HTML AQUI]` pelo seu arquivo.

---

## Prompt (copiar a partir daqui)

Você receberá um **HTML de fundo animado** (Space / cosmos) que eu já tenho. Sua tarefa é:

1. **Analisar** o que está incompleto, quebrado ou faltando
2. **Corrigir** todos os bugs
3. **Melhorar** visualmente (mais profundidade, cores, movimento, atmosfera)
4. **Entregar um único HTML autoexecutável, COMPLETO e funcional**

### Regra principal

**Não entregue versão parcial.** Se algo do meu HTML estiver faltando (estrelas, nebulosas, cadentes, gradiente, resize, etc.), **implemente do zero** mantendo ou superando a intenção original. O resultado final deve ser **melhor que o que eu enviei**, não uma versão reduzida.

### Contexto de uso

O HTML roda em:
- Navegador comum
- WebView / Capacitor (Android)
- **Iframe fullscreen** dentro de um app React

Funciona **offline**, **sem CDN**, **sem npm**, **sem arquivos externos** — tudo inline em um único `.html`.

---

### Checklist obrigatório (TODOS devem estar visíveis e funcionando)

Antes de responder, confirme que o HTML final inclui **cada item**:

| # | Componente | Requisito |
|---|------------|-----------|
| 1 | **Gradiente de fundo** | Escuro com profundidade (CSS ou canvas) — não preto chapado |
| 2 | **Estrelas em camadas** | Mínimo **4 camadas**, **milhares** no total (escala por área da tela) |
| 3 | **Twinkle** | Cada estrela pisca de forma independente |
| 4 | **Movimento / parallax** | Deriva horizontal por camada (velocidades diferentes) |
| 5 | **Nebulosas** | Mínimo **3** nebulosas coloridas (ex.: roxo, azul, rosa) com gradiente radial, rotação e drift |
| 6 | **Estrelas cadentes** | Spawn aleatório, trilha, fade out (intervalo 15–60 s) |
| 7 | **Resize** | Handler com debounce; redimensiona canvas ao mudar viewport |
| 8 | **Reduced motion** | Respeita `prefers-reduced-motion: reduce` (frame estático) |
| 9 | **Autoexecução** | Anima ao abrir, sem botão, sem interação obrigatória |
| 10 | **Performance** | Pausa em `document.hidden`; DPR máx. 2; escala estrelas em telas pequenas |

Opcional (melhoria, se couber sem quebrar performance):
- Faixa sutil da Via Láctea
- Vignette nas bordas
- Parallax de mouse/touch (`pointer-events: none` no fundo)

---

### Bugs que você DEVE corrigir se existirem no meu HTML

1. **`z-index: -1`** em `#space-bg`, canvas ou vignette → **remover** (some dentro de iframe)
2. **`canvas.getBoundingClientRect()`** para medir tamanho → trocar por `window.innerWidth` / `window.innerHeight`
3. **Nebulosas que somem** → nunca fazer `opacity = opacity * fator` a cada frame; usar `baseOpacity` fixo
4. **Canvas com tamanho 0** → garantir `Math.max(1, …)` e reinicializar estrelas/nebulosas no resize
5. **Densidade de estrelas** → tratar `'baixo' | 'medio' | 'alto'` (ou equivalente) de forma consistente
6. **Animação que não inicia** → chamar `resize()` + `requestAnimationFrame(animate)` no load

---

### Estrutura HTML obrigatória (iframe-safe)

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Space 2 — Enhanced Background</title>
  <style>
    html, body {
      width: 100%;
      height: 100%;
      margin: 0;
      overflow: hidden;
      background: #03050d;
    }
    #space-bg {
      position: fixed;
      inset: 0;
      z-index: 0;           /* NUNCA -1 */
      width: 100%;
      height: 100%;
      overflow: hidden;
      pointer-events: none;
    }
    #space-bg canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
    }
    #vignette {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="space-bg">
    <canvas id="canvas"></canvas>
    <!-- <div id="vignette"></div> opcional -->
  </div>
  <script>
    // CONFIG + lógica completa aqui
  </script>
</body>
</html>
```

---

### CONFIG editável (incluir no topo do script)

```js
const CONFIG = {
  starDensity: 'medio',           // 'baixo' | 'medio' | 'alto'
  nebulaIntensity: 0.85,          // 0.3 – 1.2
  shootingStarIntervalMin: 15000,
  shootingStarIntervalMax: 45000,
  enableMouseParallax: true,
  reducedMotion: false            // auto-detect com matchMedia se preferir
};
```

---

### Como melhorar (além de corrigir)

Partindo do meu HTML, eleve o resultado:

- Paleta mais rica (índigo profundo, violeta, azul gelo, dourado quente)
- Mais sensação de profundidade (camadas + parallax + vignette leve)
- Nebulosas com múltiplos lobos ou respiração sutil (`baseOpacity * (0.9 + 0.1 * sin(...))`)
- Estrelas cadentes com flash inicial e cauda gradiente
- Gradiente de fundo no canvas **e/ou** CSS (coerente entre si)
- Código organizado: seções `CONFIG`, `init`, `draw`, `animate`, `resize`

**Preserve** o espírito do meu HTML (cores, ritmo, estilo) — **corrija e complete** o que faltar.

---

### Formato da resposta

Entregue **apenas** o arquivo HTML completo (`<!DOCTYPE html>` … `</html>`), pronto para salvar como `.html` e abrir offline.

**Não** explique o que fez antes do código. **Não** omita partes com "…resto igual…". **Não** use placeholders. O arquivo deve rodar ao abrir.

---

### Meu HTML (baseline para melhorar)

Analise, corrija o que estiver quebrado e entregue a versão **completa e melhorada**:

```html
[COLE SEU HTML AQUI]
```
