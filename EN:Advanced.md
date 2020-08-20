### Scope and consistency of the variables
Dynamic variables and assignments within expressions serve to change the content of variables. However, these changes are considered temporary until the response is evaluated as valid. And even in this case, they will not be effective until all responses have been evaluated. In this way, we ensure that all responses within a list are evaluated with the same status.
In the case of recursive responses, changes to the "parent response" are retained, but not changes made within them.

The priority with which changes are applied to the same variable will be:

- On a list, the most recently made change remains.
- In the recursive case, the change made by the child answers remains.

Let's see an example and analyze how the state evolves step by step.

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
- In the root object, the answer list has a single recursive answer that stores any entry in the `var` variable.
- In the list of this recursive response no response has an input pattern, and all have a constant true-value condition, so all will be evaluated directly.
    - The first is a default answer that only shows `var`.
    - The second is a recursive one. In the condition, the variable is equal to `bark bark`. Assignments in condition expressions are not good practice, but will illustrate the scope of variables here.
        - In this list, the first one recognizes any entry and also has a true constant condition. However, it is also recursive, and its only child response is never evaluated as valid (the condition is constant false), so the parent is not considered valid either.
        - Because of this, R2.1, R2.2 and R2.3, which are the default answers, are always evaluated.
        - In these answers we see how the value of `var` is the same as in the parent, unless it is expressly modified, as in R2.2. This modification doesn't affect the value of the next one.
        - In R2.2, the variable `X`, which by default has a null value, is increased.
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
