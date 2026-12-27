---
title: "Lição 4 - Instruções personalizadas"
description: "Use arquivos de instruções para orientar o Copilot CLI com os padrões do repositório."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Nesta lição, você adicionará contexto persistente ao projeto por meio de arquivos de instruções.

## Examine as instruções existentes

1. Abra `.github/copilot-instructions.md`.
2. Examine a descrição do projeto, os padrões de código e os scripts.
3. Abra `.github/instructions` e leia os arquivos aplicáveis ao código que será alterado.

## Adicione uma instrução

Crie ou atualize o arquivo de instruções adequado para incluir uma regra clara e verificável. Por exemplo:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
```

Mantenha o frontmatter e os nomes de arquivos existentes intactos.

> [!NOTE]
> As instruções do repositório orientam todas as solicitações; os arquivos com `applyTo` têm escopo específico por tipo de arquivo.

## Valide o resultado

Solicite ao Copilot CLI uma alteração pequena e verifique se a nova instrução influencia o diff. Revise o resultado e execute os testes necessários.

## Resumo e próximos passos

Você aprendeu a fornecer contexto persistente ao Copilot CLI. Continue para o [Exercício 5 - Agent skills][next-lesson].

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
