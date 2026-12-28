---
title: "Lección 4 - Guía a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe hacerse de una forma concreta, asegúrate de que Copilot pueda acceder a esa directriz. Los [archivos de instrucciones][instruction-files] explican no solo *qué* código quieres, sino también *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que utilizó Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- Explorarás cómo llegan al agente las instrucciones del repositorio y los archivos aplicables a rutas concretas.
- Actualizarás el archivo de instrucciones para que se sigan los estándares de programación.
- Observarás el impacto de los archivos de instrucciones en el código.

## Escenario

Tailspin Toys tiene varias directrices para las prácticas de desarrollo:

- Los comentarios deben explicar la intención y las decisiones no evidentes, no repetir lo que ya dice el código.
- Las funciones exportadas de `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista.
- Los componentes Astro reutilizables deben documentar sus contratos `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Se deben conservar las directrices existentes de formato y lint.

Con los archivos de instrucciones, proporcionarás a Copilot la información necesaria para que siga estas prácticas.

## Archivos de instrucciones

Las instrucciones personalizadas proporcionan contexto y preferencias para que Copilot entienda mejor tu estilo de programación y tus requisitos. Puedes especificar convenciones, bibliotecas e incluso los tipos de comentarios que prefieres. Hay dos tipos de archivos:

- `.github/copilot-instructions.md` se envía a Copilot en todas las solicitudes del repositorio y contiene información general relevante para la mayoría de las tareas.
- `.github/instructions/*.instructions.md` proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> La compatibilidad con otros formatos y entornos varía. Consulta la [referencia de compatibilidad con instrucciones personalizadas][custom-instructions-support] antes de depender de un formato específico.

## Explora los archivos de instrucciones personalizadas del proyecto

El proyecto de ejemplo incluye archivos de instrucciones que puedes revisar antes de hacer cambios.

1. Vuelve al Codespace.
2. En el editor de Codespaces (no en el terminal), abre `.github/copilot-instructions.md`.
3. Explora la descripción del proyecto y sus directrices de programación. Se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora las instrucciones para Astro, la capa de datos Drizzle, las pruebas y otros temas.
5. Abre `.github/instructions/unit-tests.instructions.md` y fíjate en el campo `applyTo`, que establece el patrón glob para los archivos a los que se aplica.
6. Abre `.github/instructions/drizzle.instructions.md` y observa los enlaces a otros archivos de instrucciones y a archivos del proyecto. Así puedes reutilizar instrucciones y ejemplos en archivos más pequeños.

## Actualiza las instrucciones para seguir las directrices del equipo

Los archivos existentes son un buen comienzo, pero falta una regla. Actualizarás `copilot-instructions.md` para que el nuevo código TypeScript incluya comentarios TSDoc.

1. En `.github/copilot-instructions.md`, busca la sección **Code formatting guidance**, aproximadamente en la línea 35.
2. Añade este elemento al final de la lista:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Aplica las instrucciones actualizadas

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar el cambio, sal y reanuda la conversación de filtrado para que Copilot cargue las nuevas directrices sin perder el contexto de la función.

1. Si la conversación de filtrado sigue abierta, escribe `/exit`. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio, en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si aparece un aviso, selecciona la conversación de filtrado y confirma que está activa la rama `game-filters-cli`.
3. Pide a Copilot que aplique las instrucciones actualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Escribe `/diff` y revisa los archivos TypeScript modificados. Fíjate en los comentarios TSDoc nuevos y confirma que describen el código correctamente.

## Resumen y siguientes pasos

Has explorado cómo Copilot CLI carga el contexto de los archivos de instrucciones y has aplicado un nuevo estándar a la función. En concreto:

- Exploraste las instrucciones del repositorio y las instrucciones aplicables a rutas concretas.
- Actualizaste el archivo de instrucciones para que se siguieran los estándares de programación.
- Observaste el impacto de las instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para que las comprobaciones y las pruebas se ejecuten de forma uniforme.

## Recursos

- [Añadir instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad con instrucciones personalizadas][custom-instructions-support]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
