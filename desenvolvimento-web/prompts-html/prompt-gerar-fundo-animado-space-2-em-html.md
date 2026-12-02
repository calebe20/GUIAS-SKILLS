# Prompt para gerar um fundo animado Space 2 em HTML autoexecutável

Copie e cole este prompt para gerar novos fundos de teste.

---

Quero que você **melhore e eleve** um fundo animado de espaço profundo ("Space 2") usado em um app de estudos. O resultado deve ser **um único arquivo HTML autoexecutável**, que funcione em **qualquer executor/visualizador de HTML** (navegador, WebView, **iframe** em app React/Capacitor, visualizadores offline) **sem dependências externas** (sem CDN, sem npm, sem imports de arquivos externos).

### Referência obrigatória (baseline)

Use como referência este efeito base (port do componente React `SpaceBackground2.tsx`):

- Fundo escuro com gradiente sutil (não preto chapado)
- **~6600 estrelas** em **4+ camadas** (distantes azul-claras, médias brancas, próximas douradas, brilhantes azuis)
- Movimento horizontal lento (parallax por camada)
- **Twinkle** (piscar) por estrela
- **3+ nebulosas** coloridas (roxo, azul, rosa) com gradiente radial, rotação e drift
- **Estrelas cadentes** esporádicas (intervalo 15–60 s)
- Opcional: faixa da Via Láctea, vignette, parallax de mouse
- Canvas 2D + JavaScript vanilla, `requestAnimationFrame`
- Respeitar `prefers-reduced-motion: reduce` (frame estático)

### OBRIGATÓRIO — compatibilidade com iframe no app

O HTML será carregado dentro de um **iframe fullscreen** no app. Siga estas regras:

1. **NUNCA use `z-index: -1`** no `#space-bg`, canvas ou vignette — dentro do iframe o canvas fica **invisível** atrás do background do `body`.
2. Use esta estrutura mínima:

```html
<div id="space-bg">
  <canvas id="canvas"></canvas>
  <!-- vignette opcional -->
  <div id="vignette"></div>
</div>
```

3. CSS mínimo seguro para iframe:

```css
html, body { width: 100%; height: 100%; margin: 0; overflow: hidden; background: #000; }
#space-bg { position: fixed; inset: 0; z-index: 0; width: 100%; height: 100%; pointer-events: none; }
#space-bg canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; }
#vignette { position: fixed; inset: 0; z-index: 1; pointer-events: none; }
```

4. **Redimensionamento:** use sempre `window.innerWidth` e `window.innerHeight` — **não** use `canvas.getBoundingClientRect()` (pode retornar 0 no iframe e gerar zero estrelas).
5. **Nebulosas:** guarde `baseOpacity` e anime com `baseOpacity * fator` — **nunca** multiplique `opacity` por ela mesma a cada frame (decai até sumir).

### Componentes que DEVEM aparecer (checklist)

Marque mentalmente antes de entregar — **todos obrigatórios**:

- [ ] Gradiente de fundo (CSS ou canvas)
- [ ] Camadas de estrelas (mínimo 4, milhares no total)
- [ ] Twinkle nas estrelas
- [ ] Parallax / movimento horizontal
- [ ] 3 nebulosas coloridas visíveis
- [ ] Estrelas cadentes (spawn + animação + fade)
- [ ] Resize handler com debounce
- [ ] `prefers-reduced-motion` respeitado
- [ ] Autoexecutável ao abrir (sem botão, sem interação)

### Config no topo do script

Inclua objeto `CONFIG` editável:

```js
const CONFIG = {
  starDensity: 'medio',      // 'baixo' | 'medio' | 'alto'
  nebulaIntensity: 0.8,      // 0.3 – 1.2
  shootingStarIntervalMin: 15000,
  shootingStarIntervalMax: 45000,
  enableMouseParallax: true,
  reducedMotion: false       // ou auto-detect via matchMedia
};
```

### Performance

- Cap estrelas em telas pequenas (escala por área)
- `devicePixelRatio` máximo 2
- Pausar animação em `document.hidden`
- Sem bibliotecas externas

### Entrega

Um único `.html` completo (`<!DOCTYPE html>` … `</html>`), pronto para salvar em `public/background-previews/` e testar offline.

**Melhore** o baseline: mais profundidade, cores mais ricas, Via Láctea opcional, vignette sutil — mas **mantenha todos os componentes visíveis e funcionando no iframe**.
