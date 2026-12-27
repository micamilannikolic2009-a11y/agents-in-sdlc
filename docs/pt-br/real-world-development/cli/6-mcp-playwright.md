---
title: "Lição 6 - MCP e Playwright"
description: "Use o Playwright por meio do MCP para testar a interface da Tailspin Toys com o Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Neste exercício, você configurará ou usará o servidor Playwright MCP para permitir que o Copilot CLI interaja com a aplicação no navegador.

## Cenário

A Tailspin Toys precisa de validação visual e funcional de uma alteração da interface. Em vez de testar somente por meio de unidades, você usará o MCP para navegar pela página e verificar o comportamento.

## Configure o servidor MCP

1. Verifique a configuração MCP disponível no workshop.
2. Confirme que o servidor Playwright aparece entre as ferramentas disponíveis.
3. Inicie a aplicação ou deixe o servidor pronto para o agente.

> [!WARNING]
> Revise antes as ferramentas que o agente poderá chamar. Aprove somente as ações necessárias ao teste.

## Execute um teste no navegador

Peça ao Copilot CLI que:

- abra a página desejada;
- execute as interações necessárias;
- capture os estados relevantes;
- identifique erros no navegador;
- proponha ou aplique correções verificáveis.

## Revise o resultado

Confirme que os testes reproduzem o comportamento real da interface e que o agente não alterou o fluxo da aplicação fora do escopo.

## Resumo e próximos passos

Você usou o MCP e o Playwright para validar uma funcionalidade no navegador. Continue para o [Exercício 7 - Agente de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
