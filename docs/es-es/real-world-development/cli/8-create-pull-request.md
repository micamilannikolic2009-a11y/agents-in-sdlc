---
title: "Lección 8 - Crear y fusionar la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas conjuntamente, y después crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la modificación de la habilidad, el perfil de QA y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos conjuntamente y abrir una pull request. Has fusionado tú la pull request (PR) de las valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la funcionalidad, las actualizaciones de las instrucciones, la modificación de la habilidad y el agente de QA en varias PR independientes. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incorpora a esta PR.

En esta lección vas a:

- conocer qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionar el cambio completo de la funcionalidad y las evidencias de verificación.
- crear la PR de filtrado.
- habilitar Agent Merge solo después de la revisión y confirmar que se ha fusionado la PR.

## Escenario

A lo largo del flujo de filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Ahora Tailspin Toys quiere automatizar el resto del trabajo de la PR, pero mantener la autorización de la fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una pull request. Cuando lo habilitas, Copilot trabaja para resolver lo que impide la integración: corrige los errores de integración continua (CI), responde a comentarios de revisión y hace rebase si es necesario. Después, habilita la auto-fusión de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjuntamente, crear la PR y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge mediante `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya finalizado correctamente, realizará la fusión.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, la protección de rama, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si queda bloqueado, lee la razón indicada y completa tú la fusión revisada manualmente cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación del código, y ahora el proceso de pull request. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión;
- inspeccionado el cambio completo de la funcionalidad y las evidencias de verificación;
- creado la PR de filtrado;
- habilitado Agent Merge solo después de la revisión y confirmado que se fusionó la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional al agente en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
