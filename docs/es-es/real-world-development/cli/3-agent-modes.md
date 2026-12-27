---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia y el modo Interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una pequeña funcionalidad a nuestro proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y asegurar que construyamos las cosas correctas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico dirigido por agentes: empezarás usando una incidencia para generar una funcionalidad nueva y te asegurarás de que el código sea válido, que la funcionalidad se comporte como se espera y que, finalmente, se pueda fusionar correctamente en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de la funcionalidad. Normalmente tendrías ramas o PR distintas para los distintos tipos de archivo, pero utilizaremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección vas a:

- iniciar una conversación nueva de Copilot desde una incidencia de GitHub.
- definir los requisitos en el modo Plan.
- implementar la funcionalidad nueva mediante el modo Autopilot.
- revisar el código.
- validar la funcionalidad manualmente en un navegador reenviado.

A medida que continúes con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás la validación de MCP, crearás un agente de QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan reducir los juegos por categoría y editor. La incidencia del backlog describe la funcionalidad, pero faltan algunos detalles, como la combinación de categorías, que deben acordarse antes de programar. Usarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los desarrolladores sigue un flujo similar a este:

1. Empezar con una incidencia registrada que describa el trabajo que hay que realizar.
2. Crear un plan de lo que se debe construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la funcionalidad nueva.
6. Crear una pull request (PR).
7. Cuando el código se haya revisado y el proceso de integración continua haya finalizado correctamente, fusionarlo.

> [!NOTE]
> Según el equipo y la organización, los detalles exactos pueden variar, pero la mayoría sigue esta misma estructura.

Al seguir este enfoque estándar, te aseguras de que el código generado por IA cumple los requisitos y pasa el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y repite el proceso hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de iniciar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén listos.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de la valoración con estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la petición y volver a la pestaña **Session**.

Observa que la petición ahora empieza por `#7` (o un número similar). El carácter `#` permite incorporar una incidencia o pull request (PR) de GitHub al contexto.

## Planifica la funcionalidad de filtrado

La planificación te permite acordar el enfoque que se seguirá para implementar una funcionalidad o realizar tareas antes de ceder el control a Copilot. Siempre conviene dedicar algo de tiempo a planificar cualquier tarea compleja. Vamos a cambiar al modo Plan y pedir a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo de la petición muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente petición:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empezará a crear el plan. Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacerte preguntas sobre el funcionamiento de los filtros. Respóndelas según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Una vez escrito y revisado el plan, ha llegado el momento de implementarlo. Vamos a dejar que Copilot haga su trabajo mediante Autopilot.

Autopilot permite a Copilot iterar sobre el problema hasta considerar que está resuelto.

1. Selecciona **Accept plan and build on autopilot (recommended)**, o la opción con una etiqueta similar en la versión que tengas instalada.
2. Confirma que el indicador de modo situado debajo de la petición muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de que faltan dependencias o hay un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debes revisarlo antes de fusionarlo, igual que cualquier otro código. Vamos a revisar el código y ejecutar el sitio para asegurarnos de que todo esté correcto.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactivo. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista del diff.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la funcionalidad nueva

Bien, el código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como hicimos antes y abrir el sitio mediante el puerto reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad. En esta lección has:

- iniciado una conversación nueva de Copilot desde una incidencia de GitHub.
- definido los requisitos en el modo Plan.
- implementado la funcionalidad nueva con el modo Autopilot.
- revisado el código.
- validado la funcionalidad manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código y nos aseguraremos de que siga las prácticas documentadas [mediante instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
