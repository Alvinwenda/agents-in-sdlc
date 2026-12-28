---
title: "Ejercicio 2 - Añade funciones con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios más sencillos en una aplicación suelen requerir modificar varios archivos y ejecutar tareas como las pruebas. El trabajo típico de un desarrollador implica localizar los archivos pertinentes, hacer los cambios, ejecutar las pruebas, depurar, detectar el archivo que falta y volver a modificar el código. El proceso puede alargarse.

El modo agente de Copilot puede ayudarte con este trabajo.

El modo agente de Copilot funciona con autonomía en el IDE. Primero explora la estructura del proyecto, aplica los cambios necesarios, ejecuta tareas como las pruebas y corrige los errores que encuentra. En este ejercicio utilizarás el modo agente para añadir funciones al sitio.

> [!NOTE]
> Aunque sus nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en el IDE y permite iterar rápidamente. El agente en la nube trabaja de forma asíncrona, como un miembro del equipo, y se comunica contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- Utilizar el modo agente de Copilot para explorar el proyecto y localizar los archivos pertinentes.
- Implementar funciones en la interfaz y la capa de datos.
- Revisar los cambios y las pruebas generados antes de combinarlos en el código.

## Escenario

Como el catálogo de juegos crece, quieres permitir que las personas filtren los resultados por categoría y editorial. En el ejercicio anterior añadiste un helper para las editoriales. Ahora completarás el resto del trabajo de la capa de datos, la interfaz y las pruebas con el modo agente de Copilot.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio para conocer su funcionamiento actual.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite consultar juegos y sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM desde el frontmatter; no hay una API backend independiente ni un framework de interfaz en el cliente. Los helpers reutilizables de acceso a datos están en `src/lib/`, y la interactividad se implementa con scripts Astro pequeños y acotados que utilizan las API estándar del DOM.

### Inicia el sitio web

El proyecto incluye la tarea `npm run dev`, que inicia el único servidor de desarrollo Astro. Sigue estos pasos en el Codespace:

1. Vuelve al Codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal nuevo en Codespaces con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, verás un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo que pregunta si quieres abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona en el terminal la dirección del servidor Astro, `http://localhost:4321`.

> [!NOTE]
> En Codespaces, al seleccionar un enlace `localhost` desde el terminal se redirige automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado al servidor que se ejecuta en el Codespace.

### Explora el sitio

Las funciones principales del sitio son:

- **Página de inicio**: muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información, como el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de continuar, vuelve al Codespace, abre el panel Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; los pasos correspondientes lo indicarán.

El sitio ya funciona, pero queremos añadir nuevas capacidades. Empieza por consultar el backlog. La plantilla del proyecto ya creó incidencias; pide a Copilot que te las muestre.

1. En el menú de agentes de la vista Chat, selecciona **Agent**. El agente planifica y aplica cambios en varios archivos, ejecuta comandos del terminal e invoca herramientas.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Los autores no recomiendan un modelo concreto. Utilizamos Claude Sonnet 4.5 al crear el taller y lo incluimos para que los resultados sean relativamente uniformes. Los modelos de lenguaje grande son probabilísticos, por lo que las sugerencias pueden diferir de las que se muestran aquí. Es normal.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos de lenguaje grande, Copilot quizá utilice otro comando MCP, pero debería completar la tarea.

3. Envía a Copilot este prompt para consultar las incidencias:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que enumera las incidencias.
5. Revisa la lista generada.

Observa que Copilot ha priorizado las incidencias según cuáles cree que serán más útiles para las personas usuarias.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que le proporcionará contexto. Utilizarás las instrucciones de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explican cómo añadir funciones al sitio.

1. En el Codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa las directrices generales, que incluyen:
   - Un resumen de la arquitectura.
   - Principios de diseño de componentes, facilidad de prueba y accesibilidad.
   - Enlaces a instrucciones para distintos tipos de archivo, como Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones. Así puedes reutilizar contenido, dividir conjuntos complejos de instrucciones y proporcionar ejemplos y plantillas.

## Implementa el filtrado

Para completar el filtrado, hay que hacer al menos tres cambios:

- Añadir o perfeccionar la lógica de filtrado de `src/lib/`.
- Añadir o actualizar las pruebas del comportamiento del filtrado.
- Actualizar la página de lista de juegos para incorporar los controles de filtrado.

Además, las pruebas deben superarse antes de combinar los cambios. El modo agente de Copilot puede encargarse de estas tareas.

1. Continúa en la conversación actual o selecciona **New Chat** para iniciar otra.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Captura que muestra cómo seleccionar el archivo de instrucciones UI](../../../_images/ex3-select-instructions-file.png)

3. Comprueba que **Agent** siga seleccionado en el menú de agentes de la vista Chat.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Comprueba que siga seleccionado **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad de acuerdo con la incidencia del backlog:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos pertinentes. Debería encontrar tanto los helpers de acceso a datos y la interfaz como las pruebas. Después modificará los archivos y ejecutará las pruebas.

   ![Captura que muestra a Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot explorará el proyecto, modificará archivos y ejecutará pruebas. Según la complejidad de la tarea y del código, el proceso puede tardar unos minutos. Mientras trabaja, es posible que aparezcan los botones **Keep** y **Undo** en el editor. Cuando termine, se mostrarán para todos los cambios; no hace falta seleccionarlos mientras el agente siga trabajando.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura de un cuadro de diálogo de Copilot Chat que pide permiso para ejecutar las pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas e incluso fallos temporales en las pruebas. Copilot itera entre la generación de código y las pruebas hasta completar la tarea y no detectar errores.

   ![Captura de una sesión de Copilot Chat completa con el modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado y busca posibles problemas.

> [!CAUTION]
> Revisa siempre el código que generan Copilot y otras herramientas de IA.

10. Vuelve al navegador donde se está ejecutando el sitio y prueba la nueva función.
11. Cuando hayas comprobado que funciona y revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y siguientes pasos

Has utilizado el modo agente de GitHub Copilot para añadir funciones al sitio de Tailspin Toys. Has aprendido a:

- Implementar funciones en la interfaz y la capa de datos.
- Explorar el proyecto y localizar archivos pertinentes.
- Revisar los cambios y las pruebas antes de combinarlos.

A continuación, [probarás la función con el servidor Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementa la paginación

Cuando la lista de juegos crezca, necesitarás paginación. Utiliza lo aprendido para pedir a Copilot que la implemente. Ten en cuenta lo siguiente:

- Sigue las prácticas recomendadas y utiliza los archivos de instrucciones existentes.
- Decide cómo debería funcionar la paginación, por ejemplo, si la persona usuaria puede elegir el tamaño de página o si este se fija de antemano.
- Incluye en el prompt las directrices necesarias para implementar el comportamiento deseado.
- Puede que tengas que iterar, pedir cambios y proporcionar contexto. Es lo normal al trabajar con Copilot.

## Recursos

- [Modos de Copilot: ask, edit y agent, y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
