---
title: "Lección 7 - Crear y usar un agente de QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en el navegador. Ahora reunirás estas funciones en un agente personalizado con un proceso de QA claramente definido.

En esta lección vas a:

- explorar cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP.
- crear e inspeccionar un perfil reutilizable de aseguramiento de la calidad.
- seleccionar el agente de QA y revisar sus conclusiones frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere realizar una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento en el navegador antes de abrir una pull request (PR). Un agente personalizado puede coordinar ese proceso de QA y proporcionar un informe reutilizable.

## Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito, las instrucciones y las herramientas disponibles del agente. En este taller, definirás una función de QA en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones distintas. Las instrucciones del repositorio describen los estándares del equipo. La habilidad `quality-checks` reúne comprobaciones repetibles. Playwright MCP proporciona herramientas de navegador. El perfil de QA indica a Copilot cómo utilizar estas funciones para evaluar los requisitos e informar de las conclusiones. No sustituye a ninguna de ellas ni requiere otra conversación.

## Crea el perfil de QA

Antes de abrir la PR de la funcionalidad, pedirás a Copilot que cree un perfil de QA reutilizable. El perfil definirá tanto las comprobaciones que realiza QA como los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactivo.
2. Pide al agente predeterminado que cree el agente personalizado nuevo:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de utilizar el agente nuevo, revisa su perfil para confirmar que Copilot ha reflejado el flujo de QA y sus límites previstos. Así evitas que un agente incompleto o demasiado amplio cambie la funcionalidad cuando solo quieres verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, aunque incluirlo proporciona al agente un nombre visible claro.
3. Lee las instrucciones del perfil y confirma que QA empieza por los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y utiliza Playwright MCP.
4. Confirma que QA informa con evidencias de apoyo, pide permiso antes de cambiar código de implementación y no confirma cambios ni abre pull requests.
5. Si el perfil generado omite alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta QA frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y, después, selecciona QA para que pueda utilizar la incidencia y las decisiones de planificación que ya están en contexto.

1. Habilita el agente con la siguiente petición:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, es posible que todavía no aparezca en la lista de agentes disponibles. Está allí, y el comando anterior lo activará.

2. Usa la siguiente petición para pedir al agente de QA que revise la funcionalidad:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente de QA se pondrá manos a la obra!
4. Lee el informe que proporciona cuando termina.

## Resumen y próximos pasos

Has añadido un rol especializado y reutilizable al flujo de trabajo y has revisado su trabajo. En esta lección has:

- explorado cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP.
- creado e inspeccionado un perfil reutilizable de aseguramiento de la calidad.
- seleccionado el agente de QA y revisado sus conclusiones frente a la incidencia de filtrado.

Ya tienes listos para revisar la implementación, la actualización de la habilidad, el perfil de QA, las pruebas y el informe de verificación. A continuación, [los reunirás en una PR de la funcionalidad y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
