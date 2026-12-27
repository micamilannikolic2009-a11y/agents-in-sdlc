---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que executasse três tarefas separadas. Embora o agente tenha sido projetado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua sendo importante.

O GitHub oferece várias ferramentas para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page]. A partir dessa Central de missão, você pode ver todas as tarefas de agentes com pull requests abertas, examinar as operações realizadas e orientar uma sessão em andamento.

Neste exercício, você irá:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão ativa para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a tarefa de criar um modo de alto contraste, a equipe decidiu que seria conveniente adicionar também um modo claro. Como o trabalho já incluía a atualização de estilos e a criação de alternância, faça sentido incluir essa funcionalidade no mesmo fluxo.

## Revise as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel lateral. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - Atualização da documentação;
   - Geração de APIs para modificar jogos;
   - Adição de um modo de alto contraste ao site.
3. Selecione uma tarefa em execução e revise as operações realizadas pelo Copilot.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem adotada pelo agente.

4. Observe também o painel de pull requests à direita, que permite acompanhar o PR e os arquivos alterados.

## Oriente o agente de nuvem

Solicite ao agente que também implemente o modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada ao modo de alto contraste.

   ![Sessão de acessibilidade na Central de missão](../../../_images/ex6-accessibility-session.png)

2. Aguarde a sessão concluir a configuração e começar a trabalhar.
3. Na caixa **Steer active session while Copilot is working**, adicione este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa no agente de nuvem com o diálogo de orientação destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e incorpora a solicitação ao seu fluxo.

## Deixe o Copilot concluir o trabalho

O Copilot continuará trabalhando na tarefa atualizada. Aguarde a execução terminar antes de revisar a solução.

## Resumo e próximos passos

Neste exercício, você explorou a página de agentes do Copilot, seu centro de monitoramento e orientação. A partir dela, você acompanha tarefas ativas e concluídas, revisa o trabalho realizado e redireciona sessões em andamento.

Agora, passe a [iterar nas pull requests criadas pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
