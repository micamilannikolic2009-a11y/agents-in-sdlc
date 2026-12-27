---
title: "Lección 5 - Personalizar y usar una habilidad quality-checks"
description: "Explora la habilidad quality-checks existente, personaliza el formato de sus resultados y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código es solo una parte del trabajo. Ya hemos podido comprobar manualmente que el código funciona y hemos usado archivos de instrucciones para garantizar que sigue nuestros estándares. ¿Y las pruebas, el lint y el resto de las tareas de integración continua (CI)?

Para este tipo de tareas, las **habilidades de agente** son la opción más adecuada. Las habilidades ayudan a Copilot a comprender cómo ejecutar correctamente operaciones como estas.

En esta lección vas a:

- explorar la habilidad existente `quality-checks`.
- personalizar el formato de sus resultados.
- recargar y ejecutar la habilidad.

## Escenario

Tailspin Toys utiliza la habilidad `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos. El equipo quiere mejorar el informe para facilitar la lectura de los resultados.

## Instrucciones, scripts y recursos

Las habilidades de agente reúnen instrucciones reutilizables, scripts ejecutables y recursos de apoyo que un agente carga bajo demanda. En esencia, son una carpeta cuyo nombre coincide con el de la habilidad y que contiene un archivo Markdown llamado `SKILL.md`. El Markdown tiene frontmatter con un `name` y un `description` para definir qué hace la habilidad, una descripción general y orientaciones sobre cuándo debe invocarse. La carpeta también puede contener subcarpetas con scripts y otros recursos.

> [!NOTE]
> Las carpetas y los archivos adicionales no son obligatorios. La habilidad `quality-checks` de Tailspin Toys contiene solo `SKILL.md`, porque utiliza los comandos existentes del proyecto.

Las habilidades pueden residir en la carpeta `.github/skills` de un proyecto para convertirse en un recurso compartido por el equipo, o en la carpeta de habilidades del usuario en `~/.copilot/skills`.

## Explora la habilidad

Vamos a explorar la habilidad que el equipo de Tailspin Toys creó para ejecutar pruebas unitarias, lint y comprobaciones de tipos, llamada `quality-checks`.

1. Vuelve a tu Codespace. En el editor de Codespaces, abre `.github/skills/quality-checks/SKILL.md`.
2. Lee los campos `name` y `description` situados al principio. El campo `description` ayuda a Copilot a comprender cuándo debe invocar la habilidad.
3. Lee las instrucciones y observa cómo orientan a Copilot durante el proceso de pruebas y lint.
4. Fíjate en que la habilidad todavía no contiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de realizar un cambio

Las habilidades se pueden invocar directamente desde Copilot CLI o mediante lenguaje natural. Vamos a pedir a Copilot que ejecute las tres comprobaciones de la habilidad.

1. Vuelve a la conversación de filtrado en el modo Interactivo.
2. Usa la siguiente petición:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe final.

## Personaliza el informe

Queremos un informe mejor que indique qué se ejecutó, si tuvo éxito y qué comunicaron las herramientas. Vamos a actualizar la habilidad para crear ese informe.

1. Vuelve a `.github/skills/quality-checks/SKILL.md`.
2. Añade la sección siguiente al final del archivo:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. El archivo se guardará automáticamente.

## Ejecuta la habilidad actualizada

Ya hemos realizado el cambio. Ahora vamos a verlo en acción. Copilot CLI puede recargar las habilidades editadas sin reiniciar la conversación.

1. Introduce:

   ```plaintext
   /skills reload
   ```

2. Usa exactamente la misma petición que antes:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Revisa el informe final y compáralo con el primer informe.

## Resumen y próximos pasos

Has personalizado y usado una habilidad de agente existente. En esta lección has:

- explorado la habilidad `quality-checks` para pruebas unitarias, lint y comprobaciones de tipos.
- personalizado el formato de sus resultados.
- recargado y ejecutado la habilidad.

Ese cambio acompañará al filtrado en la PR de la funcionalidad. A continuación, permitirás que Copilot interactúe directamente con el sitio [mediante el servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

Estos ejemplos de la comunidad son referencias, no tareas adicionales:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de trabajo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación incluido: `drawio`][drawio-example]
- [Pruebas del navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
