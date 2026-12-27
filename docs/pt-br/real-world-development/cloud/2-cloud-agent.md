---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase todas as organizações lidam com dívida técnica: problemas de segurança não resolvidos, código legado ou solicitações que ficaram esperando por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele gera uma pull request em rascunho para revisão por uma pessoa desenvolvedora.

Neste exercício, você explorará:

- a personalização do ambiente usado para gerar código;
- a importância de operar com segurança;
- como delimitar claramente as tarefas;
- a atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys precisa atualizar a documentação e melhorar a página de detalhes dos jogos. Os contratados que criaram a primeira versão deixaram a documentação incompleta. A equipe quer adicionar comentários TSDoc às funções exportadas.

A equipe de design também quer mostrar jogos relacionados na página de detalhes. Ela não precisa de uma implementação finalizada; apenas de uma experiência utilizável para testes de aceitação.

## Apresente o agente de nuvem

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formally-copilot-coding-agent) executa tarefas em segundo plano. Ao atribuir uma [issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), ele cria uma pull request em rascunho, configura o ambiente e começa a trabalhar.

## Personalize o ambiente

O agente de nuvem usa o [GitHub Actions][github-actions] para preparar o ambiente. Esse ambiente é configurado em `.github/workflows/copilot-setup-steps.yml` e pode instalar dependências, navegadores e preparar o banco de dados.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up database
        run: npm run db:setup
```

## Adicione documentação

1. Acesse o repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Defina o **Title** como `Code lacks documentation`.
4. Defina a **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Selecione **Create** e atribua a issue ao Copilot.

## Adicione jogos relacionados

Crie uma segunda issue com este requisito:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

Atribua a issue ao agente de nuvem e acompanhe a pull request criada.

## Resumo e próximos passos

Você atribuiu tarefas assíncronas ao agente de nuvem e personalizou o ambiente usado por ele. Agora, [crie e use agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[github-actions]: https://docs.github.com/actions
