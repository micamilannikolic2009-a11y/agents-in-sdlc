---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código del filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot utilizó, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección vas a:

- explorar cómo llegan al agente las instrucciones del repositorio y los archivos de instrucciones con alcance por ruta.
- actualizar el archivo de instrucciones para garantizar que se sigan los estándares de programación.
- observar el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- Los comentarios deben explicar la intención y las decisiones que no sean evidentes, en lugar de repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista.
- Los componentes reutilizables de Astro deben documentar los contratos de sus `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben conservarse las directrices existentes de formato y lint.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información necesaria para realizar las tareas conforme a las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta es una función potente que puede ayudar a orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones preferidas de programación, tus bibliotecas e incluso los tipos de comentarios que quieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos según el contexto de cada tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot para **cada** petición del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los formatos adicionales de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de confiar en un formato determinado.

## Explora los archivos de instrucciones personalizadas de este proyecto

Para empezar, el proyecto de inicio ya incluye un conjunto de archivos de instrucciones. Vamos a explorar lo que ya existe antes de realizar un cambio y observar el efecto.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces (no en el terminal), abre `.github/copilot-instructions.md`.
3. Explora el archivo y fíjate en la descripción breve del proyecto y sus directrices de programación. Estas instrucciones se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Observa que existen instrucciones para archivos Astro, para la capa de datos de Drizzle, para las pruebas y mucho más.
5. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` situado al principio: establece un glob que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos complejos de instrucciones en archivos reutilizables más pequeños y orientar a Copilot hacia ejemplos que debe seguir.

## Actualiza los archivos de instrucciones según la orientación del equipo

Aunque los archivos existentes son un buen punto de partida, todavía existe una ausencia. Vamos a modificar el archivo principal `copilot-instructions.md` para garantizar que se añadan comentarios TSDoc al TypeScript generado recientemente.

1. En `.github/copilot-instructions.md`, encuentra la sección titulada **Code formatting guidance**, que debería estar alrededor de la línea 35.
2. Añade la siguiente línea como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Usa la orientación actualizada

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal y reanuda la conversación de filtrado para que Copilot empiece con la orientación nueva sin perder el contexto de la funcionalidad.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se te solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activada.
3. Pide a Copilot que aplique la orientación actualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Fíjate en los nuevos comentarios TSDoc y confirma que explican el código con precisión.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI recoge el contexto de los archivos de instrucciones y has aplicado un estándar nuevo a tu funcionalidad. En concreto:

- exploraste cómo llegan al agente las instrucciones del repositorio y los archivos de instrucciones con alcance por ruta.
- actualizaste el archivo de instrucciones para garantizar que se siguieran los estándares de programación.
- viste el impacto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para ejecutar de forma coherente el lint y las pruebas.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — una colección de archivos de instrucciones][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
