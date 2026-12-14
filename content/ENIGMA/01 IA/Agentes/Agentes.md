---
title: Agentes
---
## Introducción
Un **agente** es un sistema de software autónomo que usa IA para perseguir objetivos, tomar decisiones y ejecutar tareas por sí mismo sin necesitar instrucciones paso a paso. A diferencia de un chatbot básico que solo responde preguntas, un agente **planifica**, usa **herramientas** externas y actúa sobre su entorno.

El **bucle de un agente** es un proceso iterativo mediante el cual entiende un objetivo, planifica cómo alcanzarlo, ejecuta acciones, evalúa los resultados y ajusta su estrategia cuando es necesario. 

```mermaid
flowchart TD
    A["1. ENTIENDE: Interpreta el objetivo"]
    B["2. PLANIFICA: Define los pasos"]
    C["3. ACTÚA: Ejecuta las acciones"]
    D["4. EVALÚA: Comprueba los resultados"]
    E{"¿Ha conseguido el objetivo?"}
    F["5. AJUSTA: Modifica la estrategia"]
    G(["TAREA COMPLETADA"])

    A --> B
    B --> C
    C --> D
    D --> E
    E -- Sí --> G
    E -- No --> F
    F --> B
```

**Un matiz importante:** no todos los agentes implementan estas cinco fases de manera explícita. Es un modelo conceptual para comprender su funcionamiento, no una arquitectura obligatoria.

## Mercado de agentes

### Agentes comerciales (propietarios)
Son productos o plataformas desarrollados por empresas. Normalmente se utilizan mediante una aplicación, una suscripción o una API.

| **Empresa**   | **Producto**      | **Descripción**                                                                                                       |
| --------- | ------------- | ----------------------------------------------------------------------------------------------------------------- |
| OpenAI    | ChatGPT Work  | Agente para investigar, analizar, trabajar con archivos y aplicaciones y producir documentos y otros entregables. |
| OpenAI    | Codex         | Agente especializado en programación, modificación de código y desarrollo.                                        |
| Anthropic | Claude Cowork | Realizar tareas de conocimiento, investigación, análisis y trabajos con archivos.                                 |
| Anthropic | Claude Code   | Agente especializado en programación.                                                                             |


### Plataformas comerciales

| **Empresa** | **Producto**                     | **Tipo**                           | **Descripción**                                                                  |
| ----------- | -------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------- |
| OpenAI      | Workspace Agents                 | Plataforma / Creación de agentes   | Crear agentes compartidos para equipos y organizaciones.                         |
| Anthropic   | Claude Managed Agents            | Infraestructura gestionada         | Infraestructura gestionada para ejecutar agentes de larga duración mediante API. |
| Microsoft   | Copilot Studio                   | Plataforma de desarrollo           | Crear agentes para automatizar procesos empresariales y conectar aplicaciones.   |
| Salesforce  | Agentforce                       | Plataforma de desarrollo y gestión | Agentes orientados a ventas, atención al cliente y procesos comerciales.         |
| Google      | Gemini Enterprise Agent Platform | Plataforma de desarrollo y gestión | Crear, desplegar y gestionar agentes empresariales.                              |


### Agentes Open Source
Aquí encontramos proyectos cuyo código está disponible públicamente y que puedes instalar, ejecutar y, según su licencia, modificar.

#### Agentes personales y de propósito general

| **Agente**       | **Descripción**                                                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| OpenClaw     | Agente personal de propósito general. Puede conectarse a Telegram, Whatsapp, Discord y otros canales, utilizar herramientas y trabajar desde tu propio ordenador o servidor.   |
| Hermes Agent | Agente personal desarrollado por Nous Research. Incluye memoria, aprendizaje de habilidades a partir de experiencias, automatizaciones u delegación de tareas a otros agentes. |

#### Agentes especializados en programación
| **Proyecto** | **Descripción**                                                                                                               | **Licencia**   |
| -------- | ------------------------------------------------------------------------------------------------------------------------- | ---------- |
| OpenCode | Agente de programación que funciona principalmente desde la terminal y permite utilizar distintos proveedores de modelos. | MIT        |
| Cline    | Agente de programación para IDE, terminal y SDK.                                                                          | Apache 2.0 |


## Frameworks Open Source para desarrollar agentes
Estos proyectos no son necesariamente agentes que instalas y empiezas a utilizar: son herramientas para programarlos.

| **Framework**                 | **Descripción**                                                                                                                                                                                                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| LangGraph                 | Crear agentes con memoria de estado, ciclos de ejecución y flujos complejos.                                                                                                                                                                                             |
| CrewAI                    | Crear equipos de agentes especializados que colaboran entre sí.                                                                                                                                                                                                          |
| OpenAI Agents SDK         | Desarrollar agentes, asignarles herramientas y coordinar  varios agentes.                                                                                                                                                                                                |
| Google ADK                | Desarrollar, evaluar y desplegar agentes mediante código.                                                                                                                                                                                                                |
| Microsoft Agent Framework | Construir agentes y coordinar flujos de trabajo con uno o varios agentes.                                                                                                                                                                                                |
| OpenHands                 | Ecosistema para desarrollar, ejecutar y gestionar agentes de programación. Incluye un framework (SDK), un servidor de ejecución y un centro de control (Agent Canvas) que permite utilizar distintos agentes, gestionar sus tareas y automatizar procesos de desarrollo. |
Todos los proyectos tienen licencia MIT excepto Google ADK que es Apache 2.0.


## Skills
Una skill o habilidad, es un conunto de instrucciones que enseñan al agente a como realizar un trabajo en concreto, una especialización. Pienso como si fuese un manual que el agente consulta cuando lo necesita.

Actualmente se puede considerar un estándard para capacitar a los agentes de IA de nuevas habilidades. https://agentskills.io/home


