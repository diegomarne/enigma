
## Introducción
El desarrollo guiado por especificaciones no es un concepto nuevo. Desde hace décadas existen metodologías que utilizan requisitos, modelos y especificaciones para orientar la construcción y validación del software.

Lo que ha cambiado recientemente es su aplicación al desarrollo asistido por IA.

SDD es un enfoque de desarrollo en el que primero se define qué debe hacer el sistema, incluyendo sus requisitos, restricciones y criterios de aceptación. Esta especificación sirve como referencia para planificar, guiar la implementación y verificar que el resultado cumple lo esperado.

Su popularidad actual se debe, en gran medida, a su utilidad para trabajar con agentes de programación, proporcionando un contexto estructurado y persistente que reduce la dependencia del historial de conversaciones.

La idea fundamental es que **el código no debería construirse únicamente a partir de instrucciones improvisadas, sino guiado por una definición clara y verificable de lo que se quiere conseguir**. Esto no signfica que deba especificarse absolutamente todo y caer en una fase interminable de especificaciones excesivamente detalladas. 


## Flujo de desarrollo 
Un flujo clásico de **Spec-Driven Development (SDD) con un agente de IA** se puede resumir en cinco fases:

**Especificar → Planificar → Desglosar → Implementar → Verificar.**


```mermaid

flowchart TD
    A["💡 Idea o necesidad"] --> B["<b>1. SPECIFY</b> 💬<br/>Definir qué construir"]
    B --> C["<b>2. PLAN</b> 📝<br/>Diseñar cómo construirlo"]
    C --> D["<b>3. TASKS</b> 🧩<br/>Dividir el trabajo en tareas"]
    D --> E{"¿Plan aprobado?"}
    E -->|No| C
    E -->|Sí| F["<b>4. IMPLEMENT </b>🛠️<br/>El agente desarrolla"]
    F --> G["<b>5. VALIDATE</b> 🧪<br/>Tests y criterios de aceptación"]
    G --> H{"¿Cumple la especificación?"}
    H -->|No: error de implementación| F
    H -->|No: especificación incorrecta| B
    H -->|Sí| I["Revisión final y commit"]
    I --> J(["✅ Funcionalidad terminada"])

```
