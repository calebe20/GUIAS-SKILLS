# Regras de trabalho neste repositório

## Desenvolvimento guiado por especificação

- Para qualquer funcionalidade nova, alteração de comportamento, mudança de dados, integração externa ou refatoração de impacto, localize uma especificação aplicável em `specs/` ou crie uma nova a partir de `specs/TEMPLATE.md` antes de implementar.
- A especificação é o contrato da entrega: não implemente requisitos que não estejam nela. Se o pedido do usuário divergir da spec ou trouxer ambiguidade material, peça esclarecimento ou atualize a spec antes de codar.
- Mudanças pequenas, isoladas e sem alteração de comportamento (por exemplo, correção de typo, formatação ou ajuste mecânico) podem dispensar uma spec; declare essa exceção no resumo final.
- Antes de editar código, confirme na spec: objetivo, escopo, critérios de aceite, plano técnico e validação. Mantenha esses itens atualizados quando o trabalho revelar uma decisão relevante.
- Ao concluir, marque na spec os critérios de aceite atendidos, registre os comandos de validação executados e seus resultados, e reporte requisitos pendentes ou não validados.
- Use nomes sequenciais e descritivos: `specs/0001-nome-da-entrega.md`. Não reutilize nem sobrescreva a spec de outra entrega.

## Testes de regressão e desempenho

- Para cada funcionalidade desenvolvida ou corrigida, identifique e execute testes que verifiquem o comportamento efetivamente alterado. Reutilize um teste existente somente se cobrir o cenário; caso contrário, crie ou amplie um teste. Em correções relevantes, reproduza também o defeito. Registre comandos e resultados na spec; quando não for viável automatizar, registre o motivo e a validação alternativa ou pendente.
- Em cada funcionalidade desenvolvida ou corrigida, avalie o desempenho da própria operação alterada. Execute uma medição representativa existente ou crie uma específica para o fluxo, com dados e tamanhos adequados. Meça antes e depois em condições comparáveis quando possível e registre comando, tempos, ambiente e limitações na spec. Se não houver uma medição significativa ou viável, explique o motivo e registre eventual validação pendente.
- Testes com serviços simulados medem processamento local e chamadas simuladas; não os apresente como medição da latência real do Firestore, da rede ou da experiência no navegador. Para operações críticas, registre também a necessidade de medição real quando não puder executá-la.
- Utilize as orientações de `docs/testes-regressao-desempenho.md`; os benchmarks existentes são exemplos e só cobrem as operações que medem. Limites de tempo devem ser justificados e não dispensam verificações de correção.

## Publicação no Git

- Quando o usuário pedir para enviar **todas** as alterações, use obrigatoriamente `npm run publish:checked -- "mensagem do commit"`.
- Não use `git push` diretamente nesse caso e não faça seleção parcial de arquivos sem autorização explícita.
- Antes do envio, revise a lista completa produzida por `git status --short` e pelo resumo do diff preparado.
- Nunca contorne as verificações de arquivos sensíveis, build ou diretório limpo sem autorização explícita do usuário.
- Depois do envio, confirme ao usuário: branch, commit, resultado das verificações, diretório limpo e igualdade entre o hash local e o remoto.
- Se restar qualquer arquivo modificado ou não rastreado, considere o envio incompleto e não declare sucesso.

## Build Android

- Gere APKs exclusivamente com `npm run build:android`; não execute `assembleDebug` isoladamente.
- Esse comando limpa os artefatos do Gradle e valida o layout do APK para impedir que bytes de assets removidos permaneçam no arquivo final.
- Se a validação acusar lacunas internas, não entregue o APK; corrija o processo de build e gere-o novamente.
- As artes em `public/medals`, `public/adaptive-achievements` e `public/weekly-achievements` são exclusivas do site: nunca as apague para reduzir o APK. O `build:android` as remove apenas do `dist` temporário e a validação falha se alguma entrar no APK.
