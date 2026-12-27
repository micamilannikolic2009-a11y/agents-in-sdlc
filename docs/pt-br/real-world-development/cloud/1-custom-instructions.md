---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica — ou o Copilot precisa conhecer informações de contexto — esse contexto deve estar acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot entenda não apenas **o que** você deseja, mas **como** deseja que seja feito.

Neste exercício, você irá:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão global ao `.github/copilot-instructions.md`.

> [!NOTE]
> Diferente dos workshops de VS Code e CLI, você não executará aqui um prompt de antes/depois — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o efeito é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções neste workshop ao revisar as pull requests produzidas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como em qualquer equipe de desenvolvimento, a Tailspin Toys possui um conjunto de diretrizes e requisitos para práticas de desenvolvimento, incluindo:

- A camada de dados deve sempre ter testes unitários.
- A interface deve usar modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código por meio de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo a finalidade dele.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações necessárias para seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Você pode especificar convenções de código, bibliotecas e tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`: um único arquivo de instruções enviado ao Copilot em todas as solicitações do repositório;
- `.github/instructions/*.instructions.md`: arquivos criados para tarefas ou tipos de arquivo específicos.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados na geração de código pelo Copilot Chat, mas não em preenchimentos de código ou sugestões de próxima edição.
>
> O Copilot Chat, o GitHub Copilot CLI e o agente de nuvem do Copilot usam os arquivos do repositório e os arquivos `*.instructions.md` ao gerar código.

## Explore os arquivos de instruções personalizados do projeto

Reserve um momento para ler os arquivos de instruções enviados pelo repositório: há um `.github/copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para diversas tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a descrição breve do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e examine os arquivos disponíveis para o Astro, a camada de dados Drizzle, testes e outros conteúdos.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início, que determina quais arquivos correspondem às instruções.
5. Leia as instruções específicas para criar testes unitários deste projeto.
6. Abra `.github/instructions/drizzle.instructions.md` e observe como ele aponta para outros arquivos de instruções e para arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicione um novo padrão ao repositório

O próximo passo é a única edição deste exercício: adicione uma regra global que exige documentação no código por meio de comentários TSDoc e um cabeçalho no início de cada arquivo. O agente de nuvem usará essa regra ao trabalhar nas issues atribuídas a ele posteriormente neste workshop.

1. No terminal do codespace, crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabra `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements**, próxima à linha 27.
4. Adicione imediatamente abaixo dos padrões existentes estas linhas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve `copilot-instructions.md`.

## Confirme, envie e mescle a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch definida pela issue. Ao atribuir uma issue ao Copilot no próximo exercício, ele criará uma branch a partir de `main`, portanto suas alterações devem chegar a `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra uma pull request de `custom-instructions-cloud` para `main` no github.com e mescle-a.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um novo padrão global ao `.github/copilot-instructions.md`.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de instruções personalizadas e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
*** Add File: docs/pt-br/real-world-development/cloud/2-cloud-agent.md
---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase todas as organizações enfrentam alguma dívida técnica. Ela pode aparecer como problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que aguardam implementação. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de maneira autônoma. Ao concluir o trabalho, ele gera uma pull request em rascunho pronta para revisão por uma pessoa desenvolvedora.

Neste exercício, você explorará:

- a personalização do ambiente usado para gerar código;
- a importância de operações realizadas com segurança;
- como delimitar claramente as tarefas;
- a atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys tem algumas dívidas técnicas que deseja resolver. Os contratados que criaram a primeira versão do site deixaram a documentação em condições insuficientes — ela está praticamente ausente. Como primeiro passo, a equipe quer adicionar comentários TSDoc a todas as funções exportadas da aplicação.

A equipe de design também quer melhorar a descoberta de jogos. Eles desejam que a página de detalhes de cada jogo mostre títulos relacionados da mesma categoria. Ainda não precisam de uma implementação finalizada: basta um protótipo utilizável para testes de aceitação da experiência.

## Apresentação do agente de nuvem

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formally-copilot-coding-agent) pode executar tarefas em segundo plano, como faria uma pessoa desenvolvedora. Depois que uma [issue é atribuída ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), ele cria uma pull request em rascunho, configura o ambiente e começa a trabalhar. Você pode acompanhar a sessão enquanto ela está em andamento ou depois que termina.

## Configuração do ambiente

O agente de nuvem usa o [GitHub Actions][github-actions] para seu ambiente. Você pode personalizar esse ambiente com um workflow especial definido em `.github/workflows/copilot-setup-steps.yml`. O workflow prepara as ferramentas necessárias antes de o agente começar.

O laboratório já fornece o seguinte ambiente configurado:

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

1. Acesse o repositório no github.com em uma nova guia.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Defina o **Title** como `Code lacks documentation`.
5. Defina a **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create** e atribua a issue ao Copilot.

## Adicione uma seção de jogos relacionados

Crie uma segunda issue para ajudar as pessoas a descobrir mais jogos na página de detalhes:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

Atribua também esta issue ao agente de nuvem. Ele trabalhará em segundo plano enquanto você realiza outras tarefas.

## Resumo e próximos passos

Você explorou o agente de nuvem do Copilot e atribuiu tarefas assíncronas a ele. Em seguida, [criará e usará agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[github-actions]: https://docs.github.com/actions
