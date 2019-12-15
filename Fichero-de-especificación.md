### Fichero de especificación
TASCHE lee un fichero JSON que debe tener la siguiente estructura:
```JSON
{
"init":"expresión",
"responses":[{
                "input":"patrón",
                "responses":[{
                                "condition":"expresion",
                                "output":"patrón"
                            },{
                                "condition":"expresion",
                                "output":"patrón"
                            }]
             },{
                "input":"patrón",
                "condition":"expresión",
                "output":"patrón"
             },{
                "condition":"expresión",
                "output":"patrón"
             }]
}
```
- `init` contiene la expresión que se evalúa al iniciar la aplicación. Aquí deben asignarse todos los valores iniciales.
- `responses` contiene la lista de respuestas, que pueden especificarse mediante tres tipos posibles de objetos:
    - Un par de `input` y `responses`, donde éste último contiene una lista de pares `condition` y `output`. El patrón de entrada coincide, se generarán respuestas con los patrones de salida donde la condición se evalúe como verdadera.
    - Una terna `input`, `condition`, `output` equivalente al caso anterior en el que la lista de respuestas tenga un solo elemento.
    - Un par de `condition`, `output`. Estas son las respuestas _por defecto_. Se evalúan sólo cuando una entrada no ha coincidido con ningun patrón de la lista.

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
