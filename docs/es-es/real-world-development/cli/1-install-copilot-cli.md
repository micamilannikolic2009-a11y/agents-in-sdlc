---
title: "Lección 1 - Instalar GitHub Copilot CLI"
description: "Instala y autentica Copilot CLI en tu Codespace, familiarízate con él y encuentra la incidencia de filtrado preconfigurada."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] es un potente asistente de programación basado en agentes que se ejecuta en el terminal y permite explorar bases de código, generar código, ejecutar comandos e interactuar con herramientas externas desde la línea de comandos. Permite delegar tareas, solicitar cambios y mantener la concentración. El primer paso, como puedes imaginar, es instalar la herramienta. Por suerte, puede hacerse con herramientas que ya conoces.

En esta lección vas a:

- instalar GitHub Copilot CLI mediante npm;
- autenticarte con tu cuenta de GitHub;
- confiar en el repositorio del taller y probar una conversación rápida;
- encontrar la incidencia de filtrado mediante el servidor MCP de GitHub integrado.

## Escenario

Tu equipo empieza a utilizar agentes de IA para abordar un backlog en crecimiento. Copilot CLI incorpora esa capacidad al terminal, donde muchos desarrolladores ya trabajan. Esta lección te permite instalarla, autenticarte y dejar todo preparado para utilizarla durante el resto del taller.

## Instala Copilot CLI

Puedes instalar Copilot CLI mediante [npm][install-cli], WinGet y Homebrew. Como GitHub Codespaces incluye Node.js preinstalado, utilizarás npm.

1. Vuelve a tu Codespace y abre un terminal.
2. Comprueba que Node.js está instalado y cumple el requisito de versión:

   ```bash
   node --version
   ```

   Deberías ver la versión 24 o posterior.

3. Instala Copilot CLI de forma global:

   ```bash
   npm install -g @github/copilot
   ```

4. Comprueba la instalación:

   ```bash
   copilot --version
   ```

   Deberías ver el número de versión mostrado.

## Auténticate con GitHub

La primera vez que lo inicias, Copilot CLI solicita que te autentiques con tu cuenta de GitHub.

1. Inicia Copilot CLI:

   ```bash
   copilot
   ```

2. Si se te solicita, sigue las instrucciones con el código de dispositivo para autenticarte y autorizar Copilot CLI.
3. Copilot CLI muestra el siguiente aviso:

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. Comprueba que la ruta corresponde al repositorio de Tailspin Toys y, después, responde que sí seleccionando **Yes, and remember this folder for future sessions**.

> [!NOTE]
> En un Codespace es posible que ya estés autenticado mediante tu sesión de GitHub. Si Copilot CLI se inicia sin pedir autenticación, todo está listo.

## Familiarízate con el entorno

Los comandos utilizados en el indicador normal de la shell se ejecutan directamente en tu Codespace. Después de iniciar Copilot CLI, el lenguaje natural se envía al agente y los comandos de barra controlan la conversación.

1. Introduce `/model`, usa las teclas de dirección para seleccionar **Auto**, pulsa <kbd>Enter</kbd> y, después, pulsa <kbd>Enter</kbd> de nuevo para confirmar.
2. Introduce `/help` para ver los comandos disponibles en la versión que tengas instalada y, después, pulsa <kbd>Esc</kbd> para cerrar la ayuda.
3. Haz una pregunta sencilla a Copilot para comprobar que todo funciona:

   ```plaintext
   What are the key files in this project?
   ```

4. Lee la respuesta y observa cómo Copilot explora el repositorio antes de contestar.
5. Introduce `/mcp list` y confirma que el servidor MCP de GitHub integrado está disponible.
6. Pide a Copilot que encuentre la incidencia de filtrado:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. Abre la URL y lee la incidencia. La utilizarás después de completar un primer cambio rápido.

> [!TIP]
> Una sesión normal de Copilot CLI trabaja en la rama que tengas activada en el terminal; no crea automáticamente un worktree. Crearás una rama de funcionalidad antes de cada cambio.

## Usa el atajo del taller

Copilot CLI normalmente solicita permiso antes de usar herramientas que quedan fuera de sus permisos establecidos. En este taller, volverás a iniciarlo con `--yolo`, un atajo aprobado por el usuario que elimina esas solicitudes de aprobación dentro del Codespace para que puedas centrarte en los ejercicios.

> [!CAUTION]
> `--yolo` habilita permisos automáticos completos (`--allow-all-tools`, `--allow-all-paths` y `--allow-all-urls`). Úsalo solo en un entorno aislado, como un Codespace o una máquina virtual, y nunca lo configures como alias predeterminado para el desarrollo diario. Consulta [Allowing and denying tool use][allow-all-warning] para obtener más información.

En este taller, `--enable-all-github-mcp-tools` activa las herramientas MCP de lectura y escritura de GitHub que utilizan las lecciones posteriores para trabajar con incidencias y pull requests. El Codespace limita el acceso a tu equipo local, pero los recursos de GitHub autenticados siguen siendo reales. Revisa los cambios antes de publicarlos o fusionarlos.

1. Sal de Copilot CLI con `/exit`.
2. Vuelve a iniciarlo desde la raíz del repositorio:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Haz otra pregunta rápida sobre el proyecto para confirmar que la conversación funciona y, después, sal con `/exit`.

Copilot guarda las conversaciones automáticamente. Más adelante, después de cambiar las instrucciones o añadir un agente, utilizarás `copilot --resume` para volver a la misma conversación de funcionalidad y a la misma rama.

## Resumen y próximos pasos

¡Enhorabuena! En esta lección has:

- instalado GitHub Copilot CLI mediante npm;
- autentificado tu cuenta de GitHub;
- confiado en el repositorio del taller y probado una conversación rápida;
- encontrado la incidencia de filtrado mediante el servidor MCP de GitHub integrado.

A continuación, [empezarás tu primer cambio centrado][next-lesson] y utilizarás Copilot CLI para mostrar una valoración con estrellas en las tarjetas de juego.

## Recursos

- [Instalar GitHub Copilot CLI][install-cli]
- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
