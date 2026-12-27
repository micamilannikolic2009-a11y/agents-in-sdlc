---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do VS Code, prepare o ambiente. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o GitHub Copilot Chat está ativo no editor.

## Configure o repositório do laboratório

Para criar uma cópia do repositório que usará no workshop, crie uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários.

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** e depois **Create a new repository**.

   ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções das pessoas instrutoras. Caso contrário, crie o repositório em uma organização com acesso ao GitHub Copilot.

   ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> **Seu backlog está pronto**
>
> Quando você cria o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará a partir dessas issues durante todo o workshop.

## Crie um codespace

O [GitHub Codespaces][codespaces] permite escrever, executar e depurar código diretamente no navegador.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.
3. Selecione **Codespaces** e depois o botão **+** para criar um codespace.

   ![Crie um novo codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, mantenha-o aberto.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local. Ambas as opções garantem os pré-requisitos necessários.

## Use o GitHub Copilot Chat e o modo agente

Para usar o modo agente do Copilot Chat, a extensão GitHub Copilot Chat precisa estar instalada no IDE.

1. Retorne ao codespace.
2. Se o Copilot Chat não estiver visível à direita do editor, selecione o ícone do Copilot Chat na parte superior.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione <kbd>Enter</kbd>.
4. Se necessário, autentique-se na sua conta do GitHub.

   ![Prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumo

Você criou uma cópia do repositório do laboratório e preparou o codespace usado durante o workshop.

## Próximo passo

Comece a trabalhar com o Copilot no [Exercício 1 - Instruções personalizadas][next-lesson].

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
