---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente al agente en la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye numerosos comandos de barra para interactuar con ella. Estos comandos exponen funciones avanzadas, información interna y opciones de configuración adicionales. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Vamos a explorar algunos otros útiles.

En esta lección vas a:

- usar `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación.
- usar `/model` para explorar los modelos disponibles.
- aprender cómo `/share` puede exportar o compartir una sesión.
- explorar comandos opcionales para el trabajo paralelo, los worktrees y la delegación al agente en la nube.

## Escenario

Ya has completado el flujo principal de la CLI. Ahora vamos a revisar algunas funciones adicionales: gestionar el contexto, cambiar de modelo, compartir sesiones y delegar opcionalmente el trabajo a [Copilot cloud agent][about-cloud-agent].

## Explora el contexto de Copilot CLI

Cuando trabajas en tareas más grandes o complejas, puede que alcances el límite máximo de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario, y tú puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu Codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Fíjate en el modelo, el uso actual de tokens y cómo se divide el contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya un cambio drástico si la conversación ya era pequeña.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen diferentes puntos fuertes y cada desarrollador tiene preferencias distintas. Copilot CLI te permite mostrar y seleccionar el modelo que quieres utilizar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

Trabajar en equipo y compartir los aprendizajes ayuda a mejorar el uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en la versión que tengas instalada.
2. Si quieres compartir esta sesión, elige el destino que se ajuste a tus necesidades, por ejemplo `/share file` para una exportación Markdown local.
3. Revisa el contenido exportado antes de enviarlo a alguien o publicarlo. Las exportaciones de sesiones pueden incluir peticiones, respuestas y detalles del proyecto.

Publicar un enlace o un gist es opcional. No publiques contenido del repositorio ni de la conversación que tu equipo no tenga intención de compartir.

## Opcional: escala el trabajo o delega

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea a Copilot cloud agent, que trabaja de forma asincrónica y puede abrir una pull request.

Estos comandos son opcionales porque pueden crear worktrees adicionales o trabajo remoto. Antes de probarlos, inicia una tarea nueva y bien delimitada y revisa el resultado mediante el flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller de cloud agent][cloud-workshop].

## Resumen y próximos pasos

Utilizar los comandos de barra de Copilot CLI te permite configurarlo, compartir sesiones y ver qué ocurre detrás de escenas. En esta lección has:

- usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación;
- usado `/model` para explorar los modelos disponibles;
- aprendido cómo `/share` puede exportar o compartir una sesión;
- explorado comandos opcionales para el trabajo paralelo, los worktrees y la delegación al agente en la nube.

Hay más comandos de barra disponibles y mucho más por explorar con Copilot CLI. Cerramos este recorrido [repasando lo aprendido][next-lesson] y algunas próximas acciones para seguir aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
