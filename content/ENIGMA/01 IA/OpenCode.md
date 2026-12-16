Ir a la [documentación oficial](https://opencode.ai/docs)

## Archivo de configuración 
En OpenCode se crea un archivo de configuración llamado `opencode` que soporta `JSON` y `JSONC` (permite comentarios). 

Este archivo puede ir en distintos sitios. Desde una configuración a nivel de proyecto a una global. Esta configuracion se fusionará (merge) con otra si existen varias y se reemplazarán las opciones de configuración según el siguiente orden de prioridad:

| Ubicación                                 | Descripción                                      |
| ----------------------------------------- | ------------------------------------------------ |
| `~/.config/opencode/`                     | Configuración global de tu usuario               |
| `my-project/opencode.json`                | Configuración de un proyecto                     |
| `my-project/.opencode/`                   | Otra ubicación de la config. del proyecto        |
| `/Library/Applicaction Support/opencode/` | Configuración de macOS compartida entre usuarios |

**¿Cual tiene prioridad?**
En el mismo orden de la tabla, la primera fila, es decir `~/.config/opencode/` será el de menor prioridad. Cualquier clave del archivo de configuración que se repita en los siguientes niveles será reemplazada. Aquellas que no se repiten en niveles superiores, serán añadidas. Fuera de un sistema macOS `my-project/.opencode/` sería el archivo de config. de mayor prioridad.


## Comandos OpenCode

| **Comando**   | **Función**                                                                                   |
| ------------- | --------------------------------------------------------------------------------------------- |
| `/agents`     | Seleccionar un agente.                                                                        |
| `/btw`        | Permite hacer una pregunta lateral sobre la conversación sin añadirla al historial principal. |
| `/compact`    | Compactar la sesión.                                                                          |
| `/connect`    | Conectar con un proveedor.                                                                    |
| `/diff`       | Mostrar las diferencias.                                                                      |
| `/editor`     | Abre el editor externo para redactar o modificar prompts largos.                              |
| `/exit`       | Salir de OpenCode.                                                                            |
| `/highlights` | Muestra las novedades de las últimas actualizaciones de OpenCode.                             |
| `/models`     | Seleccionar un modelo.                                                                        |
| `/new`        | Iniciar una sesión nueva.                                                                     |
| `/redo`       | Rehacer un mensaje.                                                                           |
| `/sessions`   | Consultar y recuperar sesiones.                                                               |
| `/undo`       | Deshacer un mensaje.                                                                          |
| `/variants`   | Seleccionar una variante del modelo.                                                          |

## Atajos teclado OpenCode

| **Atajo / Símbolo**     | **Función**                                   |
| ----------------------- | --------------------------------------------- |
| `Ctrl + T`              | Cambiar la variante del modelo.               |
| `Ctrl + P`              | Abrir la paleta de comandos.                  |
| `Ctrl + X`, `C`         | Compactar la sesión.                          |
| `Ctrl + C` / `Ctrl + D` | Salir de OpenCode.                            |
| `shift + tab`           | Cambiar del modo `Plan`a `Build` y viceversa. |
| `Esc`                   | Interrumpir la ejecución.                     |
| `@`                     | Referenciar archivos y líneas.                |
| `!`                     | Ejecutar comandos de Shell.                   |

## Modo Build y Plan

### Plan
Planifica pero no ejecuta una acción. Valora la tarea que se le pide y responde cómo la llevaría acabo sin ejecutar nada. Puede ser útil para negociar con el agente como realizar una tarea.

Casos de uso podrían ser cambios estructurales, cambios que afectan a distintos componentes, tareas grandes, refactors.

### Build
En este modo el agente ejecutará lo que le pidamos.

Útil para tareas rutinarias o sencillas, prototipados, 

## Harness
El harness es el entorno tecnológico que rodea al modelo de IA y le permite trabajar como un agente.

El modelo (GPT, Claude, etc.) aporta la capacidad de razonamiento. El harness le proporciona las herramientas, instrucciones, contexto, memoria y mecanismos de control necesarios para realizar tareas.

Por ejemplo en OpenCode se tiene:

- **AGENTS.md:** instrucciones y contexto del proyecto.
    
- **Agents:** agentes con diferentes responsabilidades y capacidades.
    
- **Skills:** conocimientos y procedimientos especializados.
    
- **Commands:** flujos de trabajo reutilizables.
    
- **MCP y Tools:** herramientas para interactuar con sistemas externos.
    
- **Permissions:** permisos que determinan qué acciones puede realizar.
    
- **Hooks y tests:** mecanismos para comprobar y controlar su trabajo.


## Guardrails
OpenCode aborda los [[Glosario#Guardrails|guardrails]] principalmente dos mecanismos para controlar las acciones de sus agentes: **Permissions** y **Policies**.

### [Permissions](https://opencode.ai/es/docs/permissions/) 🤝
Controlan qué acciones puede realizar un agente sobre determinados recursos.

Cada regla tiene tres elementos:

|Campo|Función|
|---|---|
|`action`|Acción que se quiere controlar.|
|`resource`|Recurso sobre el que se aplica, como un archivo, comando o skill.|
|`effect`|Comportamiento permitido.|

Hay tres posibles comportamientos:

- `allow`: permite la acción sin preguntar.
    
- `ask`: solicita autorización al usuario.
    
- `deny`: bloquea la acción.
- 
Se configuran en `opencode.json`:
```json
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" }
  ]
}
```

En este ejemplo:

- Los comandos de terminal requieren autorización.
    
- `git status` y `git diff` están permitidos.
    
- `git push` está bloqueado.

Importante: **prevalece la última regla que coincide**, por eso se colocan primero las reglas generales y después las excepciones.

#### Permisos por agente

Puedes definir permisos generales para todo el proyecto y añadir restricciones particulares para cada agente mediante `agents.<id>.permissions`.

Por ejemplo, un agente `reviewer` puede tener prohibido modificar archivos, aunque el agente principal sí pueda hacerlo.

### [Policies](https://opencode.ai/es/docs/policies/) 🚫
Restricciones más estricatas. Permiten establecer prohibiciones que no pueden saltarse mediante una aprobación del usuario.

A diferencia de Permissions:

- Solo admiten `allow` y `deny`.
    
- No solicitan autorización al usuario.
    
- Una política `deny` prevalece sobre los permisos y las aprobaciones guardadas.
    
- Pueden controlar herramientas, proveedores de IA, servidores MCP, skills y plugins.

``` json
{
  "policies": [
    {
      "action": "tool.use",
      "resource": "shell:git push *",
      "effect": "deny"
    }
  ]
}
```


**Entre las acciones disponibles están:**

|Acción|Qué controla|
|---|---|
|`tool.use`|Uso de herramientas.|
|`provider.use`|Proveedores de modelos de IA.|
|`mcp.use`|Servidores MCP.|
|`skill.use`|Skills.|
|`plugin.use`|Plugins.|
|`integration.connect`|Conexiones con integraciones.|
|`websearch.use`|Proveedores de búsqueda web.|

Una particularidad: `allow` en Policies no concede por sí mismo permisos de ejecución; permite levantar una prohibición anterior más general. Después siguen aplicándose los permisos del agente.


### Aprobaciones del usuario 👍

Cuando una regla tiene el efecto `ask`, OpenCode solicita autorización antes de ejecutar la acción.

Existen tres opciones:

|Opción|Resultado|
|---|---|
|Allow once|Autoriza solamente esa operación.|
|Allow always|Autoriza y guarda una regla para el proyecto.|
|Reject|Rechaza la operación y las demás solicitudes pendientes de esa sesión.|

Las aprobaciones guardadas no pueden saltarse una regla `deny` configurada.


### Permisos predeterminados y seguridad
OpenCode incorpora una configuración base de permisos:

- La mayoría de las acciones están permitidas inicialmente.
    
- La lectura de archivos `.env` y `.env.*` solicita autorización.
    
- `.env.example` está permitido.
    
- El acceso a directorios externos al proyecto también está permitido por defecto.
    

Por tanto, no debes asumir que OpenCode solicita autorización para cualquier acción potencialmente sensible.

También hay una limitación importante: **los comandos de terminal se ejecutan con los permisos del usuario del sistema operativo**. El análisis de comandos que realiza OpenCode es aproximado y no sustituye un entorno aislado (sandbox).



## [Comandos](https://opencode.ai/docs/commands/)

Cuando empezamos a **repetir un comando constantemente** podemos guardarlo como una plantilla de comandos dentro de OpenCode. 

Para ellos vamos a la carpeta de nuestro proyecto `.opencode/commands` y creamos un archivo `.md` . **El nombre que recibirá este archivo será el comando** que luego podremos ejecutar desde la consola de OpenCode. 

Si creamos el comando `feature.md` OpenCode detectará el archivo como el comando `/feature`. 

```
---
description: Planificar nueva funcionalidad antes de desarrollarla.
agent: plan
---

Nueva funcionalidad: $ARGUMENTS

Antes de ejecutarla, planifica:
1. Como implementarla respetando AGENTS.md
2. Propon casos límite.
3. Expon dudas y yo decidiré.
4. Si consideras que la ejecución debe modificar algún documento en docs/*, exponme cuales serían esas modificaciones.
   
No modifiques ningún archivo hasta que apruebe el plan.
```

**Cómo utilizarlo:**
La plantilla utiliza `$ARGUMENTS` para recibir la descripción de la funcionalidad.

`/feature Permitir actualizar el nombre y el estado de una tarea existente`


## [Skills](https://opencode.ai/es/docs/skills/)

### Crear una skill
Las skills pueden guardarse a nivel de proyecto en `.opencode/skills`, `.claude/skills`, o `.agents/skills`.

Ejemplo de una skill que prepara una git release `.opencode/skills/git-release/SKILL.md`
```
---
name: Git Release
description: Prepare release notes, version bumps, and GitHub releases
---

## Workflow

1. Read `references/release-policy.md`.
2. Summarize merged changes since the previous tag.
3. Propose the version bump before changing files.
4. Run `scripts/changelog.ts` only after the user approves the version.
```

### Frontmatter de una skill
El archivo **`SKILL.md`** puede contener los siguientes metadatos:

| Field                          | Behavior                                                                                                                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                         | Display name; defaults to the path-derived ID                                                                                                                                     |
| `description`                  | Permite al modelo entender para qué sirve la skill y cuándo puede ser relevante. **Sin una descripción, puede que no se descubra la skill** correctamente para su uso automático. |
| `metadata.opencode/autoinvoke` | Set to `false` to omit the skill from the model’s available list                                                                                                                  |
| `disable-model-invocation`     | Set to `true` for the same effect as `opencode/autoinvoke: false`                                                                                                                 |

- ❗️OpenCode utiliza el **ID de la ruta** para identificar la skill, **no el nombre descriptivo** `name` de los metadatos.

### Estructura de carpeta de una skill
Dentro de una de estas carpetas la carpeta de una `skill` puede tener esta **estructura**:
```
skill-id/             # Required: no pienses en un id numérico     
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
└── ...               # Any additional files or directories
```

- OpenCode **permite organizar las skills en subcarpetas**, no tienes que guardar todas directamente dentro de `skills/`. Puedes agruparlas por temática: `testing`, `git`, `documentation`, `deployment`, etc.
- **Un directorio** que contenga SKILL.md solo puede contener **un SKILL.md** **1:1**.
- Se omiten archivos y directorios ocultos, así como `node_modules`.
- **La búsqueda se detiene a seis directorios** por debajo de la raíz del código fuente.

### Cómo utilizar las skills
En OpenCode las [[Agentes#Skills|skills]] pueden cargarse bajo demanda en lugar de incluirlas todas en el contexto desde el principio.

Las skills pueden utilizarse con un comando desde OpenCode console pero también nuestro agente va a saber que dispone de estas skills y puede optar por utilizarlas de forma autónoma.

OpenCode puede descubrir skills globales, del proyecto y de otras herramientas compatibles. Las ubicaciones tienen un [orden de precedencia](https://opencode.ai/docs/skills/#precedence): las posteriores pueden sobrescribir las anteriores si comparten identificador. El campo `name` debe ser único, salvo que se quiera sobrescribir una skill existente.


### Cómo descubre y carga OpenCode las Skills

#### Descubrimiento automático

- En cada paso, OpenCode muestra al modelo las skills que puede utilizar.
- Solo incluye skills que tienen `description` y no tienen `opencode/autoinvoke: false` en los metadatos.
- El modelo recibe únicamente el `skill-id`, `name` y `description`, no el contenido completo de la skill.
#### Carga de una Skill
Cuando el modelo decide utilizar una skill, solicita su carga mediante la herramienta skill, indicando su ID exacto.

OpenCode realiza estas acciones:
1. Selecciona la definición activa de esa skill.
2. Comprueba los permisos del agente seleccionado.
3. Añade el contenido Markdown de la skill a la conversación, excluyendo el [[Glosario#Frontmatter|frontmatter]].
4. Proporciona la ruta de su directorio y una muestra de hasta 10 archivos auxiliares.
5. Carga manual

También puedes solicitar una skill directamente en tu prompt `@skill-id`

#### Archivos auxiliares
- Los archivos adicionales de una skill no se cargan automáticamente.
- El agente los consulta cuando las instrucciones de la skill se lo indican.
- Las skills organizadas en carpetas (SKILL.md) pueden proporcionar una lista de hasta 10 archivos auxiliares.
- Las skills en archivos Markdown independientes no proporcionan esa lista.


### Añadir directorios y catálogos externos de skills

Puedes añadir ubicaciones adicionales de skills mediante el array `skills` en `opencode.json`

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
	"https://example.com/opencode/skills/",
    "./team-skills",
    "~/shared/opencode-skills",
    "/opt/company-skills"
  ]
}
```

☁️ Un espacio de trabajo conectado a OpenCode Console también puede compartir skills.

### Catálogos 
Un catálogo HTTP es una URL base que contiene un archivo `index.json` con la información de las skills disponibles.

En el ejemplo anterior teníamos añadido `https://example.com/opencode/skills/` al array de skills. Opencode busca el archivo  `index.json` en esa dirección:

`https://example.com/opencode/skills/index.json`

Dentro de`index.json` encontrará información como:

```json
{
  "skills": [
    {
      "name": "git-release",
      "version": "3",
      "files": [
        "SKILL.md",
        "references/release-policy.md"
      ]
    }
  ]
}
```

OpenCode descarga los archivos desde:

```
<base-url>/git-release/<file>
```

En nuestro caso base URL sería `https://example.com/opencode/skills/`.

### Reglas importantes

- **Ubicación de los archivos:** las rutas deben ser relativas al catálogo y no pueden apuntar a otros servidores o dominios.
    
- **Archivo principal:** cada skill debe incluir un archivo `SKILL.md` o uno cuyo nombre coincida con el de la skill, como `git-release.md`.
    
- **Actualizaciones:** cuando modifiques los archivos de una skill, incrementa su campo `version` en el `index.json`. Así OpenCode detectará que hay una nueva versión y actualizará la caché.

### Cómo se identifican las Skills remotas

OpenCode utiliza el `name` definido en `index.json` para identificar cada skill.

Por ejemplo, si la entrada se llama `git-release`, su ID será `git-release`, independientemente de que el archivo principal se llame `SKILL.md` o `git-release.md`.


## Enlaces de interés

https://opencode.ai/console/go#limits