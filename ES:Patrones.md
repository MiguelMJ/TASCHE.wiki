Los patrones TASCHE sirven tanto para reconocer cadenas de texto como para generarlas.

#### Contents
- [Patrón simple](#patrón-simple)
- [Patrón omisible](#patrón-omisible)
- [Patrón múltiple](#patrón-múltiple)
- [Variable](#variable)
- [Variable dinámica](#variable-dinámica)
- [Script](#script)

### Patrón simple
Reconoce una cadena de texto sin tener en cuenta las mayúsculas o minúsculas. Produce el texto tal y cómo está escrito. Se escribe como texto plano.

|Patrón|Reconoce|Produce|
|---|---|---|
|`texto aquí`|· `texto aquí`<br>· `TEXTO Aquí`|`texto aquí`|

### Patrón omisible
Reconoce y produce una cadena de texto, así como su ausencia. Se escribe entre corchetes `[]`.

|Patrón|Reconoce / Produce|
|---|---|
|`texto[ aquí]`|· `texto aquí`<br>· `texto`|
|`Había un perro[ marrón[ y grande]]`|· `Había un perro`<br>·`Había un perro marrón`<br>·`Había un perro marrón y grande`|

### Patrón múltiple
Reconoce y produce una de varias cadenas de texto. Se escribe entre paréntesis `()` separando las opciones con barras verticales `|`.

|Patrón|Reconoce / Produce|
|---|---|
|`texto (aquí\|allí)`|· `texto aquí`<br>· `texto allí`|
|`Me (agrada|gusta|e(ncanta|mociona)) tu compañía`|·`Me agrada tu compañía`<br>·`Me gusta tu compañía`<br>·`Me encanta tu compañía`<br>·`Me emociona tu compañía`|
### Variable
Reconoce y produce el contenido de una variable del programa. Se escribe el identificador de la variable precedido por `$`.

|Variable|Contenido|
|---|---|
|`nombre`|`Miguel`|
|`lugar`|`España`|

|Patrón|Reconoce / Produce|
|---|---|
|`Hola, $nombre`|`Hola, Miguel`|
|`Estamos en $lugar`|`Estamos en España`|

Los identificadores de las variables siguen las reglas léxicas de las variables de la familia de lenguajes C, C++ o Java.

### Variable dinámica
Las variables dinámicas son la primera forma de modificar el contenido de las variables del programa. Para producir una salida, funcionan igual que las variables normales descritas antes, pero para reconocer una entrada del usuario, toman el valor necesario para que el patrón se ajuse a dicha entrada.
Se escriben como el identificador de la variable, precedida por `>` o `>.`.

|Patrón|Reconoce|Asigna|
|---|---|---|
|`Me llamo >nombre`|· `Me llamo Juan`<br>· `Me llamo John Doe`<br>· `Me llamo Bond, James Bond`|· `nombre`=`Juan`<br>· `nombre`=`John Doe`<br>· `nombre`=`Bond, James Bond`|

La diferencia entre usar `>` y `>.` es la longitud que la variable escoge. Con `>`, se ajustará al patrón más largo posible y con `>.` al más corto. Tienen prioridad para elegir longitud las variables a la izquierda.

|Patrón|Reconoce|Asigna|
|---|---|---|
|`>p1 >p2 >p3`|`uno dos tres cuatro`|· `p1`=`uno dos`<br>· `p2`=`tres`<br>· `p3`=`cuatro`|
|`>.p1 >p2 >p3`|`uno dos tres cuatro`|· `p1`=`uno`<br>· `p2`=`dos tres`<br>· `p3`=`cuatro`|

### Script
Reconoce y produce el resultado de evaluar una _expresión_. También sirven para modificar el estado de las variables. Se escriben entre llaves `{}`.
Las _expresiones_ se explican con detalle [aquí](/MiguelMJ/TASCHE/wiki/ES:Expresiones). 

|Patrón|Produce/Reconoce|Asigna|
|---|---|---|
|`{3 + 2}`|`5`| - |
|`{@edad=30}`|` `|`edad`=`30`|