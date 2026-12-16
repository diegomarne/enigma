
##  Diseño de un sistema de evaluación y preparación de propuestas asistido por IA
El proyecto consiste en desarrollar un sistema basado en agentes de IA para gestionar oportunidades de colaboración y propuestas de proyectos.

El sistema parte de dos fuentes de información: 
1.  Una solicitud externa que describe los requisitos de una oportunidad.
2. Un catálogo de capacidades, conocimientos y experiencias disponibles.

A partir de esa información, el sistema realiza un análisis e identifica coincidencias y carencias, y ayuda a decidir si merece la pena presentar una propuesta.

Si el sistema concluye que es una buena oportunidad, prepara una documentación adaptada a los requisitos de la solicitud, manteniendo la coherencia con las capacidades reales de la organización.

Finalmente, registra la oportunidad y permite realizar un seguimiento de las propuestas presentadas.


## Objetivos técnicos

- Analizar documentos y extraer requisitos relevantes.
    
- Comparar información externa con una base de conocimiento propia.
    
- Evaluar coincidencias, carencias y riesgos.
    
- Aplicar criterios de decisión.
    
- Generar documentación contextualizada.
    
- Automatizar tareas mediante agentes y herramientas.
    
- Mantener un registro estructurado y trazable de las operaciones.



## Aprendizajes del uso de IA y agentes de desarrollo

Al desarrollar casos de uso para este proyecto he descubierto algunas cosas sobre el uso de IA, que son ese tipo de cosas que uno solamente descubre practicando, ya que van un paso más allá de la teoría.

### 1. No mezclar todas las tareas en una misma conversación

**Lo que he hecho:** He utilizado una misma sesión de OpenCode para desarrollar casos de uso y también para utilizar como rol de usuario algunas funciones desarrolladas.

**Lo que he aprendido:** Cada conversación acumula contexto. Aunque cambie de tarea, puedo seguir arrastrando información de las anteriores. Esto hace que el modelo tenga que trabajar con más información de la necesaria y puede aumentar considerablemente el consumo de tokens.

**Cómo debería hacerlo:** Separar las sesiones según el trabajo que vaya a realizar. Una para desarrollar el proyecto y otras independientes para analizar oportunidades o generar la documentación para la oportunidad. Empezar una conversación nueva cuando cambie de tarea, en lugar de reutilizar indefinidamente la misma. Desde opencode puedo hacerlo usando el comando `/new`.

### 2. Separar la información del agente en varios archivos 

**Lo que he hecho:** He concentrado instrucciones y reglas en `AGENTS.md` que no era necesario tenerlas siempre en cuenta, tan solo a la hora de realizar cierta tarea.

**Lo que he aprendido:** El agente no necesita toda la información en todas las fases. Por ejemplo, las reglas para generar y validar un PDF no aportan nada cuando solamente quiero analizar si una oportunidad resulta interesante.

**Cómo debería hacerlo:** Mantener unas instrucciones generales con lo imprescindible y separar las instrucciones especializadas en archivos ([[OpenCode#[Comandos](https //opencode.ai/docs/commands/)|commands]],[[OpenCode#[Skills](https //opencode.ai/es/docs/skills/)|skills]]) que se consulten cuando sean necesarios. También organizar la información en archivos específicos en lugar de uno grande con todo para que el agente pueda consultar los detalles relevantes según el tipo de oportunidad, sin tener que cargar siempre todo. Por ejemplo en lugar de tener un solo archivo de todos los conocimientos, subdividirlo y crear una carpeta con conocimientos específicos (`grant-writing.md`, `regulatory-compliance.md`, `risk-management.md`, `quality-assurance.md`, `social-impact-measurement.md`). Desde el agents indicar al agente que tipo de conocimiento contiene cada archivo para que sepa cual leer cuando la oportunidad lo demande. 

💡 **Nota: Dividir archivos no reduce automáticamente el consumo de tokens.**
Si el agente termina leyendo todos los documentos en cada análisis, probablemente consumirá lo mismo o incluso algo más debido a las instrucciones adicionales. El ahorro aparece cuando se produce una consulta selectiva.

#### Recuerdos de SOLID
Redactando este texto me ha venido a la cabeza el principio SOLID de programación, aunque este fue pensado para el diseño orientado a objetos, principios como la responsabilidad única, la modularidad y la separación de responsabilidades son perfectamente trasladables a este contexto.

Aplicar estos principios me permitirá construir proyectos organizados, eficientes y fáciles de mantener. Cada archivo, comando o skill debe tener una finalidad clara y evitar asumir responsabilidades ajenas. De lo contrario, puedo acabar con archivos demasiado grandes, mal estructurados, información duplicada, instrucciones contradictorias y una arquitectura difícil de comprender y mantener.

Además, si el contexto de la gente tiene constantemente demasiada información, se puede incrementar el consumo de tokens y dificultar que este identifique qué instrucciones y conocimientos son realmente relevantes para la tarea que se está realizando.

🧙🏻‍♂️ Cada agente debe disponer de **la información adecuada en el momento oportuno**.

### 3. Evitar que el agente entre en ciclos interminables de corrección

**Lo que he hecho:** He diseñado un proceso que genera un pdf, lo valida y, si encuentra errores, vuelve a modificarlo y generar el PDF.

**Lo que he aprendido:** Los procesos de revisión pueden provocar varias iteraciones. Si no establezco límites, el agente puede dedicar bastantes llamadas a intentar corregir detalles que quizá necesiten intervención humana o una solución técnica diferente.

**Cómo debería hacerlo:** Automatizar las comprobaciones que sean posibles, establecer un número máximo de intentos y hacer que el agente me comunique los problemas que no pueda resolver después de esas iteraciones.


### Conclusión

Utilizar IA de forma correcta no consiste solamente en saber elegir un modelo o escribir un buen prompt.  Hay que saber qué información proporcionarle y cómo organizar el trabajo.

Es fácil conseguir que un agente realice una tarea, pero diseñar un proceso que la realice bien, de forma consistente y sin desperdiciar recursos requiere de más reflexión.

Es una diferencia importante entre utilizar un modelo para resolver tareas  y empezar a construir soluciones reales basadas en agentes de IA.