---
slug: es-es/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** integra GitHub Copilot en el editor de código que ya utilizas. En Visual Studio Code y GitHub Codespaces, trabajarás con Copilot Chat en modo agente, conectarás herramientas externas mediante MCP y usarás agentes personalizados sin salir del IDE, desde el que Copilot puede acceder a tus archivos, el terminal y los problemas.

Empezarás añadiendo instrucciones personalizadas y comprobando cómo las sigue Copilot. Después, usarás el modo agente para crear una función de filtrado que abarque la interfaz, la capa de datos y las pruebas. A continuación, conectarás el servidor Playwright MCP y dejarás que Copilot use un navegador para probar la función antes de abrir una solicitud de incorporación de cambios. Por último, revisarás y utilizarás un agente personalizado para tareas de accesibilidad y supervisarás, orientarás e iterarás sobre los cambios de Copilot, todo ello sin salir del editor.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y Codespace |
| [1. Instrucciones personalizadas][ex1] | Contexto | Añade instrucciones personalizadas en VS Code y comprueba que Copilot las sigue |
| [2. Modo agente][ex2] | Generación de código | Crea una función de filtrado con el modo agente |
| [3. MCP con Playwright][ex3] | Herramientas externas | Prueba la función en un navegador con el servidor Playwright MCP |
| [4. Agentes personalizados][ex4] | Agentes especializados | Revisa y usa agentes personalizados |
| [5. Gestión de agentes][ex5] | Supervisión | Supervisa y orienta las sesiones de agentes |
| [6. Iteración][ex6] | Revisión | Revisa localmente el trabajo de Copilot y decide los siguientes pasos |
| [Opcional: incorpora Foundry][foundry-toolkit] | Agentes de IA | Prepara un modelo, despliega un agente y conéctalo al sitio en tres módulos con VS Code y Foundry Toolkit |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Acceso a GitHub Codespaces

> [!TIP]
> ¿No tienes un plan de pago? El alumnado con condición verificada puede obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que podrás completar todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students
## Primeros pasos

**[Empieza por el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
