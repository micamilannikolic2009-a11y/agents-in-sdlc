---
title: "Exercício 3 - Model Context Protocol"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Neste exercício, você configurará servidores MCP para fornecer ao GitHub Copilot ferramentas e contexto externos.

## O que é MCP?

O Model Context Protocol (MCP) é um padrão que permite conectar o Copilot a ferramentas e fontes de dados. Um servidor MCP pode fornecer operações específicas, como consultar um navegador, buscar documentação ou acessar sistemas internos.

## Configure um servidor MCP

1. Abra as configurações do VS Code.
2. Adicione a configuração do servidor MCP necessária para o workshop.
3. Confirme que o servidor inicia sem erros.
4. Liste as ferramentas disponíveis para o Copilot.

> [!WARNING]
> Revise as permissões antes de permitir que o Copilot use ferramentas externas. Aprove somente operações necessárias para a tarefa.

## Use o servidor MCP

Peça ao Copilot para executar uma tarefa que use uma ferramenta MCP, revisando antes as chamadas e os resultados. Confirme que os dados obtidos são usados corretamente e que nenhuma ação externa inesperada ocorre.

## Resumo e próximos passos

Você configurou e usou um servidor MCP no VS Code. Continue para o [Exercício 4 - Agentes personalizados][next-lesson].

[next-lesson]: ../4-custom-agents/
