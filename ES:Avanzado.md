### Ámbito y consistencia de las variables
Las variables dinámicas y las asignaciones dentro de las expresiones sirven para cambiar el contenido de las variables. Sin embargo, estos cambios se consideran temporales hasta que la respuesta no se evalúa como válida. E incluso en este caso, no serán efectivos hasta que no se hayan evaluado todas las respuestas. De esta forma, nos aseguramos de que todas las respuestas dentro de una lista se evalúan con el mismo estado.
En el caso de las respuestas recursivas, los cambios de la "respuesta padre" sí que se conservan, pero no los cambios efectuados dentro de las mismas.
La prioridad con la que se aplican los cambios sobre una misma variable será:
- En una lista se queda el cambio hecho más recientemente.
- En el caso recursivo, se queda el cambio hecho por las respuestas hijas.

Veamos un ejemplo y analicemos como evoluciona el estado paso a paso.

_example2.json_
```JSON
{
"init":"",
"responses":
    [{
        "input":">var",
        "condition":"1",
        "responses":
            [{
                "condition":"1",
                "output":"R1: $var"
            },{
                "condition":"@var=''bark bark'';1",
                "responses":
                    [{
                        "input":">var",
                        "condition":"1",
                        "responses":[{
                            "condition":"0",
                            "output":"R2.0.0: $var"
                        }]
                    },{
                        "condition":"1",
                        "output":"R2.1: $var"
                    },{
                        "condition":"@var=''meow meow'';1",
                        "output":"R2.2: $var{#X=#X+1}"
                    },{
                        "condition":"1",
                        "output":"R2.3: $var"
                    }]
            },{
                "condition":"1",
                "output":"R3: $var\nX=$X{@oldvar=@var}"
            }]
    }]
}
```
- En el objeto raíz, la lista de respuestas tiene una sola respuesta recursiva que almacena cualquier entrada en la variable `var`.
- En la lista de esta respuesta recursiva ninguna respuesta tiene patrón de entrada, y todas tiene una condición constante de valor verdadero, por lo que todas se evaluarán directamente.
    - La primera es una respuesta por defecto que sólo muestra `var`.
    - La segunda es una recursiva. En la condición, la variable se igual a `bark bark`. Las asignaciones en las expresiones de las condiciones no son una buena práctica, pero aquí ilustrarán el ámbito de las variables.
        - En esta lista, la primera reconoce cualquier entrada y además tiene una condición verdadera constante. Sin embargo, también es recursiva, y su única respuesta hija no se evalúa nunca válida (la condición es falsa constante), así que la padre tampoco se considera válida.
        - Gracias a esto, siempre se evalúan R2.1, R2.2 y R2.3, que son las respuestas por defecto.
        - En estas respuestas vemos cómo el valor de `var` es el mismo que en el padre, a no ser que se modifique expresamente, como en R2.2. Además, esta modificación no afecta al valor de la siguiente.
        - En R2.2, se incrementa la variable `X`, que por defecto tiene valor nulo.
    - En la tercera, se imprime de nuevo por pantalla `var`, que sigue teniendo el valor original, y `X`. Ésta última, en la primera llamada tendrá un valor nulo, a pesar de haberse incrementado en la respuesta anterior. En cambio, cuando vuelva a llamarse, ya tendrá su valor incrementado, porque todos los cambios de la iteración anterior se hacen efectivos.

Inicialmente todas las variables son nulas (`init` es una expresión vacía)
_Primera entrada del usuario_

```
>test
R1: test
R2.1: bark bark
R2.2: meow meow
R2.3: bark bark
R3: test
X=
```

Después de esta primera entrada, las variables tienen los siguientes valores:

|Variable|Contenido|
|---|---|
|`var`|`meow meow`|
|`X`|`1`|
|`oldvar`|`test`|

_Segunda entrada del usuario_

```
>otro test
R1: otro test
R2.1: bark bark
R2.2: meow meow
R2.3: bark bark
R3: otro test
X=1
```

Después de la segunda entrada, las variables tienen los siguientes valores:

|Variable|Contenido|
|---|---|
|`var`|`meow meow`|
|`X`|`2`|
|`oldvar`|`otro test`|

