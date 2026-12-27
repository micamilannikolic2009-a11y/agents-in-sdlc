---
title: "Lição 3 - Modos agente: Plan e Autopilot"
description: "Use os modos Plan e Autopilot do Copilot CLI para planejar e implementar uma funcionalidade maior."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você aplicará os modos Plan e Autopilot do Copilot CLI a uma issue maior do backlog.

## Cenário

A equipe quer filtrar os jogos por categoria na página inicial. Você usará o modo Plan para explorar a implementação e o modo Autopilot para executar as etapas revisadas.

## Planeje a implementação

1. Inicie o Copilot CLI em uma nova branch.
2. Escolha o modo Plan.
3. Informe ao agente a issue e peça um plano que inclua:
   - arquivos afetados;
   - alterações na interface;
   - alterações de dados;
   - testes necessários.

Revise o plano e peça ajustes antes que o agente altere arquivos.

> [!IMPORTANT]
> Uma boa especificação reduz alterações desnecessárias e ajuda o agente a permanecer dentro do escopo.

## Execute no modo Autopilot

Depois de aprovar o plano, alterne para o modo Autopilot e permita que o agente implemente as etapas. Monitore o progresso e revise as mudanças antes da mesclagem.

## Resumo e próximos passos

Você separou planejamento e execução, revisou o plano e confirmou o resultado no projeto. Continue para o [Exercício 4 - Instruções personalizadas][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
