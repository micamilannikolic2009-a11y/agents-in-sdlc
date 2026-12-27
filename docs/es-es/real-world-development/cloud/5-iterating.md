---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Pediste a Copilot que añadiera documentación al código, construyera una funcionalidad de juegos relacionados para que el equipo de diseño pudiera iterar sobre ella e implementara funciones de accesibilidad, incluidos los modos de alto contraste y claro. Vamos a explorar los cambios de código y, si resulta necesario, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos destacado numerosas veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de IA generativa. Siempre queremos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con esa idea, revisaremos las propuestas de GitHub Copilot para crear la documentación, la funcionalidad de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y GitHub Copilot cloud agent

Como Copilot cloud agent realiza sus tareas de forma asincrónica y sin supervisión, se han establecido determinadas restricciones de seguridad para mantener la seguridad. Estas incluyen:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para su código.
- Cloud agent se ejecuta dentro de GitHub Actions, donde crea un entorno separado y temporal en el que trabajar.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de poder ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empezaremos explorando la primera pull request (PR) generada por GitHub Copilot cloud agent: añadir documentación al código. Realizarás esta tarea mediante la interfaz estándar de PR en GitHub.com.

> [!NOTE]
> Al explorar la PR, es posible que veas una advertencia indicando que GitHub Copilot está bloqueado por un cortafuegos. **Esto es lo esperado**, porque Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el cortafuegos de Copilot cloud agent][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de pull requests.
3. Abre la pull request titulada algo similar a **Add missing documentation** o un título más específico.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la pull request contendrá la marca **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre todo lo aprendido hasta ahora.

4. Cuando la pull request esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluye los comentarios de documentación TSDoc recién creados y otra documentación. Los cambios exactos pueden variar.

    Mientras examinas los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de archivo. Proceden de los archivos de instrucciones personalizados que revisaste al inicio del Ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que indique que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían entrar en la cola de comprobaciones de la pull request. Si todo va bien, verás que las comprobaciones del proyecto finalizan correctamente para la aplicación Astro única. Esto puede tardar unos minutos.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una pull request no es una vía de un solo sentido. También puedes etiquetar a Copilot en comentarios, como harías con otros miembros del equipo, dentro de la pull request o en comentarios de línea del código. Copilot verá esos comentarios y activará una nueva sesión para resolverlos. Debido a los resultados no deterministas, no podemos darte un texto prescriptivo para pedir cambios. Algunas ideas:

- Añadir encabezados de comentarios en la parte superior de cada archivo de código con una breve descripción de su propósito.
- Añadir comentarios de documentación TSDoc a los archivos TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier usuario. Usa una de las ideas anteriores o una sugerencia propia sobre la documentación que te gustaría ver en el código.
2. Selecciona **View Session** para observar cómo Copilot realiza su trabajo. Fíjate en que inicia una nueva sesión para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la pull request.

    ![Volver a la pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, debería aparecer una confirmación nueva en la pull request.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés satisfecho. Después, cambia la PR de borrador a lista para revisión y fusiónala en la rama principal.

![Cambiar la PR a lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Vamos a volver a la PR que Copilot generó para resolver la incidencia sobre mostrar juegos relacionados en la página de detalles.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Show related games on the game details page** o un título más específico.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador que indique que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación de flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos de trabajo deberían entrar en la cola de comprobaciones de la pull request. Si todo va bien, verás que las comprobaciones del proyecto finalizan correctamente para la aplicación Astro única. Esto puede tardar unos minutos.
9. **Opcional:** puedes cambiar a esta rama en tu Codespace para realizar una prueba manual de la funcionalidad de juegos relacionados. Navega a tu Codespace, abre el terminal y ejecuta los siguientes comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot, por ejemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

¡Copilot ha creado la funcionalidad de juegos relacionados! Como antes, puedes trabajar de forma iterativa con Copilot cloud agent para solicitar actualizaciones. Por ejemplo, quizá quieras pedir a Copilot que ajuste cuántos juegos relacionados se muestran o que confirme que se añaden encabezados de archivo y comentarios TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas. Como antes, puedes realizar estas solicitudes mediante un nuevo comentario en la pestaña **Conversation**, que Copilot verá y usará para iniciar una nueva sesión.

## Revisa las funciones de accesibilidad

Finalmente, revisa las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debe incluir tanto el modo de alto contraste asignado en el Ejercicio 3 como el modo claro solicitado en mission control en el Ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea similar a **Add high contrast mode to website** o un título más específico.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la pull request contendrá la marca **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - los componentes de interfaz que permiten cambiar entre modos;
   - el uso de almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con teclado, etc.);
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que indique que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían entrar en la cola de comprobaciones de la pull request. Si todo va bien, verás que las comprobaciones del proyecto finalizan correctamente para la aplicación Astro única. Esto puede tardar unos minutos.
10. **Opcional:** puedes cambiar a esta rama en tu Codespace para probar manualmente las funciones de accesibilidad. Navega a tu Codespace, abre el terminal y ejecuta los siguientes comandos (sustituye `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba los modos de alto contraste y claro en el navegador para confirmar que funcionan como se espera y que persisten al recargar la página.

Observa cómo el agente personalizado de accesibilidad orientó a Copilot para implementar estas funciones siguiendo las buenas prácticas de accesibilidad. Si detectas alguna problemática o posible mejora de accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar cambios, igual que hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

Cloud agent funciona mejor cuando puedes entregarle elementos reales del backlog y dedicar tu atención a otras tareas. Para crear el hábito, registra algunas incidencias más en tu repositorio y asígnalas a Copilot. Algunas ideas:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la lista de juegos.
- Añadir validación de entradas y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido de Cloud agent. A lo largo de estas lecciones has:

- **inspeccionado los archivos de instrucciones personalizados que incluye este repositorio** para observar más tarde su efecto en el resultado de cloud agent;
- **asignado incidencias a Copilot cloud agent** y observado cómo configura su entorno, planifica y ejecuta el trabajo de forma asincrónica;
- **creado y utilizado un agente personalizado** para accesibilidad, añadiendo modos de alto contraste y claro;
- **utilizado la página de agentes de Copilot como mission control** para supervisar y orientar la sesión de accesibilidad a mitad de ejecución;
- **revisado e iterado sobre las pull requests de cloud agent**, etiquetando a **@copilot** para solicitar cambios y aprobando los flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido de Cloud agent. Si quieres seguir explorando, los otros recorridos complementan lo practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde tu IDE.
- 💻 **[Recorrido de la CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de QA, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia cloud agent.

En tu propio repositorio, prueba estas ideas:

- asignar a cloud agent una incidencia de refactorización o mejora de cobertura de pruebas;
- crear un agente personalizado para otro dominio;
- configurar `copilot-setup-steps.yml` para una pila tecnológica diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración de Copilot cloud agent][cloud-agent-best-practices]
- [Configurar el cortafuegos de Copilot cloud agent][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
