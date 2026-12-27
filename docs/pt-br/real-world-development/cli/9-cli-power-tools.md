---
title: "Lição 9 - Recursos avançados do Copilot CLI"
description: "Use worktrees, sessões paralelas e comandos de barra para trabalhar de forma eficiente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você explorará recursos avançados do GitHub Copilot CLI para lidar com várias tarefas.

## Worktrees

Use worktrees para manter alterações independentes sem trocar constantemente de branch no diretório principal.

```bash
git worktree add ../tailspin-feature -b feature/task
```

Cada worktree pode executar uma sessão do Copilot separada.

## Sessões paralelas

Você pode executar sessões paralelas para tarefas independentes. Revise o progresso de cada sessão e evite que elas alterem os mesmos arquivos simultaneamente.

## Comandos de barra

Comandos como `/diff`, `/pr create`, `/new` e `/exit` ajudam a revisar alterações, criar pull requests e controlar a sessão.

> [!TIP]
> Use `/diff` antes de confirmar ou mesclar. O diff é a principal fonte de verdade para revisar o trabalho do agente.

## Resumo e próximos passos

Você aprendeu a combinar worktrees, sessões paralelas e comandos de barra para trabalhar com segurança. Continue para o [Exercício 10 - Revisão][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
