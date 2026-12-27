---
title: "Exercício 1 - Instruções personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O contexto é essencial ao usar IA generativa. Os arquivos de instruções permitem fornecer ao Copilot informações sobre seu projeto, suas preferências e suas convenções.

Neste exercício, você irá:

- explorar instruções personalizadas do repositório;
- adicionar e aplicar uma regra específica do projeto;
- revisar o efeito das instruções em uma solicitação ao Copilot.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md` aplica orientações gerais a todo o repositório;
- `.github/instructions/*.instructions.md` aplica orientações específicas por caminho ou tipo de arquivo.

> [!NOTE]
> Os arquivos de instruções ajudam o Copilot a entender não apenas o que você deseja, mas como deve realizar o trabalho.

## Explore o projeto

1. Abra `.github/copilot-instructions.md`.
2. Leia a descrição do projeto e as seções de padrões de código.
3. Abra `.github/instructions` e examine os arquivos disponíveis para o Astro, a camada Drizzle, testes e interface.
4. Observe como o campo `applyTo` limita as instruções a determinados caminhos.

## Adicione instruções específicas

No Copilot Chat, peça ao Copilot que revise o padrão atual e adicione uma nova regra ao arquivo apropriado. Preserve a estrutura e o frontmatter existentes.

> [!TIP]
> Use instruções positivas e exemplos concretos. Evite exigências vagas que o Copilot não consiga verificar.

## Revise o resultado

Compare o diff criado pelo Copilot, valide a linguagem e confirme que nenhuma configuração foi alterada indevidamente.

## Resumo e próximos passos

Você aprendeu a fornecer contexto persistente ao GitHub Copilot por meio de arquivos de instruções.

Continue para o [Exercício 2 - Modo agente][next-lesson].

[next-lesson]: ../2-agent-mode/
