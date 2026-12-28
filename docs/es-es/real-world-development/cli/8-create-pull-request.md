---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones y la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ahora los revisarás en conjunto y abrirás una solicitud de incorporación de cambios. Combinaste tú mismo la PR de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la función, las instrucciones, la actualización de la habilidad y el agente QA en varias PR. Para simplificar el taller, todo el flujo de filtrado y calidad está en una sola conversación y rama y se incluirá en esta PR.

En esta lección:

- Aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación.
- Inspeccionarás todos los cambios de la función y las pruebas de verificación.
- Crearás la PR del filtrado.
- Activarás Agent Merge después de la revisión y confirmarás que se ha combinado la PR.

## Escenario

Durante el trabajo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el resto del trabajo de la PR, pero la autorización de combinación debe seguir bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios. Cuando lo activas, Copilot resuelve los bloqueos de la PR —por ejemplo, corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y vuelve a establecer la base— y activa la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de ese proceso. Revisa el trabajo y confirma que está listo antes de activarlo.

## Deja que Agent Merge gestione la PR

1. Vuelve al Codespace.
2. Escribe `/agent` para abrir el diálogo del agente.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua de la PR y, cuando todo termine correctamente, la combinará.
7. Comprueba que Copilot muestre un mensaje similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, lee el motivo y, si el repositorio lo permite, realiza manualmente la combinación revisada.

## Resumen y siguientes pasos

Has automatizado varias partes del desarrollo: la generación de código, las pruebas, la validación y ahora el proceso de la solicitud de incorporación de cambios. En concreto:

- Aprendiste qué es Agent Merge y cómo automatiza el ciclo de combinación.
- Inspeccionaste los cambios de la función y las pruebas de verificación.
- Creaste la PR del filtrado.
- Activaste Agent Merge después de la revisión y confirmaste que la PR se combinó.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto y los modelos, compartir contenido y delegar trabajo opcionalmente en la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
