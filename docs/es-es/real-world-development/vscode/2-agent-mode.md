---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como desarrollador, tu flujo habitual consiste en localizar los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se te ha pasado... Y así sucesivamente.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar de forma más autónoma en tu IDE. Se comporta de manera similar a un desarrollador: empieza explorando la estructura existente del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como pruebas y corrige automáticamente los errores detectados. Vamos a explorar cómo utilizar el modo agente para introducir nueva funcionalidad en el sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y cloud agent están diseñados para experiencias distintas. El modo agente realiza las tareas en tu IDE, lo que permite ciclos de respuesta e interacción rápidos. Cloud agent está diseñado como compañero de programación y trabaja de forma asincrónica, como un miembro del equipo, interactuando contigo mediante incidencias y pull requests.

En este ejercicio aprenderás cómo:

- Copilot en el modo agente puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- GitHub Copilot en el modo agente puede implementar nuevas funciones en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generadas por Copilot en el modo agente antes de fusionarlos en el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir a los usuarios filtrar por categoría y editorial. Ya has añadido un ayudante de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo de la capa de datos, la interfaz y las pruebas con Copilot en el modo agente.

## Ejecuta el sitio web de Tailspin Toys

Antes de realizar cambios, vamos a explorar el sitio de Tailspin Toys para comprender su funcionalidad actual.

El sitio web es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar detalles sobre ellos. Es una única aplicación Astro que convierte las páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en su frontmatter mediante Drizzle ORM: no hay una API de backend independiente ni un framework de interfaz cliente. Los ayudantes reutilizables de acceso a datos residen en `src/lib/`, y la interactividad se añade con un pequeño script de Astro con alcance limitado que utiliza las API estándar del DOM.

### Inicia el sitio web

Para facilitar la ejecución del sitio, se proporciona una tarea `npm run dev` que inicia el servidor de desarrollo único de Astro. Puedes ejecutarlo en tu GitHub Codespace con estos pasos:

1. Vuelve a tu Codespace. Deberías volver a estar en `main` después del ejercicio anterior.
2. Abre una ventana nueva del terminal dentro de tu Codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, verás un aviso con una URL similar a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un diálogo que te pide abrir el navegador en `http://localhost:4321`, ciérralo seleccionando **x**.

5. Abre el sitio web manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> Cuando utilizas un Codespace, al seleccionar un enlace a localhost desde el terminal de Codespaces se redirige automáticamente a `https://<nombre-de-tu-codespace>-4321.app.github.dev/`. Este es un túnel privado al Codespace que está alojando el servidor web.

### Explora el sitio web

Una vez iniciado el sitio, puedes explorar su funcionalidad. Sus funciones principales incluyen:

- **Página principal**: muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: cuando seleccionas un juego, accedes a una página con más información, como título, descripción, editorial y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de iniciar los ejercicios siguientes, vuelve a tu Codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección del modo y del modelo puede variar según el ejercicio: cada paso lo indicará cuando corresponda.

La implementación inicial del sitio es funcional, pero queremos ampliarla con nuevas funciones. Empecemos revisando el backlog. Cuando creaste el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias; pide a GitHub Copilot que muestre esos elementos.

1. Selecciona **Agent** en la lista de agentes de la vista de Chat. El agente **Agent** planifica e implementa cambios de forma autónoma en varios archivos, ejecuta comandos de terminal e invoca herramientas.

   ![Captura del selector de modo en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores de este taller no indican preferencia por ningún modelo concreto. Para crear el taller utilizamos Claude Sonnet 4.5 y, por ello, lo incluimos en las instrucciones. Esperamos que las sugerencias de código sean relativamente coherentes para garantizar una buena experiencia. Sin embargo, como los LLM son probabilísticos, es posible que las sugerencias recibidas difieran de las indicadas en el taller. Esto es completamente normal y esperado.

> [!NOTE]
> Debido a la naturaleza probabilística de los LLM, Copilot puede utilizar un comando MCP distinto, pero debería poder completar la tarea.

3. Pregunta a Copilot por el backlog de incidencias enviando la siguiente petición:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando y listar todas las incidencias.
5. Revisa la lista generada.

Observa que Copilot ha priorizado los elementos según los que considera más útiles para el usuario.

## Revisa los archivos de instrucciones

Antes de activar al agente para generar el código, conviene revisar el archivo de instrucciones que utilizarás para proporcionar contexto a Copilot. Vamos a aprovechar el archivo de instrucciones de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contiene contexto sobre cómo añadir funcionalidad al sitio.

1. En tu Codespace, navega a `.github/instructions/ui.instructions.md`.
2. Fíjate en las orientaciones generales sobre cómo abordar la incorporación de funcionalidad. Esto incluye:
   - una descripción general de la arquitectura;
   - principios de diseño de componentes, testabilidad y accesibilidad;
   - enlaces a archivos de instrucciones específicos para distintos tipos de archivo, como:
     - Astro;
     - Tailwind CSS;
     - Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten referenciar tanto otros archivos de instrucciones como archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizar contenido, dividir instrucciones complejas en partes más manejables y proporcionar ejemplos y plantillas.

## Implementa la funcionalidad de filtrado

Para completar el filtrado hay que realizar al menos tres actualizaciones distintas en la aplicación:

- añadir o perfeccionar la lógica de filtrado restante en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y superar sus comprobaciones antes de fusionar el trabajo en el código. ¡El modo agente de Copilot puede realizar estas tareas por ti! Vamos a añadir la funcionalidad.

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y `ui` como archivo de instrucciones.

   ![Captura de ejemplo de selección del archivo de instrucciones UI](../../../_images/ex3-select-instructions-file.png)

3. Asegúrate de que **Agent** sigue seleccionado en la lista de agentes de la vista de Chat.

   ![Captura del selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Comprueba que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad basándose en la incidencia relacionada del backlog mediante la siguiente petición:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza explorando el proyecto y localizando los archivos asociados a la funcionalidad deseada. Verás que encuentra tanto los ayudantes de la capa de datos como la interfaz y las pruebas. Después empieza a modificar los archivos y ejecutar las pruebas.

   ![Captura de Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos según la complejidad de la tarea y el código. Durante ese proceso, puedes ver los botones **Keep** y **Undo** en el editor. Cuando Copilot termine, tendrás un control **Keep** o **Undo** para todos los cambios, así que no tienes que seleccionarlos mientras el trabajo está en curso.

7. Cuando Copilot te lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del diálogo de Copilot Chat que pide confirmar la ejecución de las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas e incluso fallos temporales en las pruebas. ¡No pasa nada! Copilot alterna entre la generación de código y las pruebas hasta completar la tarea sin detectar errores.

   ![Captura de una sesión completa de Copilot en el modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o por cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución y explora la funcionalidad nueva.
11. Cuando hayas confirmado que todo funciona y revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y próximos pasos

¡Enhorabuena! En este ejercicio has explorado cómo utilizar el modo agente de GitHub Copilot para añadir nuevas funciones al sitio de Tailspin Toys. Hemos aprendido cómo:

- el modo agente de GitHub Copilot puede implementar nuevas funciones en la interfaz y la capa de datos;
- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- revisar los cambios y las pruebas generadas por Copilot en el modo agente antes de fusionarlos en el código.

Ahora [probaremos la funcionalidad con el servidor MCP de Playwright][next-lesson] y crearemos una pull request.

### Ejercicio opcional de exploración: implementar paginación

A medida que crezca la lista de juegos, será necesario habilitar la paginación. Utilizando las habilidades aprendidas en este ejercicio, pide a Copilot que actualice el sitio para implementar la paginación. Aspectos que conviene considerar:

- sigue las mejores prácticas existentes, incluidos los archivos de instrucciones;
- decide cómo quieres implementar la paginación, si quieres permitir al usuario seleccionar el tamaño de página o dejarlo fijado;
- al crear la petición, proporciona a Copilot la orientación necesaria para obtener la implementación que deseas;
- puede que tengas que iterar con GitHub Copilot, solicitar cambios y aportar contexto. Ese es el flujo normal al trabajar con Copilot.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
