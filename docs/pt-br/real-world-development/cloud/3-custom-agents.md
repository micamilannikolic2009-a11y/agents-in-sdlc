---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes especializados para tarefas ou áreas específicas do seu fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções, práticas recomendadas, padrões de código e conhecimentos específicos que orientam seu trabalho.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados comparados a agent skills

Há alguma sobreposição entre agentes personalizados e [agent skills][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA sobre como realizar operações. O agente personalizado é o profissional que executa o trabalho, enquanto as skills são ferramentas disponíveis a ele.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site segundo as diretrizes de acessibilidade.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e itere para encontrar a abordagem adequada ao seu ambiente e cenário.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

Você explorará:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys quer garantir que sua plataforma de financiamento coletivo seja acessível a todas as pessoas. A equipe de design solicitou um modo de alto contraste que possa ser ativado ou desativado.

Por ser um requisito crítico de acessibilidade, você usará um agente personalizado para gerar essa funcionalidade.

## Revise o agente personalizado de acessibilidade

Um agente personalizado para acessibilidade já foi criado no repositório. Revise o arquivo para entender como ele orientará o Copilot.

1. Retorne ao codespace e abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Examine as seções seguintes:
   - Responsabilidades principais na geração de código acessível;
   - Práticas recomendadas de acessibilidade;
   - Exemplos de código HTML, CSS e JavaScript;
   - Problemas e erros comuns.

## Crie e atribua uma issue

A Central de missão é o local central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao agente de nuvem do Copilot e acompanhar os trabalhos.

1. Acesse o repositório.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Defina o **Title** como `Add high contrast mode to website`.
5. Defina a **Description** como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Selecione **Create**.
7. Atribua a issue ao Copilot e selecione **Accessibility agent** na lista de agentes personalizados.

   ![Captura de tela da atribuição no agente de nuvem, com o agente personalizado e o agente de acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

8. Selecione **Assign** e aguarde o início do trabalho em segundo plano.

## Resumo e próximos passos

Neste exercício, você criou e atribuiu uma tarefa a um agente personalizado. Em seguida, acompanhe e oriente a sessão na [Central de missão][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
