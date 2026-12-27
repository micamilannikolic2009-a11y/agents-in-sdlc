---
title: "Exercício 5: Iterando no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciando agentes][previous-lesson] |
|:--|

## Revise o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot para documentar o código, criar um recurso de jogos relacionados e implementar recursos de acessibilidade, incluindo os modos de alto contraste e claro. Agora, revise as alterações e, se necessário, forneça feedback.

### Cenário

Os fundamentos do design de software e de DevOps não mudam com a adoção de IA generativa. É necessário revisar o código gerado e seguir o processo normal de DevOps.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de escrita somente à branch usada para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os workflows do GitHub Actions precisam ser aprovados por uma pessoa.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revise a documentação gerada

1. Retorne ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra a pull request intitulada de forma semelhante a **Add missing documentation**.
4. Selecione **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivo. Eles são fornecidos pelos arquivos de instruções revisados no início do Exercício 2.
6. Retorne à guia **Conversation** e confira se há workflows aguardando aprovação.
7. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

## Solicite alterações ao GitHub Copilot

O trabalho em uma pull request não precisa ser unilateral. Você pode marcar o Copilot em comentários ou comentários inline. Ele iniciará uma nova sessão para resolver o feedback.

Algumas solicitações possíveis:

- Adicione cabeçalhos aos arquivos de código.
- Adicione comentários TSDoc aos arquivos TypeScript e Astro.
- Crie um README com a estrutura da aplicação Astro.

Continue iterando até ficar satisfeito. Depois, marque a PR como pronta para revisão e mescle-a na branch principal.

![Marcar a PR como pronta](../../../_images/ex7-ready-for-review.png)

## Revise o recurso de jogos relacionados

1. Retorne à pull request sobre **Show related games on the game details page**.
2. Selecione **Files changed**.
3. Revise a implementação gerada pelo Copilot.
4. Acompanhe os workflows aguardando aprovação e, se necessário, aprove-os.

Opcionalmente, mude para a branch no codespace e execute os testes manuais do recurso:

```bash
git fetch origin
git checkout <branch-name>
```

## Revise os recursos de acessibilidade

Revise a pull request que deve conter o modo de alto contraste e o modo claro.

1. Selecione a PR denominada de forma semelhante a **Add high contrast mode to website**.
2. Revise a guia **Files changed**, prestando atenção a:
   - Componentes da interface de alternância;
   - Uso do armazenamento local para persistir preferências;
   - Alterações de CSS para os dois modos;
   - Atributos de acessibilidade, navegação por teclado etc.
3. Aprove os workflows necessários e execute os testes.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a pull request terá o indicador **[WIP]**.

## Exercício opcional — continue delegando

Você pode atribuir novas issues ao Copilot. Alguns exemplos:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo;
- Implementar paginação na lista de jogos;
- Adicionar validação e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo das lições, você:

- Inspeciou os arquivos de instruções deste repositório;
- Atribuiu issues ao agente de nuvem;
- Criou e usou um agente personalizado de acessibilidade;
- Monitorou e orientou sessões na Central de missão;
- Revisou e iterou nas pull requests do agente.

## Revisão e próximos passos

Os outros workshops complementam o que você praticou:

- **[Workshop de VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP no IDE.
- **[Workshop de CLI](../../cli/)** — realize duas mudanças revisadas no terminal.

No seu próprio repositório, experimente atribuir uma issue de refatoração ou cobertura de testes e configurar `copilot-setup-steps.yml`.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciando agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
