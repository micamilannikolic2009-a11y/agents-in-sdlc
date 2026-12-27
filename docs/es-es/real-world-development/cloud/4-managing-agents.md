---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste a Copilot cloud agent que asumiera tres tareas diferentes centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque cloud agent está diseñado para operar de forma asincrónica y autónoma, seguir estas tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas a cloud agent, incluida [la página de agentes][agents-page] en GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes con pull requests abiertas. Puedes explorar las operaciones realizadas e incluso orientar una sesión en curso para ayudarla a avanzar.

En esta lección vas a:

- explorar la página de agentes para supervisar las tareas de cloud agent;
- orientar una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró que era un buen momento para añadir también un modo claro. Como ya se estaba trabajando en actualizar los estilos y añadir funciones de alternancia, parecía lógico incluir esta funcionalidad. Quieres orientar el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas de GitHub Copilot cloud agent

Vamos a comprobar el estado actual de todas las tareas asignadas a Copilot cloud agent.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas que has asignado a Copilot, entre ellas:
    - actualizar la documentación del código;
    - generar API para modificar juegos;
    - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot. Estas pueden incluir:
    - hacer checkout del código del repositorio;
    - crear el entorno de Copilot;
    - configurar servidores MCP;
    - realizar varios pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos pueden variar según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Observa también el panel de pull requests que aparece a la derecha. Permite ver la PR y los archivos modificados para una supervisión adicional.

## Orienta cloud agent

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y empezado a trabajar. Lo sabrás cuando aparezcan mensajes similares a los siguientes.
3. En el diálogo **Steer active session while Copilot is working**, añade la siguiente petición:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de la tarea de cloud agent en la página de agentes con el diálogo de orientación resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la petición.
5. Observa cómo Copilot reconoce la petición y la incorpora a su flujo de trabajo.

## Deja que Copilot haga su trabajo

Como antes, Copilot se pondrá manos a la obra con la tarea actualizada. Incorporará la nueva petición a su flujo después de terminar la etapa concreta en la que estaba trabajando cuando enviaste el mensaje.

Como en otras ocasiones, tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado hasta ahora.

## Resumen y próximos pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro para supervisar y orientar las tareas de GitHub Copilot cloud agent. Con este centro de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o aportar orientación adicional.

Has explorado estos conceptos:

- explorar mission control y la página de agentes para supervisar las tareas de cloud agent;
- redirigir una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina el trabajo sobre las funciones de accesibilidad, podemos centrarnos ahora en [iterar sobre las pull requests que creó Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
