---
title: "Lección 2 - Añadir valoraciones con estrellas: una mejora rápida"
description: "Usa Copilot CLI para realizar un cambio pequeño en las tarjetas de juego, revisarlo en un navegador reenviado y fusionarlo como tu primera pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar tu primer cambio en el proyecto. Lo mantendrás pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero las tarjetas de juego de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera pull request.

En esta lección vas a:

- iniciar una conversación de Copilot centrada en una rama de funcionalidad.
- pedir al agente que realice un cambio pequeño en el proyecto.
- revisar el cambio con `/diff`.
- ejecutar la aplicación para comprobar el cambio en un navegador reenviado.
- abrir y fusionar tu primera pull request.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, y esta ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de juego de la página principal solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, harás que el agente muestre la valoración existente en cada tarjeta: un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de la CLI utiliza el repositorio y la rama de Git que tengas activados en el terminal, en lugar de crear un worktree dedicado. Las conversaciones guardadas te permiten volver a la misma conversación más adelante, mientras que los archivos y la rama siguen siendo estado Git normal en disco.

Dentro de una conversación verás tres elementos: tus peticiones y las respuestas del agente, la actividad de las herramientas del agente mientras explora y edita archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

Vamos a iniciar una conversación nueva para empezar a implementar la funcionalidad.

1. Vuelve a tu Codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Si todavía no está abierto, inicia Copilot con el siguiente comando:

   ```bash
   copilot --yolo
   ```

4. Asegúrate de que se inicia una sesión nueva con el comando de barra `/new` y pulsa <kbd>Enter</kbd>.
5. Usa la siguiente petición para solicitar el cambio:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explora el proyecto, encuentra los archivos utilizados para mostrar los detalles de los juegos y crea el código necesario. Ya has añadido una funcionalidad nueva con Copilot CLI.

## Revisa el diff

Todos los cambios generados por IA merecen una revisión antes de fusionarse, incluso los pequeños. Vamos a explorar los cambios aquí mismo en Copilot CLI.

1. Introduce `/diff` e inspecciona todos los archivos modificados.
2. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa los resultados de las comprobaciones ejecutadas por Copilot y pídele que corrija los errores.
5. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la pantalla del diff.

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico y no determinista, el código exacto puede variar. Revisa el comportamiento en lugar de esperar una implementación exacta.

## Comprueba los cambios

Por supuesto, no debemos limitarnos a leer el código y suponer que funciona. Vamos a pedir a Copilot que inicie el sitio web para examinar la interfaz de usuario (UI) actualizada en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las valoraciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor iniciado:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y fusiona tu primera pull request

Ya has creado la funcionalidad. Es hora de crear una pull request (PR) para fusionar el código nuevo en el proyecto.

1. Pide al agente predeterminado que confirme el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI envía la confirmación existente cuando crea la PR y muestra la URL de la PR.
3. Abre la PR manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la URL que muestra Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando esté lista, selecciona **Merge pull request** y confirma la fusión.
6. Vuelve a tu Codespace y sal de Copilot CLI con `/exit`.
7. Actualiza tu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

¡Enhorabuena! Has entregado tu primer cambio con GitHub Copilot CLI. En concreto:

- iniciaste una conversación de Copilot centrada en una rama de funcionalidad.
- indicaste al agente que realizara un cambio pequeño en las tarjetas de juego.
- revisaste el cambio con `/diff`.
- ejecutaste la aplicación para confirmar la valoración con estrellas en un navegador reenviado.
- abriste y fusionaste tu primera pull request.

A continuación, [empezarás desde la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para crear una funcionalidad mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
