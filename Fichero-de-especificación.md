TASCHE carga las respuestas de un fichero JSON. Cada vez que recibe una entrada del usuario, utiliza todas las respuestas posibles, no se detiene en la primera válida que encuentre. A esta entrada del usuario, la llamaremos **pregunta**.
#### Contenidos
- [Estructura base](#Estructura-base)
- [Respuesta simple](#Respuesta-simple)
- [Respuesta recursiva](#Resupesta-recursiva)
- [Respuestas por defecto](#Respuestas-por-defecto)
- [Ámbito de las variables y cambios en el estado](#Ámbito-de-las-variables-y-cambios-en-el-estado)

### Estructura base
El fichero JSON debe tener la siguiente estructura:
```JSON
{
"init":"expresión",
"responses":[     ]
}
```
- `init` contiene la expresión que se evalúa al iniciar la aplicación. Aquí deben asignarse todos los valores iniciales.
- `responses` contiene la lista de respuestas.

### Respuesta simple
```JSON
{
    "input":"patrón",
    "condition":"expresión",
    "output":"patrón"
}
```
Si el patrón `input` reconoce la pregunta del usuario y la expresión `condition` se evalúa a _verdadero_, entonces el patron `output` produce una salida.  

### Respuesta recursiva
```JSON
{
    "input":"patrón",
    "condition":"expresión",
    "question":"patrón",
    "responses":[     ]
}
```
Si el patrón `input` reconoce la pregunta del usuario y la expresión `condition` se evalúa a _verdadero_, entonces se busca una respuesta en la lista `responses`, usando la pregunta producida por el patrón `question`. En caso de que éste último atributo no esté especificado, se utiliza la misma pregunta que hasta el momento.

Aunque el patrón coincida y la condición se cumpla, estas respuestas no se consideran válidas si ninguna de las respuestas de `responses` es válida.

### Respuestas por defecto
```JSON
{
    "condition":"expresión",
    "output":"patrón"
},{
    "condition":"expresión",
    "question":"patrón",
    "responses":[     ]
}
```
Estas respuestas sólo se contemplan cuando, en la lista de respuestas actual, no se ha considerado ninguna válida. Funcionan igual que las descritas anteriormente, pero omitiendo el reconocimiento de un patrón de entrada, limitándose a comprobar una condición.

### Ámbito de las variables y cambios en el estado
Las variables dinámicas y las asignaciones dentro de las expresiones sirven para cambiar el contenido de las variables. Sin embargo, estos cambios se consideran temporales hasta que la respuesta no se evalúa como válida. E incluso en este caso, no serán efectivos hasta que no se hayan evaluado todas las respuestas. De esta forma, nos aseguramos de que todas las respuestas dentro de una lista se evalúan con el mismo estado.
En el caso de las respuestas recursivas, los cambios de la "respuesta padre" sí que se conservan, pero no los cambios efectuados dentro de las mismas.
La prioridad con la que se aplican los cambios sobre una misma variable será:
- En una lista se queda el cambio hecho más recientemente.
- En el caso recursivo, se queda el cambio hecho por las respuestas hijas.

**Ejemplo**
```JSON
```

#### Ejemplo
Fichero de especificación
```JSON
{
"init":"Empezando en {@location  =  ''vestibulo'';@location}\n",
"responses":[
    {
        "input":"[¿]d(o|ó)nde estoy[?]",
        "condition":"1",
        "output":"Estás en $location"
    },{
        "input":"(i|move)r[ a[(l| la)]] >new_dir",
        "condition":"1",
        "question":"$new_dir",
        "responses":[{
                        "input":"$location",
                        "condition":"1",
                        "output":"Ya estás en $location"
                    },{
                        "condition":"1",
                        "output":"Moviéndose a $new_dir.{@location = @new_dir}"
                    }]
    },{
        "input":"(quit|exit|bye|adi(o|ó)s)",
        "condition":"1",
        "output":"Exiting{#_TA_RUNNING_ = 0}"
    },{
        "condition":"1",
        "output":"No he entendido eso"
    }]
}
```
Salida de consola
```
Empezando en vestibulo
>mover al salón
Moviéndose a salón.
>dónde estoy?
Estás en salón
>mover al vestibulo
Moviéndose a vestibulo.
>donde estoy
Estás en vestibulo
>ir al baño
Moviéndose a baño.
>donde estoy
Estás en baño
>exit
Exiting
```
