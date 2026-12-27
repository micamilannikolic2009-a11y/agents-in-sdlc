---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot te permiten crear asistentes de IA especializados y adaptados a tareas o dominios concretos dentro de tu flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` de tu repositorio, puedes proporcionar a Copilot instrucciones enfocadas, buenas prácticas, patrones de programación y conocimiento específico del dominio que orienten su trabajo en tipos concretos de tareas. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que aplique la conformidad con [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto, o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos un `name` y una `description`, seguido de una petición Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierta superposición lógica entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown e indican a una IA cómo realizar operaciones. La forma más clara de diferenciarlos es: un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para coordinar habilidades, e incluso otros agentes, para realizar su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad; como parte de ese trabajo puede invocar habilidades como una de flujo de trabajo para pull requests o una que ejecute y gestione pruebas.

> [!NOTE]
> No existe una única forma «correcta» de crear un agente personalizado. Como ocurre con cualquier función de IA, prueba e itera para encontrar lo que mejor funciona en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys se compromete a garantizar que su plataforma de financiación colectiva sea accesible para todos los usuarios, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de los usuarios han señalado que algunas personas encuentran difícil leer el tema oscuro actual debido al contraste insuficiente entre el texto y el fondo. Para solucionar este problema de accesibilidad, el equipo de diseño ha solicitado implementar un modo de alto contraste que los usuarios puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres asegurarte de que se implementa lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

En este ejercicio vas a:

- revisar un agente personalizado de accesibilidad existente;
- utilizar el agente de accesibilidad en Copilot Chat para implementar un modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado para ti un agente personalizado de accesibilidad. Vamos a revisar su contenido para comprender cómo orientará a Copilot.

Vuelve a tu Codespace y abre un terminal. Después, cambia a una rama nueva basada en `main` para el trabajo de accesibilidad (mantendrás la PR de filtrado del Ejercicio 3 separada):

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Fíjate en el frontmatter YAML, con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

3. Después, explora las secciones siguientes, que destacan:
   - las responsabilidades principales al generar código para un sitio web accesible;
   - las mejores prácticas de accesibilidad;
   - ejemplos de código HTML, CSS y JavaScript;
   - una lista de dificultades y errores frecuentes.

## Utiliza el agente personalizado en Copilot Chat

VS Code muestra todos los agentes personalizados definidos en `.github/agents` en la lista de agentes situada debajo de la vista de Copilot Chat. Puedes seleccionar un agente personalizado para delimitar una sesión de chat a las instrucciones y herramientas de ese agente.

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de iniciar los ejercicios siguientes, vuelve a tu Codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección del modo y del modelo puede variar según el ejercicio: cada paso lo indicará cuando corresponda.

1. Selecciona **Agent** en la lista de agentes de la vista de Chat si todavía no está seleccionado.

   ![Captura del selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona la lista de agentes situada bajo la vista de chat. Aquí aparece el agente activo: de forma predeterminada, es **default**.
3. Selecciona **Accessibility agent** en la lista de agentes disponibles.
4. Envía la siguiente petición al agente de accesibilidad:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat empezará a trabajar: explorará el código, propondrá cambios y aplicará modificaciones a los archivos del proyecto. Cada modificación aparecerá en línea en el chat, con la ruta del archivo y un diff que podrás revisar.
6. A medida que se realicen las modificaciones, el indicador **Files changed** se actualizará para que puedas ver el conjunto de archivos que el agente ha modificado.

> [!NOTE]
> Este proceso puede tardar varios minutos. Copilot realizará cambios reales en el repositorio: editará archivos existentes, como componentes Astro, CSS y pruebas relacionadas, mientras trabaja.

Revisarás y orientarás este trabajo en curso en el siguiente ejercicio.

## Resumen y próximos pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de IA especializados adaptados a tareas y dominios concretos. Con los agentes personalizados puedes convertir la experiencia y los estándares de tu equipo en agentes reutilizables que orientan a Copilot para realizar determinados tipos de trabajo de forma más eficaz.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo utilizar un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson]: revisarás los cambios a medida que se producen y añadirás un modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la funcionalidad con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
