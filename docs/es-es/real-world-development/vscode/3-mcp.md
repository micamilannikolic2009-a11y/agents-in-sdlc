---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la funcionalidad de filtrado con el modo agente. Antes de abrir una pull request, tienes que confirmar que realmente funciona en el navegador. En lugar de recorrer la aplicación tú mismo, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real para probar la funcionalidad, publicar la rama y abrir la PR.

En este ejercicio vas a:

- aprender qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían las funciones de Copilot;
- añadir el servidor MCP de Playwright a tu espacio de trabajo;
- pedir a Copilot que lo utilice para probar manualmente la funcionalidad de filtrado en un navegador;
- publicar tu rama y abrir una pull request con el trabajo de filtrado.

## Qué es Model Context Protocol (MCP)?

El modo agente adquiere mucho más poder cuando puede acceder a recursos fuera del editor. Model Context Protocol (MCP) es el mecanismo que permite a Copilot hacerlo: es un estándar que permite al agente comunicarse con herramientas y servicios externos.

![Diagrama del funcionamiento interno del modo agente y su interacción con el contexto, el LLM y las herramientas, incluidos los servidores MCP y las extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Mediante MCP, los agentes pueden comunicarse con herramientas y servicios externos en tiempo real. Esto les permite acceder a información actualizada y realizar acciones en tu nombre.

Estas herramientas y recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente de IA y las herramientas externas. El servidor MCP gestiona la comunicación con herramientas externas, como API existentes o herramientas locales como paquetes NPM. Cada servidor MCP representa un conjunto distinto de herramientas y recursos al que el agente puede acceder.

Dos servidores MCP populares son:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a API para gestionar repositorios, incidencias y pull requests de GitHub.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona funciones de automatización del navegador con Playwright. Permite al agente navegar por páginas web, rellenar formularios y seleccionar botones.

Hay muchos otros servidores MCP que permiten acceder a herramientas y recursos distintos. GitHub ofrece un [registro MCP](https://github.com/mcp) para mejorar la detección y las contribuciones al ecosistema.

> [!CAUTION]
> En cuanto a seguridad, trata los servidores MCP como cualquier otra dependencia de tu proyecto. Antes de utilizar uno, revisa cuidadosamente su código fuente, verifica el editor y considera sus implicaciones de seguridad. Utiliza solo servidores MCP en los que confíes y ten precaución al conceder acceso a recursos u operaciones sensibles.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo de VS Code.

1. Abre `.vscode/mcp.json` en tu Codespace.
2. Deberías ver ya configurado el servidor `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esta entrada `github` se incluye con la plantilla del proyecto, por eso Copilot pudo leer tu backlog de incidencias en el ejercicio anterior. Utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server], así que no tienes que instalar nada localmente: VS Code se conecta a él mediante HTTP y te pide autenticarte en GitHub la primera vez que Copilot utiliza una de sus herramientas.

## Añade el servidor MCP de Playwright

Ahora añadirás un segundo servidor. El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador que puede controlar, exactamente lo que necesitas para probar la funcionalidad.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github` para que el archivo tenga este aspecto:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

A diferencia del servidor remoto `github`, `playwright` es un servidor **local**: VS Code lo inicia en tu equipo mediante `npx @playwright/mcp@latest`. El indicador `--headless` indica a Playwright que ejecute el navegador sin una ventana visible, algo necesario dentro de un Codespace que no dispone de escritorio.

> [!NOTE]
> El proyecto Tailspin Toys ya utiliza Playwright para sus pruebas de extremo a extremo, por lo que el navegador que necesita Playwright normalmente ya estará instalado. Si Copilot informa de que falta un navegador, pídele que ejecute `npx playwright install chromium` y vuelve a intentarlo.

## Inicia y confía en el servidor

VS Code inicia los servidores MCP **bajo demanda**: la primera vez que Copilot necesita las herramientas de un servidor, VS Code lo inicia y te pide que confirmes que confías en él.

1. En `.vscode/mcp.json`, aparece una acción **Start** encima de la entrada `playwright`. Selecciónala para iniciar el servidor ahora y confirmar que la configuración es correcta.
2. Si VS Code pide confirmación para confiar en el servidor, revisa la configuración y elige confiar en él para permitir que se inicie.

Iniciar el servidor manualmente es opcional: si omites este paso, VS Code lo iniciará y te pedirá que confíes en él la primera vez que Copilot necesite sus herramientas en el siguiente paso.

## Prueba la funcionalidad de filtrado

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador real que puede controlar. En lugar de pulsar tú por la aplicación para comprobar el trabajo, el agente puede abrir una página, navegar, aplicar filtros y comunicar el resultado. Es la forma más rápida de confirmar que una funcionalidad se comporta como esperas sin salir de la conversación.

Bajo el nivel, el servidor MCP de Playwright utiliza el [árbol de accesibilidad][playwright-mcp-server] de la página, en lugar de capturas de pantalla. Esto significa que el agente razona sobre elementos estructurados y etiquetados (botones, enlaces y elementos de lista) del mismo modo que la tecnología de asistencia. Por tanto, una comprobación funcional rápida también sirve como control ligero de accesibilidad.

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que pruebe la funcionalidad de filtrado que acabas de crear:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot iniciará un navegador mediante el servidor MCP de Playwright, seguirá cada paso y te informará de sus resultados. Compara su resumen con los criterios de aceptación de la incidencia. Si algo no parece correcto, haz preguntas de seguimiento o devuelve el trabajo para corregir el código antes de abrir una pull request.

> [!NOTE]
> La aplicación debe estar ejecutándose en `http://localhost:4321` para realizar esta prueba. Si has detenido el servidor de desarrollo, vuelve a iniciarlo antes de enviar la petición. La primera vez que Copilot utilice el servidor MCP de Playwright puede necesitar descargar un navegador; si informa de que falta, pídele que ejecute `npx playwright install chromium` y vuelve a intentarlo.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea una pull request

Ahora que has confirmado que la funcionalidad funciona, puedes abrir una pull request (PR) para que el equipo la revise. El primer paso es publicar la rama `filtering-vscode`.

1. Navega al panel **Source Control** del Codespace y revisa los cambios realizados por Copilot.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Captura del panel Source Control con los cambios realizados](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama a tu repositorio.

## Crea la pull request

Hay varias formas de crear una pull request, entre ellas mediante github.com y GitHub CLI. Pero como ya estás trabajando con GitHub Copilot, vamos a dejar que la cree por ti. Puede encontrar la incidencia relevante y crear la PR asociándola.

1. Navega al panel de Copilot Chat y selecciona **New Chat** para iniciar una sesión nueva.
2. Asegúrate de que **Agent** está seleccionado en la lista de agentes para que Copilot pueda utilizar las herramientas de GitHub.
3. Pide a Copilot que cree una PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando sea necesario para permitir que Copilot realice las tareas necesarias de recopilación de información y ejecución de operaciones. La primera vez que utilice una herramienta de GitHub, puede pedirte que te autentiques en GitHub: sigue las indicaciones y permite el acceso.
5. Observa cómo Copilot busca entre las incidencias, encuentra la correcta y crea la PR.
6. Selecciona el enlace generado por Copilot para revisar la pull request, pero por ahora **no la fusiones**.

## Resumen y próximos pasos

¡Enhorabuena! En este ejercicio has:

- aprendido qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían las funciones de Copilot;
- añadido el servidor MCP de Playwright a tu espacio de trabajo;
- utilizado para probar manualmente la funcionalidad de filtrado en un navegador antes de entregarla;
- publicado tu rama y abierto una pull request con el trabajo de filtrado.

Has utilizado un servidor MCP para *probar* una funcionalidad, pero MCP es solo una forma de ampliar Copilot. A continuación, [crearemos un agente personalizado][next-lesson] para agilizar tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
