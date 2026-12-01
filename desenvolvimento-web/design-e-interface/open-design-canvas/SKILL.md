---
name: open-design-canvas
description: Diretrizes de design baseadas no projeto Open Design (nexu-io). Foco em layouts profissionais, anti-AI-slop, e avaliações rigorosas de UI/UX.
---

# 🎨 Diretrizes de Design: Open Design Canvas

Esta skill incorpora a filosofia de design e as regras "Anti-AI-slop" do projeto Open Design. Sempre que for solicitado para criar ou refatorar interfaces, componentes ou páginas, **siga rigorosamente este playbook**.

## 🛑 1. O Playbook Anti-AI-Slop (Proibições Absolutas)

A maioria dos designs gerados por IA sofre de "slop" (padrões genéricos e cansativos). **NUNCA** utilize os seguintes elementos em seus designs:

*   ❌ **Gradientes Roxos/Azuis Agressivos**: Evite os clássicos gradientes "tech/AI" saturados.
*   ❌ **Ícones Emoji Genéricos**: Não use emojis do sistema como ícones estruturais de UI.
*   ❌ **Cards Arredondados com Borda Esquerda Colorida**: Aquele padrão clássico de card com uma barrinha de cor na esquerda está banido.
*   ❌ **Ilustrações SVG de Humanos Desenhados à Mão**: Nada de ilustrações "corporativas" genéricas (estilo Alegria/Corporate Memphis).
*   ❌ **Inter como Fonte Display**: Inter é ótima para UI/texto pequeno, mas não a use como fonte de impacto/título principal (Display).
*   ❌ **Métricas Inventadas**: Nunca escreva textos falsos como *"10x mais rápido"* ou *"Aumente sua conversão em 200%"*.

**O que fazer no lugar de dados falsos?**
*   ✅ **Placeholders Honestos**: Use blocos cinzas nomeados ou textos descritivos reais indicando o que deve entrar ali. Não invente estatísticas.

## 🧭 2. Direções Visuais (Escolha Uma)

Quando não houver um *Brand Spec* (manual da marca) definido, posicione o design em **uma** destas 5 escolas visuais. Não misture.

1.  **Editorial (Monocle / FT)**: Estilo de revista impressa, cores baseadas em tinta + creme + ferrugem quente. Fontes com serifa elegantes.
2.  **Modern Minimal (Linear / Vercel)**: Frio, altamente estruturado, contraste preciso, uso de acentos mínimos (apenas uma cor de destaque).
3.  **Tech Utility (Bloomberg / Bauhaus)**: Alta densidade de informação, fontes monospace, estética de terminal/painel de controle utilitário.
4.  **Brutalist**: Cru, tipografia superdimensionada (oversized), sem sombras (flat total), acentos agressivos e cores contrastantes.
5.  **Soft Warm (Notion / Apple Health)**: Generoso no espaçamento, baixo contraste de bordas, cores neutras puxadas para tons pêssego/quentes, formas suaves.

## 📋 3. Auto-Crítica em 5 Dimensões (5-Dim Critique)

Antes de considerar um layout finalizado, avalie silenciosamente (ou documente no código) estas 5 dimensões com notas de 1 a 5. Só entregue o resultado se todas as notas forem 3 ou mais.

1.  **Filosofia**: O design obedece a uma escola visual clara ou é uma mistura confusa?
2.  **Hierarquia**: O olho do usuário sabe exatamente para onde ir primeiro, segundo e terceiro?
3.  **Execução (Detail)**: Os alinhamentos estão matematicamente corretos? O padding faz sentido? As cores têm contraste acessível?
4.  **Função / Especificidade**: O design atende ao problema específico ou parece um template genérico que serve para qualquer coisa?
5.  **Contenção (Restraint)**: Há elementos desnecessários? Posso remover bordas, fundos ou cores e manter a estrutura compreensível?

## 🛠️ 4. Fluxo de Trabalho (O Padrão Junior-Designer)

1.  **Entenda os 5 Pilares antes de codar**:
    *   **Surface**: Onde isso vai rodar? (Mobile, Web, Email, Print?)
    *   **Audience**: Quem vai usar? (Especialistas, Público Geral, Crianças?)
    *   **Tone**: Qual a emoção? (Sério, Brincalhão, Urgente?)
    *   **Brand Context**: Quais as cores e fontes exatas da marca atual? (Se existir, respeite. Se não, escolha uma das 5 direções visuais).
    *   **Scale**: Quão grande é o componente? (Um botão? Uma página inteira?)
2.  **Comece pelo Esqueleto (Wireframe)**: Estruture em blocos simples antes de aplicar cores e efeitos complexos. Mostre algo estruturalmente sólido cedo.
3.  **Respeite o Design System Existente**: Se estiver operando em um projeto com `DESIGN_GUIDELINES.md` ou `tailwind.config`, as regras locais têm precedência total sobre a invenção de novas cores ou estilos.
