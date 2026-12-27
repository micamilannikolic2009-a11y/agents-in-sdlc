---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, este trabaja de forma autónoma: explora tu código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code ofrece una vista continua de cada llamada a herramientas y cada modificación de archivo. Puedes revisar cada diff en línea, aceptar o rechazar cambios individuales y orientar la conversación con solicitudes de seguimiento para perfeccionar o ampliar el trabajo sin salir del editor.

En este ejercicio vas a:

- supervisar el trabajo del agente de accesibilidad en tiempo real;
- revisar y aceptar las modificaciones de archivo propuestas;
- orientar al agente a mitad de sesión para añadir un modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad que utilizaste en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo sigue en curso, el equipo de diseño ha solicitado una funcionalidad adicional: también quiere un modo claro para quienes consideren demasiado oscuro el tema predeterminado. En lugar de empezar una conversación nueva desde cero, orientarás la sesión existente para ampliar el trabajo.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra cada paso que realiza el agente: los archivos que explora, los comandos que ejecuta y las modificaciones que propone. Cada modificación aparece en línea en el chat, junto con un diff y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada a herramientas. Verás lecturas de archivos, modificaciones y cualquier comando de terminal que solicite ejecutar.
3. Cuando el agente propone una modificación de archivo, el diff aparece en línea:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertir el cambio y permitir que el agente haga otra pasada.
4. También puedes abrir el indicador **Files changed** situado arriba en el chat para ver el conjunto completo de archivos que el agente ha modificado durante esta sesión.

> [!NOTE]
> Si una llamada a herramientas solicita permiso, por ejemplo para ejecutar un comando de terminal, el agente se detendrá y mostrará un aviso **Allow**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Orienta al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir un modo claro. Como continúas en la misma sesión de chat, el agente conserva todo el contexto del trabajo anterior, incluidos los componentes que modificó, el enfoque de estilos utilizado y el patrón de almacenamiento local establecido.

1. En el campo de entrada de Copilot Chat, envía la siguiente petición de seguimiento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente retomará el trabajo desde donde lo dejó, explorará los cambios ya realizados y propondrá las incorporaciones para el modo claro.
3. Revisa cada modificación nueva a medida que aparezca, igual que hiciste con el modo de alto contraste. Usa **Keep** o **Undo** en cada diff.
4. Si el agente toma una dirección que no te interesa, por ejemplo, intenta refactorizar la interfaz de alternancia de una forma que no te gusta, puedes detenerlo con el botón **Stop** situado junto al campo de entrada y después enviar un mensaje aclaratorio.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de cero. Utiliza solicitudes de seguimiento para pedir ajustes («simplifica el CSS: usa variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer interruptor; integra el modo claro en el panel de ajustes existente») o ampliar el alcance («añade también atajos de teclado para ambos modos»).

## Revisa el conjunto de cambios

Antes de confirmar el trabajo, haz una revisión rápida de todo lo que el agente ha modificado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver actualizaciones en los componentes Astro, los estilos y las pruebas relacionadas.
3. Abre algunos archivos modificados y examina los diffs. Confirma que los patrones de accesibilidad del agente personalizado están reflejados: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel de control de código fuente. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y próximos pasos

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: has revisado cada modificación de archivo a medida que se producía, aceptado o rechazado cambios y enviado solicitudes de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real;
- cómo aceptar y rechazar modificaciones individuales;
- cómo orientar una sesión a mitad de ejecución con solicitudes de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como una pull request y revisarás los cambios producidos por el agente personalizado local a lo largo de este laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
