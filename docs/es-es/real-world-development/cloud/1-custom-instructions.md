---
title: "Ejercicio 1 - Instrucciones personalizadas (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: GitHub Copilot cloud agent →][next-lesson]

El contexto es clave cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada o Copilot debe conocer información de fondo, hay que asegurarse de que ese contexto esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación, de modo que Copilot comprende no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio vas a:

- explorar cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones con alcance por ruta;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás una prueba *antes/después* con una petición: GitHub Copilot cloud agent trabaja de forma asincrónica en incidencias de GitHub, por lo que el efecto es más difícil de demostrar lado a lado en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las pull requests que genere cloud agent.

## Archivos de instrucciones

### Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información necesaria para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función permite orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar convenciones de programación preferidas, bibliotecas e incluso los tipos de comentarios que te gustaría incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos según el contexto de la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot para **cada** petición del repositorio. Debe contener información a nivel de proyecto relevante para la mayoría de las solicitudes de chat o de la CLI, como la pila tecnológica utilizada, una descripción de lo que se está creando, las buenas prácticas y otras orientaciones globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crear instrucciones específicas para tareas o tipos de archivo. Puedes utilizarlos para proporcionar directrices sobre lenguajes concretos, como TypeScript o Astro, o para tareas como crear un componente de interfaz o un nuevo conjunto de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para completar código ni sugerencias de edición siguiente.
>
> Copilot Chat, Copilot CLI y GitHub Copilot cloud agent utilizan los archivos a nivel de repositorio y los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.
>
> Finalmente, Copilot [admite archivos de instrucciones con otros estándares][custom-instructions-support], incluidos AGENTS.md y CLAUDE.md.

### Buenas prácticas para gestionar archivos de instrucciones

Una explicación completa sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Sin embargo, los ejemplos del proyecto de muestra muestran un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares de programación globales.
- Utiliza archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo (pruebas unitarias, componentes Astro, la capa de datos) o tareas concretas.
- Utiliza lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debe o no debe verse el código.

No existe una única manera correcta de crear archivos de instrucciones, igual que no existe una única manera correcta de utilizar IA. Experimentar te permitirá conocer qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, observarás que existen archivos para numerosos tipos de tareas, como [actualizaciones de la interfaz][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada superficie lo expone de manera diferente: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. La lección correspondiente a cada superficie lo indicará cuando resulte relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Dedica un momento a leer los archivos de instrucciones que incluye este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la orientación anidada de **GitHub Actions Workflows**. Esta orientación se aplica a todas las interacciones que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Observa que existen instrucciones para archivos Astro, para la capa de datos de Drizzle, para las pruebas y para más aspectos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` situado al principio: establece un glob, relativo a la raíz del repositorio, que determina a qué archivos se aplican las instrucciones. Aquí, cualquier archivo de pruebas TypeScript, por ejemplo uno que coincida con `**/*.test.ts`, tendrá correspondencia.
5. Revisa las instrucciones específicas para crear pruebas unitarias.
6. Finalmente, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones grandes en archivos reutilizables más pequeños y dirigir a Copilot a ejemplos que debe seguir. Las rutas de ese archivo son relativas al propio archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes, añadirás reglas para los comentarios de documentación TSDoc y los encabezados de archivo.

## Añade un estándar nuevo del repositorio

El siguiente paso es la única edición que realizarás aquí: añadir una regla global que indique que la documentación debe residir en el código mediante comentarios TSDoc y un encabezado a nivel de archivo. Cloud agent utilizará esta orientación al trabajar en las incidencias que le asignes más adelante.

Antes de editar, prepara una rama (cloud agent leerá tus instrucciones desde la rama a la que apunte la incidencia, pero puedes confirmar tus cambios con claridad):

1. Desde el terminal del Codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos señalado antes, `.github/copilot-instructions.md` proporciona información a nivel de proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting requirements**, que debería estar cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero todavía no incluye una regla sobre documentación dentro del código.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de archivo y comentarios de documentación TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse en el repositorio (`.github/copilot-instructions.md`) para orientación global o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de comentarios de documentación que acabas de añadir.

## Confirma, envía y fusiona la actualización de instrucciones

Cloud agent lee los archivos de instrucciones de la rama a la que apunte la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot creará una rama desde `main`, así que los cambios de instrucciones deben estar en `main` para que cloud agent los tenga en cuenta.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una pull request desde `custom-instructions-cloud` hacia `main` en github.com y fusiónala. Cloud agent leerá estas instrucciones al trabajar en las incidencias que asignes en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar los cambios directamente en `main`. El paso con la rama se incluye para reproducir la forma de trabajar en un proyecto real.

## Resumen y próximos pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las pull requests que cloud agent genere durante el resto de este recorrido.

A continuación, [asignarás tu primera incidencia a GitHub Copilot cloud agent][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot: una colección de archivos de instrucciones][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
