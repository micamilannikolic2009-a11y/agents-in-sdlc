---
title: "Lição 7 - Agente de QA"
description: "Crie e use um agente personalizado de QA para revisar e testar uma implementação."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Neste exercício, você usará um agente personalizado voltado a qualidade para revisar uma implementação e encontrar problemas antes da mesclagem.

## Criar o agente de QA

1. Crie um arquivo do agente em `.github/agents`.
2. Defina `name` e `description` no frontmatter.
3. Inclua responsabilidades para:
   - testar o comportamento;
   - verificar acessibilidade;
   - revisar erros e casos extremos;
   - propor correções sem ampliar o escopo.

## Executar uma revisão

Atribua ao agente o resultado de uma implementação existente e peça:

- uma lista de casos testados;
- resultados esperados e observados;
- problemas encontrados;
- uma lista curta de correções prioritárias.

> [!IMPORTANT]
> O agente de QA apoia a revisão, mas não substitui a validação humana.

## Resumo e próximos passos

Você criou um agente especializado e usou-o para validar uma alteração. Continue para o [Exercício 8 - Criar uma pull request][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
