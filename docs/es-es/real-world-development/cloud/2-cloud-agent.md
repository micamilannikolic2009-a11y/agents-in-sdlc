---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente muy pocas organizaciones no tengan dificultades con la deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo esperando en el backlog por falta de tiempo para implementarlas. GitHub Copilot cloud agent está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente completa su trabajo, genera una PR en borrador lista para que la revise un desarrollador. Esto permite delegar tareas tediosas y acelerar el desarrollo, además de liberar a los desarrolladores para que se concentren en asuntos de mayor alcance.

Explorarás los siguientes aspectos con Copilot cloud agent:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- comprender la importancia de definir incidencias con un alcance claro;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene algo de deuda técnica que quiere resolver. Los contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado, y, de hecho, es prácticamente inexistente. Como primer paso, quieren que se añadan comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño está preparado para mejorar la manera de descubrir juegos. Les gustaría que la página de detalles de cada juego mostrara juegos relacionados, es decir, títulos de la misma categoría, para que las personas puedan seguir explorando. Todavía no necesitan una implementación pulida: quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esta funcionalidad sigue bloqueada, pero existen otras incidencias con mayor prioridad en este momento.

Estos son ejemplos de tareas que pueden quedarse aplazadas fácilmente y que resultan adecuadas para asignarlas a GitHub Copilot cloud agent. Cloud agent puede trabajar en ellas de forma asincrónica, permitiendo que el desarrollador se ocupe de otras tareas y vuelva después para revisar el trabajo de Copilot y asegurarse de que todo sea correcto.

## Presentación de GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma muy similar a como lo haría un desarrollador humano. Como ocurre al trabajar con una persona, se puede hacer de varias formas, incluida [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot creará una pull request en borrador para seguir el progreso, preparará un entorno y empezará a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras esté en curso o después de que haya finalizado. Cuando tenga lista una solución propuesta para que la revises, te etiquetará en la pull request.

## La importancia de unas instrucciones bien delimitadas

GitHub Copilot no es magia: no permite saltarse el razonamiento. Incluso las operaciones que parecen sencillas adquieren complejidad al explorar sus detalles, así que [ten cuidado al definir el alcance de las tareas para Copilot cloud agent][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque sobre la marcha. Los fundamentos del desarrollo de software no cambian con la incorporación de IA generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado una práctica de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo a Copilot cloud agent, lee sin modificar los archivos de instrucciones incluidos en este repositorio para identificar su efecto más adelante.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un Codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre las convenciones de TypeScript y los comentarios de documentación TSDoc.
- `.github/instructions/unit-tests.instructions.md`: fíjate en el frontmatter `applyTo`, que delimita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` a cloud agent en la siguiente sección, observa la pull request resultante: busca comentarios de documentación TSDoc, convenciones de TypeScript y encabezados de archivo. Estos elementos proceden de estos archivos de instrucciones. Los volveremos a destacar al revisar las PR en un ejercicio posterior.

## Configura el entorno de desarrollo de Copilot cloud agent

Crear código, independientemente de quién lo haga, suele requerir un entorno específico y la ejecución de scripts de preparación. Esto también ocurre al asignar tareas a Copilot, que las realiza de una forma similar a la de un ingeniero de software.

Cloud agent utiliza [GitHub Actions][github-actions] como entorno para realizar el trabajo. Puedes personalizar este entorno creando un [flujo de trabajo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. Esto permite disponer de las herramientas de desarrollo y las dependencias necesarias. El laboratorio ya tiene esta configuración preparada para facilitar el flujo y aprovechar la oportunidad de aprendizaje. Asegura que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios del navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de preparación desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de preparación, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas en estos pasos, Copilot lo hará automáticamente después de que terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Preparación del frontend y la aplicación: Node.js (la aplicación completa usa ahora Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga la base de datos SQLite local para que las compilaciones y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo parece cualquier otro flujo de trabajo de GitHub, pero tiene algunos aspectos clave:

- Contiene un único job llamado `copilot-setup-steps`. Este job se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la pull request.
- Observa el activador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions**. Esto resulta útil para comprobar que el flujo de trabajo se ejecuta correctamente en lugar de esperar a que Copilot lo haga.

## Añade documentación

Aunque todos conocen la importancia de la documentación, la mayoría de los proyectos tienen información desactualizada o carecen de ella por completo. Este es el tipo de deuda técnica que muchas veces queda sin resolver, reduce la productividad y dificulta mantener el código o incorporar a nuevos desarrolladores al equipo. Por suerte, Copilot destaca creando documentación y esta es una incidencia perfecta para asignarla a Copilot cloud agent. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás a revisar su trabajo.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para crear la nueva incidencia.
5. Establece el título como `Code lacks documentation`.
6. Establece la descripción como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

  ![Detalles de la asignación a Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la pull request recién generada, cuyo título será algo similar a `[WIP]: Code lacks documentation`. Si no aparece una PR nueva en la lista, espera unos instantes y actualiza el navegador.
12. Después de unos minutos, Copilot debería haber creado una lista de tareas.

> [!NOTE]
> Puede que la lista de tareas de Copilot tarde varios minutos en aparecer en la PR. Copilot está creando su entorno (ejecutando el flujo de trabajo señalado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la pull request y observa que Copilot ha empezado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes recorrer la sesión en directo y cómo Copilot resuelve el problema: explora el código y entiende su estado, se detiene a razonar y decidir cuál es el enfoque adecuado y empieza a crear código.

Esto puede tardar varios minutos. Uno de los objetivos principales de Copilot cloud agent es permitirle realizar el trabajo de forma asincrónica, liberándote para que puedas centrarte en otras tareas. Vamos a aprovechar esa función asignando otra tarea a Copilot cloud agent y dirigiendo nuestra atención a escribir código para añadir funcionalidades a la aplicación.

## Añade una sección de juegos relacionados a la página de detalles

Como hemos señalado, una de las grandes ventajas de GitHub Copilot cloud agent es la capacidad de dividir el trabajo: puedes concentrarte en un conjunto de tareas mientras él se ocupa de otra. Añadir una sección de juegos relacionados para el equipo de diseño puede no llevar mucho tiempo, pero ese tiempo podría dedicarse a otras tareas. ¡Vamos a asignarla a Copilot cloud agent!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para usar la plantilla en blanco.
5. Establece el título como `Show related games on the game details page`.
6. Establece la descripción como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot** para abrir el diálogo de asignación.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver un conjunto de 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda petición! Cloud agent funciona de forma similar a un ingeniero de software, así que no tienes que supervisarlo activamente: puedes revisar su trabajo una vez finalizado. Vamos a centrarnos ahora en crear y utilizar agentes personalizados.

## Resumen y próximos pasos

Esta lección ha explorado [GitHub Copilot cloud agent][copilot-agents]. Con cloud agent puedes asignar incidencias a Copilot para que las resuelva de forma asincrónica. Puedes utilizarlo para resolver deuda técnica, crear nuevas funcionalidades o migrar código de un framework a otro.

Has explorado estos conceptos:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- comprender la importancia de definir incidencias con un alcance claro;
- asignar incidencias a Copilot.

Con cloud agent trabajando diligentemente en segundo plano, podemos centrarnos ahora en crear y utilizar agentes personalizados. [Copilot cloud agent también puede utilizar servidores MCP][cloud-agent-mcp] y tiene a su disposición las instrucciones personalizadas que exploramos en módulos anteriores.

## Recursos

- [Acerca de Copilot cloud agent][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración de Copilot cloud agent][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
