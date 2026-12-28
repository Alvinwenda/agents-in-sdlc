---
title: "Lección 1 - Instalar GitHub Copilot CLI"
description: "Instala y autentica Copilot CLI en tu Codespace, conoce sus funciones y localiza la incidencia de filtrado creada en la plantilla."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] es un asistente de programación con agentes que se ejecuta en el terminal. Permite explorar bases de código, generar código, ejecutar comandos e interactuar con herramientas externas, todo desde la línea de comandos. Así puedes delegar tareas, solicitar cambios y mantener la concentración. Primero instalarás la herramienta, algo que puedes hacer con herramientas que ya conoces.

En esta lección:

- Instalarás GitHub Copilot CLI con npm.
- Te autenticarás con tu cuenta de GitHub.
- Darás acceso al repositorio del taller y probarás una conversación rápida.
- Localizarás la incidencia de filtrado con el servidor GitHub MCP integrado.

## Escenario

Tu equipo empieza a utilizar agentes de IA para abordar un backlog creciente. Copilot CLI integra estas capacidades en el terminal, que ya utilizan muchos desarrolladores. En esta lección instalarás y autenticarás la herramienta para poder utilizarla durante el resto del taller.

## Instala Copilot CLI

Puedes instalar Copilot CLI con [npm][install-cli], WinGet o Homebrew. GitHub Codespaces ya incluye Node.js, así que utilizarás npm.

1. Vuelve al Codespace y abre un terminal.
2. Comprueba que Node.js esté instalado y cumpla el requisito de versión:

   ```bash
   node --version
   ```

   Debe mostrar la versión 24 o posterior.

3. Instala Copilot CLI globalmente:

   ```bash
   npm install -g @github/copilot
   ```

4. Comprueba la instalación:

   ```bash
   copilot --version
   ```

   Debería aparecer el número de versión.

## Autentícate con GitHub

La primera vez que inicies Copilot CLI, te pedirá que te autentiques con tu cuenta de GitHub.

1. Inicia Copilot CLI:

   ```bash
   copilot
   ```

2. Si se solicita, sigue las instrucciones del código de dispositivo para autenticarte y autorizar Copilot CLI.
3. Copilot CLI mostrará este mensaje:

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. Confirma que la ruta corresponda al repositorio Tailspin Toys y responde afirmativamente seleccionando **Sí y recordar esta carpeta para futuras sesiones**.

> [!NOTE]
> Es posible que ya estés autenticado mediante la sesión de GitHub del Codespace. Si Copilot CLI se inicia sin pedir autenticación, puedes continuar.

## Familiarízate con la herramienta

Los comandos que escribes en la línea de comandos normal se ejecutan directamente en el Codespace. Cuando Copilot CLI está en ejecución, el lenguaje natural se envía al agente y los comandos de barra controlan la conversación.

1. Escribe `/model`, utiliza las flechas para seleccionar **Auto**, pulsa <kbd>Enter</kbd> y vuelve a pulsar <kbd>Enter</kbd> para confirmar.
2. Escribe `/help` para consultar los comandos disponibles en la versión instalada y pulsa <kbd>Esc</kbd> para cerrar la ayuda.
3. Haz una pregunta sencilla para confirmar que todo funciona:

   ```plaintext
   What are the key files in this project?
   ```

4. Lee la respuesta y observa cómo Copilot explora el repositorio antes de responder.
5. Escribe `/mcp list` y confirma que el servidor GitHub MCP integrado esté disponible.
6. Pide a Copilot que busque la incidencia de filtrado:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. Abre la URL y lee la incidencia. La utilizarás después de hacer un primer cambio rápido.

> [!TIP]
> Una sesión normal de Copilot CLI utiliza la rama que está activa en el terminal; no crea automáticamente un worktree. Crearás una rama de funcionalidad antes de cada cambio.

## Utiliza el atajo del taller

Normalmente Copilot CLI pide autorización antes de usar herramientas que exceden los permisos establecidos. Para este taller, lo volverás a iniciar con `--yolo`, un atajo aprobado por quien lo utiliza que elimina esos avisos de autorización dentro del Codespace y permite centrarse en los ejercicios.

> [!CAUTION]
> `--yolo` habilita permisos automáticos completos (`--allow-all-tools`, `--allow-all-paths` y `--allow-all-urls`). Úsalo solo en un entorno aislado, como un Codespace o una máquina virtual, y no lo configures como alias predeterminado para el desarrollo diario. Consulta [Permitir y denegar el uso de herramientas][allow-all-warning] para obtener más información.

En este taller, `--enable-all-github-mcp-tools` habilita las herramientas MCP de GitHub, tanto de lectura como de escritura, que utilizarás más adelante para trabajar con incidencias y solicitudes de incorporación de cambios. El Codespace limita el acceso al equipo local, pero los recursos de GitHub autenticados siguen siendo reales. Revisa los cambios antes de publicarlos o combinarlos.

1. Sal de Copilot CLI con `/exit`.
2. Vuelve a iniciarlo desde la raíz del repositorio:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Haz otra pregunta rápida sobre el proyecto para confirmar que funciona y, después, sal con `/exit`.

Copilot guarda las conversaciones automáticamente. Más adelante, después de modificar las instrucciones o añadir un agente, utilizarás `copilot --resume` para volver a la misma conversación y rama.

## Resumen y siguientes pasos

En esta lección:

- Instalaste GitHub Copilot CLI con npm.
- Te autenticaste con tu cuenta de GitHub.
- Diste acceso al repositorio del taller y probaste una conversación rápida.
- Localizaste la incidencia de filtrado con el servidor GitHub MCP integrado.

A continuación, [realizarás tu primer cambio específico][next-lesson] y utilizarás Copilot CLI para mostrar la valoración por estrellas en las tarjetas.

## Recursos

- [Instalar GitHub Copilot CLI][install-cli]
- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
