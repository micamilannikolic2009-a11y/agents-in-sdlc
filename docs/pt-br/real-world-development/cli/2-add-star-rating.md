---
title: "Lição 2 - Adicione avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para fazer uma pequena alteração nos cards dos jogos, revise-a em um navegador encaminhado e mescle-a como sua primeira pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e iniciou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cards da página inicial ainda não a exibem. Você pedirá ao agente que mostre essa avaliação, revisará a alteração e mesclará sua primeira pull request.

Nesta lição, você irá:

- iniciar uma conversa focada no Copilot em uma branch de recurso;
- pedir ao agente que faça uma pequena alteração no projeto;
- revisar a alteração com `/diff`;
- executar a aplicação e conferir a mudança em um navegador encaminhado;
- abrir e mesclar sua primeira pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Os cards da página inicial, porém, mostram apenas título, categoria, editora e descrição. Como aquecimento, você fará o agente exibir a avaliação existente em cada card.

## Comece uma conversa e solicite a alteração

1. Retorne ao codespace.
2. Abra o terminal e inicie o Copilot:

   ```bash
   copilot --yolo
   ```

3. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
4. Use este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot explorará o projeto, localizará os arquivos usados para exibir detalhes dos jogos e criará o código necessário.

## Revise o diff

Todas as alterações geradas por IA devem ser revisadas antes da mesclagem.

1. Digite `/diff` e examine todos os arquivos alterados.
2. Confirme que o card mostra o valor numérico quando `starRating` existe e `"No rating yet"` quando o valor é `null`.
3. Confirme que os testes cobrem ambos os estados.
4. Revise os resultados das verificações executadas pelo Copilot.

> [!NOTE]
> Como ferramentas de IA generativa são probabilísticas, o código exato pode variar. Revise o comportamento, não uma implementação específica.

## Confira as alterações

1. Peça ao Copilot que inicie a aplicação:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cards exibem a avaliação de cada jogo.
4. Peça ao Copilot que interrompa o servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abra e mescle a primeira pull request

1. Peça ao agente que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Execute `/pr create` para criar a pull request.
3. Abra o PR e revise os arquivos e verificações.
4. Selecione **Merge pull request** e confirme a mesclagem.
5. Saia do Copilot CLI com `/exit`.
6. Atualize sua branch `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Você criou sua primeira mudança com o GitHub Copilot CLI, revisou o diff e mesclou a pull request.

Em seguida, [comece pela issue de filtragem e use os modos Plan e Autopilot][next-lesson].

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
