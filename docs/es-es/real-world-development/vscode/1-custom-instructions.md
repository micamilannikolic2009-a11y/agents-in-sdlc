---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una manera determinada, o Copilot debe conocer información de fondo, hay que asegurarse de que ese contexto esté disponible. Existen varias formas de compartir contexto específico con Copilot; una de las principales son los [archivos de instrucciones][instruction-files], que proporcionan orientación sobre la generación de código.

En este ejercicio vas a:

- explorar cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones con alcance por ruta;
- generar el primer conjunto de datos para el filtrado (un ayudante de editoriales) con las instrucciones *actuales*;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar la misma petición y observar cómo el código generado adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y el conjunto de filtrado en `main`, para que Copilot pueda utilizar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede desviarse de algunos estándares definidos. Copilot no es determinista. El objetivo de este ejercicio es observar la *tendencia* de cambio de comportamiento después de actualizar las instrucciones, no obtener una coincidencia carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y una apariencia moderna.
- La documentación debe añadirse al código mediante comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su propósito.

Mediante los archivos de instrucciones te asegurarás de que Copilot disponga de la información necesaria para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función permite orientar a Copilot para obtener sugerencias y fragmentos de código más relevantes. Puedes especificar convenciones de programación preferidas, bibliotecas e incluso los tipos de comentarios que te gustaría incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos según el contexto de la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot para **cada** petición del repositorio. Debe contener información a nivel de proyecto, como una descripción general de lo que se está creando, las mejores prácticas y orientación global.
- `.github/instructions/*.instructions.md`, que pueden crear instrucciones específicas para tipos de archivo o tareas concretas.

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
> Copilot también puede ayudar a generar archivos de instrucciones. Cada superficie lo expone de manera diferente: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI.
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
6. Finalmente, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones, como `unit-tests.instructions.md`, y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones grandes en archivos reutilizables más pequeños y orientar a Copilot hacia ejemplos que debe seguir.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes, añadirás reglas para los comentarios de documentación TSDoc y los encabezados de archivo.

## Crea una rama para los cambios

Vamos a seguir algunas buenas prácticas y crear una rama para los cambios.

1. Vuelve a tu Codespace desde el ejercicio anterior.
2. Abre un terminal nuevo pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat *antes* de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de iniciar los ejercicios siguientes, vuelve a tu Codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección del modo y del modelo puede variar según el ejercicio: cada paso lo indicará cuando corresponda.

Para ver el efecto de las instrucciones personalizadas, empieza enviando una petición con el archivo de instrucciones actual. Después lo actualizarás y volverás a enviar la misma petición para observar la diferencia.

1. Cierra las pestañas del editor abiertas anteriormente para que Copilot solo tenga en cuenta el contexto que quieres.
2. Abre `src/lib/publishers.ts`, para que Copilot sepa dónde debe quedar el ayudante.
3. Selecciona **Agent** en la lista de agentes de la vista de Chat para que Copilot pueda aplicar cambios en los archivos.

   ![Captura del selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la siguiente petición:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica las actualizaciones de código, normalmente en el archivo del ayudante y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de la capa de datos en `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Observa que el código propuesto **no incluye** comentarios TSDoc ni un encabezado a nivel de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, existe la posibilidad de que añada comentarios de documentación aunque no se lo hayas indicado. Si ocurre, no pasa nada: el objetivo sigue siendo observar la mejora de *consistencia* después de actualizar las instrucciones.

## Añade un nuevo estándar del repositorio

Como hemos indicado antes, `.github/copilot-instructions.md` proporciona información a nivel de proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación estén documentados para mejorar las sugerencias de código.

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

## Vuelve a ejecutar la petición y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el contexto.
2. Haz clic de nuevo en `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía la **misma petición** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto empieza ahora con un bloque de comentarios similar a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editoriales para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para recuperar información de editoriales de la base de datos.
    */
   ```

5. Observa que la función propuesta incluye ahora un comentario TSDoc similar a:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su id y nombre.
    *
    * @param db - El cliente de base de datos Drizzle.
    * @returns Una promesa que resuelve con una matriz de objetos de editorial.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que la siguiente lección utilizará como base.

## Confirma las instrucciones y envía la rama

Los archivos de instrucciones son como cualquier otro recurso del repositorio: se gestionan con el mismo enfoque de control de código fuente que utilizarías con cualquier otro elemento. Por ello, vamos a confirmar y enviar la rama a nuestro repositorio.

1. Abre una ventana nueva del terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Desde el terminal, confirma que están presentes la actualización de las instrucciones y los cambios del ayudante ejecutando:

   ```bash
   git status
   ```

3. Desde el terminal, prepara y confirma la actualización de las instrucciones y todos los archivos que Copilot haya cambiado para crear la base del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra actualizaciones adicionales de apoyo (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Desde el terminal, envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y fusiona una pull request

Después de enviar la rama, vamos a crear una pull request y vincularla a la incidencia de actualización de archivos de instrucciones de tu backlog. Podríamos hacerlo manualmente, pero Copilot puede hacerlo por nosotros mediante las herramientas de GitHub que ya están conectadas a tu proyecto. Vamos a pedir a Copilot que encuentre la incidencia, cree la PR desde la rama actual indicando que la PR cierra esa incidencia y que también hemos añadido la base del ayudante de editoriales para el trabajo futuro de filtrado.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actúa en GitHub por ti. La plantilla del proyecto ya integra las herramientas de GitHub en tu espacio de trabajo, así que no hay que configurarlas. La primera vez que Copilot utilice una de ellas, VS Code puede pedirte que inicies sesión en GitHub. Sigue las indicaciones y permite el acceso.

1. Abre Copilot Chat dentro de tu Codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista de Copilot Chat y asegúrate de que **Agent** está seleccionado en el selector de agentes.
3. Pide a Copilot que encuentre la incidencia relacionada con la actualización de los archivos de instrucciones y cree una PR desde la rama actual que describa tanto la actualización de las instrucciones como la nueva base del ayudante de editoriales:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot empezará a buscar la incidencia y a crear la PR.
5. Cuando se te pida **Allow** para permitir que Copilot realice acciones de GitHub en tu nombre, revisa el comando y selecciona **Allow** según corresponda.
6. Cuando la PR esté creada, pide a Copilot que la fusione y que haga volver tu rama a main con la siguiente petición:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se te pida **Allow** para permitir que Copilot realice acciones de GitHub y ejecute comandos de terminal, revisa las acciones y selecciona **Allow** según corresponda.

Ya has creado y fusionado una pull request con la ayuda de GitHub Copilot.

## Resumen y próximos pasos

Has explorado cómo Copilot recoge el contexto de los archivos de instrucciones y después has utilizado Copilot Chat en VS Code para:

- enviar una petición de generación de código y observar qué produce con las instrucciones *existentes*;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar la petición y observar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de las instrucciones y la base del ayudante en `main` para que la siguiente lección pueda aprovecharlas.

A continuación, pondrás esas instrucciones a trabajar en el [modo agente][next-lesson] mientras Copilot añade una nueva funcionalidad en todo el código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: una colección de archivos de instrucciones][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://awesome-copilot.github.com/
