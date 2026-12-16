
## Comparadores y benchmarks
No tomar las clasificaciones como rankings absolutos de cuál es el mejor modelo de todos. Los resultados dependen de las pruebas utilizadas y de las características que te interesen. Un modelo puede destacar en programación y otro en razonamiento o velocidad.

#### [ Artificial Analysis](https://artificialanalysis.ai)
Plataforma independiente que evalúa y compara modelos de IA mediante benchmarks, ofreciendo información sobre su rendimiento, inteligencia, velocidad, costes, contexto y capacidades.
###### ¿Qué puedes consultar?
Entre otras cosas, permite comparar:

| Criterio           | Qué mide                                                     |
| ------------------ | ------------------------------------------------------------ |
| **Inteligencia**   | Rendimiento de los modelos en diferentes pruebas y tareas.   |
| **Velocidad**      | Rapidez con la que generan respuestas y procesan peticiones. |
| **Coste**          | Precio de utilización de los modelos mediante API.           |
| **Contexto**       | Capacidad máxima de tokens que pueden procesar.              |
| **Multimodalidad** | Capacidades relacionadas con texto, imágenes, audio y vídeo. |
| **Open Weight**    | Información sobre la apertura de los pesos de los modelos.   |
También evalúa agentes, proveedores de inferencia, infraestructura y chips.


## [LLMBenchmark](https://llmbenchmark.ai/rankings/vibe-coding) 
Ranking vibe-coding
### Significado benchmarks

|Benchmark|Qué evalúa|En palabras sencillas|
|---|---|---|
|**Terminal-Bench 4**|25%|Capacidad de trabajar autónomamente desde una terminal, ejecutar comandos, utilizar herramientas y resolver tareas complejas.|
|**Vibe Code Bench**|20%|Capacidad de crear aplicaciones web completas desde cero a partir de instrucciones en lenguaje natural.|
|**SWE-bench (Vals)**|15%|Capacidad de resolver errores y problemas reales de proyectos de GitHub, modificando código existente.|
|**LiveBench Coding**|15%|Capacidad de detectar y corregir bugs en proyectos de código, comprobando que las correcciones no rompan funcionalidades existentes.|
|**FrontierCode**|15%|Calidad del código generado: comprueba si los cambios serían lo suficientemente buenos para que los desarrolladores responsables del proyecto los aceptasen.|
|**WebDev Arena**|10%|Calidad de las páginas web generadas. Se comparan dos resultados y las personas votan cuál les parece mejor.|



## Warp terminal
**Warp** es una terminal de nueva generación para desarrolladores. Combina las funcionalidades de una terminal tradicional con inteligencia artificial y agentes autónomos.

### Características principales

1. **IA integrada:** permite utilizar lenguaje natural para generar comandos, explicar errores, resolver problemas y realizar tareas técnicas.
2. **Agentes de IA:** permite delegar tareas más complejas a agentes capaces de trabajar con código, ejecutar comandos y automatizar operaciones.
3. **Blocks (bloques):** organiza cada ejecución en bloques independientes que agrupan:
	- El comando ejecutado.
	- La salida estándar (stdout).
	- Los errores (stderr).
	- El resultado de la ejecución.
4. **Background Blocks:** permite gestionar ejecuciones en segundo plano, como servidores de desarrollo, sin perder la organización del terminal.


## OpenRouter [link](https://openrouter.ai)
Es una plataforma de API unificada que permite acceder a cientos de modelos de inteligencia artificial (de texto, imagen, audio, vídeo, etc.) de distintos proveedores a través de una sola clave y un único punto de conexión.

Actúa como intermediario o enrutador entre una aplicación y los proveedores de IA, centralizando el acceso, el consumo y la facturación.


Puntos en contra principales

- Comisión sobre el uso (sobrecoste): OpenRouter cobra una tarifa adicional (habitualmente alrededor del 5 % al comprar créditos, más un pequeño margen en algunos usos) sobre el precio base que ofrecen los proveedores directos. En volúmenes altos, esto encarece la factura.
- Mayor latencia: Al actuar como un puente entre tu aplicación y el proveedor final, cada petición realiza un salto de red adicional. Esto añade milisegundos de retraso, algo crítico en aplicaciones en tiempo real o chatbots de voz.
- Punto único de fallo: Si los servidores de OpenRouter sufren una caída o saturación, toda tu aplicación deja de funcionar, incluso si proveedores como OpenAI, Anthropic o Google están operando con normalidad.
- Privacidad y cumplimiento normativo: Todo el tráfico de tus usuarios (prompts y respuestas) pasa por la infraestructura de OpenRouter antes de llegar al modelo final. Para empresas con requisitos estrictos de privacidad (como GDPR en Europa o contratos de confidencialidad), añadir otro intermediario complica las auditorías, aunque ofrezcan políticas de no retención de datos.
- Retraso en funciones específicas: Al estandarizar todas las llamadas bajo un mismo formato, las funciones muy nuevas o exclusivas de un proveedor concreto (como tipos especiales de caché de prompts o herramientas muy específicas) pueden tardar en estar disponibles o no funcionar igual que en la API nativa.
- Calidad variable en modelos abiertos: Para modelos de código abierto, OpenRouter suele enrutar hacia distintos proveedores de alojamiento externos. A veces, estos proveedores aplican distintos niveles de cuantización (compresión) al modelo para ahorrar costes, lo que puede reducir ligeramente la calidad de las respuestas sin que sea evidente a primera vista.



## Skills.hs

### [skills.hs]([https://www.skills.sh](https://www.skills.sh))
**skills.sh** es un directorio de skills para agentes de IA, creado por Vercel. Permite descubrir, explorar e instalar habilidades creadas por la comunidad para ampliar las capacidades de los agentes.

**¿Qué ofrece?**

- **Directorio de skills:** permite buscar habilidades por temática y descubrir nuevas.
    
- **Ranking:** muestra las skills más instaladas y las tendencias de uso.
    
- **Instalación:** permite instalar skills mediante una herramienta de línea de comandos (`skills CLI`).
    
- **Compatibilidad:** permite distribuir skills para diferentes agentes de programación.
    
- **Packs:** permite agrupar varias skills para compartirlas e instalarlas conjuntamente.

**¿Cómo se utiliza?**
Si pensamos que las skills son simplemente instrucciones de texto lo primero que nos viene a la cabeza es entrar en cada una, copiarla, pegarla en nuestro proyecto y se acabó, pero este sitio nos ofrece una CLI `skills` que permite instalar skills desde diferentes repositorios. 

Para ello entramos en la skill que queramos instalar y veremos un comando similar a este que nos instalará directamente la skill.

```
npx skills add https://github.com/anthropics/skills --skill frontend-design
```

#### **Packs en skills.sh**

Los **Packs** permiten agrupar varias skills en una colección e instalarlas mediante un único comando. Facilitan compartir un conjunto de skills entre proyectos o equipos.

### **¿Cómo funcionan?**

1. Inicias sesión con tu cuenta de Vercel.
    
2. Creas un Pack y le asignas un nombre.
    
3. Añades skills públicas, archivos locales o skills de repositorios de GitHub.
    
4. Seleccionas el equipo de Vercel con el que compartirlo.
    
5. Obtienes un comando para instalar el Pack.
    

**Instalación**

```
npx skills add https://skills.sh/p/<pack-id>
```

**Consideraciones**

- Los Packs no aparecen en el catálogo público de skills: son colecciones no listadas.
    
- Cualquier persona que tenga el enlace puede acceder e instalarlas.
    
- Puedes actualizar las skills mediante: `npx skills update`