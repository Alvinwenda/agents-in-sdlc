---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas; después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de las instrucciones y la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora los revisarás juntos y abrirás una solicitud de incorporación de cambios. Combinaste personalmente la PR de valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de las instrucciones y de la habilidad y el agente QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama; todo ese trabajo se incluirá en esta PR.

En esta lección:

- Aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación.
- Revisarás la PR completa de la función y las pruebas de verificación.
- Autorizarás Agent Merge solo después de revisar los cambios y confirmarás que la PR se ha combinado.

## Escenario

Durante el flujo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo restante de la PR y, al mismo tiempo, mantener la autorización para combinar bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al habilitarlo, la sesión de la aplicación lee la solicitud y resuelve los bloqueos: corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y reorganiza la base cuando hace falta. La combina en cuanto GitHub lo permite. Se ejecuta en segundo plano, continúa después de reiniciar la aplicación y se desactiva cuando la solicitud se combina.

Hasta ahora has seleccionado **Merge pull request** personalmente. Agent Merge puede asumir esa responsabilidad, pero sigue necesitando tu autorización explícita para editar código y combinar la PR. Antes de conceder el permiso para combinar, revisa las acciones permitidas y el trabajo.

## Deja que Agent Merge gestione la PR

Cuando hayas creado y revisado el código, deja que Agent Merge gestione el proceso de la PR.

1. Usa el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no lo inicia por sí solo.

El proceso de Agent Merge se inicia y:

- Crea la solicitud de incorporación de cambios con un título y una descripción.
- Si la sesión se inició desde una incidencia, la incluye en el cuerpo de la descripción.
- Reorganiza la base o resuelve posibles conflictos con la rama de destino.
- Supervisa CI para confirmar que se superen todas las comprobaciones.
- Supervisa los comentarios de otros desarrolladores y de la revisión de código de Copilot, y aplica los cambios necesarios para resolverlos.
- Puede combinar automáticamente la PR cuando todo se haya completado correctamente.

También permitirás a Agent Merge combinar la PR cuando se superen todas las comprobaciones.

5. Revisa el diff de la PR y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que esté marcada la opción **Merge pull request**.
8. Pide explícitamente al agente que combine la solicitud:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los bloqueos que se indiquen. Antes de continuar, confirma que el estado de la PR sea **Merged**; habilitar el permiso de combinación o tener un agente en ejecución no confirma que el proceso haya terminado.

> [!IMPORTANT]
> Agent Merge no evita las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y pasos siguientes

Has automatizado varias partes del desarrollo, como la generación de código, las pruebas y la validación, y ahora el proceso de la PR. En concreto:

- Aprendiste qué es Agent Merge y cómo automatiza el ciclo de combinación.
- Revisaste la PR completa de la función y las pruebas de verificación.
- Autorizaste Agent Merge solo después de revisar el trabajo y confirmaste que la PR se había combinado.

A continuación, [utilizarás un lienzo existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de inspeccionar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
