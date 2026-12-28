---
title: "Lección 1 - Instala la aplicación GitHub Copilot"
description: "Instala la aplicación GitHub Copilot, conecta el repositorio que has creado desde la plantilla, conoce el espacio de trabajo y prueba un chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot][about-copilot-app]** es una aplicación de escritorio para el desarrollo dirigido por agentes. Se basa en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, las ramas y las canalizaciones de CI funcionan sin configuración adicional. Está diseñada para flujos de trabajo en los que diriges varios agentes en paralelo, cada uno en su propio espacio de trabajo aislado, en vez de hacer todo el trabajo por tu cuenta y automatizar las tareas repetitivas. Ya tienes Node.js instalado y una copia del proyecto; ahora instalarás la aplicación y conectarás el repositorio.

En esta lección:

- Instalarás la aplicación GitHub Copilot e iniciarás sesión.
- Añadirás el proyecto a la aplicación desde su repositorio de GitHub.
- Conocerás el espacio de trabajo y el backlog creado por la plantilla.
- Probarás un chat rápido para aprender más sobre la aplicación.

## Escenario

Tu equipo está adoptando agentes de IA para abordar un backlog creciente. La aplicación Copilot te ofrece un lugar desde el que dirigir el trabajo: elegir incidencias, ejecutar agentes, revisar cambios y combinar solicitudes de incorporación de cambios. En esta lección instalarás y conectarás la aplicación y aprenderás a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Se necesita un plan de Copilot válido: Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instala y configura la aplicación GitHub Copilot

La aplicación GitHub Copilot está disponible para Windows, macOS y Linux. Instálala, autentícate y añade el repositorio Tailspin Toys.

1. En un navegador, abre la [página de la aplicación GitHub Copilot][download-app].
2. Descarga la aplicación para tu plataforma e instálala siguiendo las instrucciones de la página.
3. Abre la aplicación.
4. Selecciona **Sign in to GitHub** y sigue las indicaciones para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si utilizas GitHub Enterprise Cloud con residencia de datos, selecciona **GitHub Enterprise Cloud** e introduce el nombre de host `*.ghe.com` cuando se solicite.

   Si utilizas GitHub Enterprise Server, completa primero la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las indicaciones para autorizar la aplicación en el navegador, como se describe en la [guía de inicio de sesión de Enterprise Server][ghes-sign-in].

5. Si durante la incorporación se ofrece la selección de repositorios, selecciona el repositorio Tailspin Toys que creaste desde la plantilla. También puedes omitir este paso y añadir el proyecto después.
6. Cuando se te solicite, elige un tema y termina la incorporación.
7. Busca el repositorio en **Sessions**, en la barra lateral. Si ya aparece, no hace falta añadirlo otra vez.
8. Si todavía no está conectado, selecciona **+** junto a **Sessions** para crear una sesión y, después, **Add GitHub repository**. Utiliza el propietario y el nombre del repositorio que anotaste en los requisitos previos.
9. Confirma que el repositorio aparece en la barra lateral. En el diseño utilizado aquí, las carpetas de repositorio, como `tailspin-toys`, se agrupan bajo **Sessions**, con las sesiones individuales debajo de cada repositorio.

## Conoce el espacio de trabajo

Con el proyecto conectado, dedica un momento a conocer el espacio de trabajo. La barra lateral agrupa el contenido en varias áreas:

- **New**: inicia una sesión nueva de chat con Copilot.
- **Pull requests**: consulta tus solicitudes de incorporación de cambios mediante la integración nativa de GitHub. Puedes explorarlas y filtrarlas, comprobar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: consulta, explora y filtra tus incidencias e inicia una sesión a partir de ellas.
- **Automations**: tareas de agente guardadas que se ejecutan según una programación o a petición. Son útiles para gestionar listas de tareas, realizar el mantenimiento periódico del proyecto o delegar otras tareas repetitivas. En el repaso se mencionan como siguiente paso, no como otro ejercicio del taller.
- **Customize**: añade funciones a la aplicación Copilot mediante servidores MCP, plugins, habilidades y otros componentes. Lo utilizarás para configurar Playwright MCP.
- **Chats**: conversaciones ligeras para preguntas y lluvias de ideas que no necesitan rama ni espacio de trabajo propios. Esta sección aparece después de iniciar el primer chat. Si aún no está visible, selecciona **+** junto a **Sessions** para empezar uno.
- **Sessions**: agrupa las carpetas de repositorio y sus sesiones de agente. Selecciona el nombre del repositorio, como `tailspin-toys`, para abrir su vista, o selecciona una sesión debajo del repositorio para volver a esa conversación. Cada sesión utiliza un espacio de trabajo aislado, así que puedes ejecutar varias a la vez sin que sus cambios entren en conflicto. Iniciarás tu primera sesión al añadir las valoraciones por estrellas.

Durante el taller conocerás estas áreas del espacio de trabajo.

> [!TIP]
> Si tienes dudas, pregunta a Copilot. Si no sabes cómo hacer algo o si es posible, puedes pedirle que te oriente.

### Encuentra el backlog inicial

Tailspin Toys también tiene trabajo pendiente. Explora las incidencias que se crearon al generar el repositorio desde la plantilla.

1. En **Sessions**, selecciona la carpeta del repositorio Tailspin Toys, no una sesión individual que aparezca debajo. Después, selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por su título, sin dar por hecho el número:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia para leer sus detalles. Cada incidencia también permite iniciar una sesión de agente. Después de realizar un primer cambio rápido, partirás de la incidencia de filtrado.

> [!NOTE]
> Las listas de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo elementos de los repositorios que has añadido a la aplicación Copilot. Para ver elementos de otros repositorios, añádelos a la aplicación.

## Prueba un chat rápido

Una buena forma de conocer la aplicación es preguntarle por la propia aplicación. Un **chat rápido** permite hacer una pregunta o intercambiar ideas sin crear una rama ni un worktree, por lo que es ideal para una consulta breve que no necesita una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir un chat nuevo. Si **Chats** aún no aparece, selecciona **+** junto a **Sessions** para empezar tu primer chat; después aparecerá la sección **Chats**.
2. Pregunta a la aplicación cómo funcionan sus sesiones:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Lee la respuesta en la vista de conversación. Verás que cada sesión se ejecuta en su propio worktree de Git aislado, lo que permite ejecutar varios agentes en paralelo sin que sus cambios entren en conflicto. Puedes continuar la conversación o iniciar un chat nuevo en cualquier momento.

## Resumen y siguientes pasos

Has instalado la aplicación GitHub Copilot, conectado el proyecto y explorado el espacio de trabajo. Has aprendido a:

- Instalar la aplicación e iniciar sesión en GitHub.
- Añadir un proyecto desde su repositorio de GitHub.
- Conocer el espacio de trabajo y localizar el backlog en **Issues**.
- Utilizar un chat rápido para formular una pregunta breve.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] y la utilizarás para mostrar las valoraciones por estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
