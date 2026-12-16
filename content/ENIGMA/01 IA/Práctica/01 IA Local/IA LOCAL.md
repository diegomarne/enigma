# Stack

| Software | Función                       | Version        |
| -------- | ----------------------------- | -------------- |
| MacOS    | Sistema operativo local       | `Tahoe 26.6.2` |
| Ollama   | Ejecutar modelos IA en local. | `0.40.18`      |
| OpenCode | Agente de programación        | `2.4.1`        |
| Qwen     | Modelo LLM                    | `qwen3.5:9b`   |

# Ollama
Ollama es un programa que **permite ejecutar modelos de IA en local**, sin necesidad de enviar consulta a servidores externos.

Ollama se encarga de:

- Descargar modelos y almacenarlos en tu Mac.
    
- Cargarlos en memoria cuando los utilizas.
    
- Ejecutarlos utilizando los recursos del equipo.
    
- Ofrecer una API local para que OpenCode y otros programas puedan comunicarse con ellos.

### Comandos útiles

| Comando                       | Descripción                                            |
| ----------------------------- | ------------------------------------------------------ |
| `ollama list`                 | Lista los modelos disponibles en local.                |
| `ollama pull [nombre-modelo]` | Descarga un modelo en local.                           |
| `ollama ps`                   | Muestra los modelos que están cargados en memoria.     |
| `ollama run [nombre-modelo]`  | Ejecuta un modelo. Si el modelo no existe lo descarga. |
| `ollama stop [nombre-modelo]` | Detener un modelo.                                     |

### Descargar modelos con Ollama
Ollama ofrece en su [página oficial](https://ollama.com/library) un amplio listado y un buscador para encontrar distintos modelos que podemos descargar en local haciendo uso de `ollama pull`. 

Según las especificaciones de nuestro hardware podremos ejecutar unos modelos u otros.

En mi caso he descargado dos modelos`qwen3.5:9b`. Desde terminal ejecuto:

`ollama pull qwen3.5:9b`

### Configurar Ollama como proveedor de OpenCode
Para que desde OpenCode podamos utilizar los modelos de Ollama en local debemos configurar el archivo `opencode.json`:

- Podemos hacerlo a nivel global desde `~/.config/opencode/opencode.json`
- A nivel de proyecto `./opencode.json`

Configurarlo a nivel global para empezar es la mejor opción. Configurar modelos a  nivel de proyecto ya sería para ir hilando mas fino, por ejemplo si quisiesemos tener un proyecto donde nos interese tener modelos en concreto de asistente personal o test de programación o un scrapper web o para análisis de documentos...

En este ejemplo se ve como se configura Ollama para que esté disponible para utilizar sus modelos en local para Open Code `2.4.1`. Concretamente aquí se está configurando para que muestre disponible el modelo `qwen3.5:9b`.

```json
{
    "$schema": "https://opencode.ai/config.json",
    "model": "ollama/qwen3.5:9b"
}
```

[Ir a la Doc oficial de OpenCode](https://opencode.ai/docs/models/#ollama)

Desde OpenCode `2.4.1` ya deberíamos de poder ver estos modelos ejecutando `/models`.


# Comandos útiles sistema MacOS

`sysctl vm.swapusage` Verificar la swap disponible.


# Ollama local vs Modelos free OpenRouter
Se plantea un ejercicio simple a diferentes modelos y se compara el tiempo de respuesta de cada uno. 

## Prueba 1. Creación simple de código
### Celsius a Fahrenheit - Python
##### Prompt
```text
Escribe un programa en Python que convierta grados Celsius a Fahrenheit.

Requisitos:

1. Crea una función llamada `celsius_a_fahrenheit(celsius)`.
    
2. Utiliza la fórmula: Fahrenheit = Celsius × 9 / 5 + 32.
    
3. Comprueba que funciona con estos tres ejemplos:
    
    - 0 devuelve 32.
        
    - 100 devuelve 212.
        
    - 25 devuelve 77.
        
4. Incluye las pruebas utilizando assert.
    
5. Muestra el código completo y nada más.
```

#####  Resultados

| Modelo                                     | Tipo* | Tiempo <br>respuesta (s) | Tokens/s | Código <br>correcto |
| :----------------------------------------- | ----- | :----------------------: | :------: | :-----------------: |
| `ifm/k2-horizon (ollama local)`            | cold  |           30.5           |   34.8   |          ✅          |
| `mimo-v2.6 (ollama local)`                 | cold  |           27.9           |   36.5   |          ✅          |
| `Flint free (openrouter free)`             | cold  |           11.8           |    25    |          ✅          |
| `Nemotron 3.5 Lightning (openrouter free)` | cold  |           11.1           |    54    |          ✅          |


**Conclusiones**
De los modelos en local mimo parece ligeramente más eficiente en realizar esta tarea que k2.

En cuanto a las pruebas realizadas con openrouter salta la vista la gran diferencia al utilizar estos modelos online.

Mientras hacia pruebas con los modelos de OpenRouter puede utilizar distintos proveedores para un mismo modelo. Por tanto, dos ejecuciones del mismo modelo no necesariamente utilizan la misma infraestructura y de ahí esta diferencia.

Igualmente se observa que solamente usando modelos gratuitos de OpenRouter se alcanzan velocidades de respuesta mucho mayores a las de los modelos que trabjan en local.


# Conclusiones general
Después de haber explorado la opción de utilizar IA en local me doy cuenta rapidamente de que mi equipo es incompetente para realizar este trabajo. Se volvería más incompetente todavía si desease trabajar con varios agentes, ya que necesitan un contexto amplio para poder trabajar y esto equivale a más uso de vram.

En mi caso dispongo de 24Gb de vram, lo cual me permite ejecutar modelos inferiores a 15B de parámetros, jugando luego con el contexto que consumen para que no desborden la vram y empiezen a utilizar swap y CPU.

Los tiempos de razonamiento de estos modelos son ineficientes en comparación al mercado actual para utilizarse como herramienta de trabajo de uso diario. Me dejarían en una clara desventaja frente a otra persona utilizando los modelos más eficientes del mercado.

Pagar 10$ o 20$ mensuales por poder utilizar modelos online más inteligentes está totalmente justificado. No solamente llega a ser una cuestión de ahorro de tiempo, sino de ganancia de inteligencia. Modelos más grandes suelen tener asociada una puntuación más alta de inteligencia y por ende la capacidad de resolver problemas complejos de una manera mas eficiente. 
 
#### Cuando es útil la IA en local
La IA en local en mi equipo está genial para poder resolver tareas de programación sencillas como generar una función o abordar temas de carácter privadad donde puedo tener yo el control de la información y eliminarla una vez resuelto el problema. También resulta útil en situaciones donde no se tiene acceso a internet para poder resolver dudas.