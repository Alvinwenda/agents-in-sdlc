---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando utilizas el modo agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como trabaja en tu equipo en tiempo real, Copilot Chat de VS Code muestra las llamadas a herramientas y las ediciones a medida que ocurren. Puedes revisar cada diff, aceptar o rechazar cambios concretos y orientar la conversación con prompts de seguimiento sin salir del editor.

En este ejercicio:

- Supervisarás en tiempo real el trabajo del agente de accesibilidad.
- Revisarás y aceptarás las ediciones propuestas.
- Orientarás la sesión para añadir un control de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un control de modo claro para las personas que prefieren un tema menos oscuro. En vez de empezar otra conversación, orientarás la sesión existente para ampliar el trabajo.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra cada paso que realiza el agente: los archivos que explora, los comandos que ejecuta y las ediciones que propone. Cada cambio aparece en el chat con un diff y los controles **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del Ejercicio 4.
2. Mientras trabaja el agente, desplázate por el chat para ver cada llamada a herramienta y los archivos que lee y modifica, así como los comandos del terminal que solicita ejecutar.
3. Cuando proponga una edición, verás el diff en el chat:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y dejar que el agente lo intente de nuevo.
4. Abre el indicador **Files changed** de la parte superior del chat para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramienta pide permiso, por ejemplo, para ejecutar un comando, el agente se detendrá y mostrará la opción **Allow**. Autoriza solo los comandos que hayas revisado y aceptes.

5. Espera a que el agente termine de implementar el modo de alto contraste. Verás un mensaje final que resume los cambios.

## Pide al agente que añada el modo claro

Cuando el modo de alto contraste esté listo, continuarás en la misma conversación para añadir el control del modo claro. El agente conservará el contexto de su trabajo anterior, incluidos los componentes que modificó, el enfoque de estilos y el patrón de almacenamiento local.

1. Envía este prompt de seguimiento en Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente revisará los cambios existentes y propondrá las adiciones del modo claro.
3. Revisa cada edición nueva y utiliza **Keep** o **Undo**.
4. Si el agente toma una dirección que no quieres, por ejemplo, intenta reorganizar los controles de una forma que no te gusta, detenlo con el botón **Stop** junto al campo de chat y envía un mensaje para aclarar el enfoque.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de cero. Usa prompts de seguimiento para pedir ajustes, como «simplifica el CSS y utiliza variables CSS en lugar de duplicar selectores»; corregir el enfoque, como «no añadas un tercer control, integra el modo claro en el panel de configuración»; o ampliar el alcance, como «añade atajos de teclado para ambos controles».

## Revisa los archivos modificados

Antes de confirmar los cambios, revisa rápidamente todo lo que ha modificado el agente.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos. Debería incluir componentes Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos y revisa los diffs. Confirma que se aplican las directrices de accesibilidad del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios en el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has utilizado el modo agente de Copilot Chat para supervisar y orientar una sesión en curso: revisaste cada edición, aceptaste o rechazaste cambios y enviaste prompts de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección:

- Supervisaste el trabajo del agente en tiempo real.
- Aceptaste o rechazaste ediciones individuales.
- Orientaste la sesión con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad en una solicitud de incorporación de cambios y revisarás el trabajo del agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
