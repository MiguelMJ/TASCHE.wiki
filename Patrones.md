Los patrones TASCHE sirven tanto para reconocer cadenas de texto como para generarlas.
####- Contenidos
- [Patrón simple](#patrón-simple)
- [Patrón omisible](#patrón-omisible)
- [Patrón multiple](#patrón-multiple)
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

### Patroń múltiple
Reconoce y produce una de varias cadenas de texto. Se escribe entre paréntesis `()` separando las opciones con barras verticales `|`.

|Patrón|Reconoce / Produce|
|---|---|
|`texto (aquí|allí)`|· `texto aquí`<br>· `texto allí`|
|`Me (agrada\|gusta\|e(ncanta\|mociona)) tu compañía`|-`Me agrada tu compañía`<br>-`Me gusta tu compañía`<br>-`Me encanta tu compañía`<br>-`Me emociona tu compañía`<br>|
### Variable
Reconoce y produce el valor de una variable del estado interno del programa. Se escribe el identificador de la variable precedido por `$`.
Si, por ejemplo, la variable `nombre` contiene el valor `Miguel`, entonces:
`Hola, $nombre` reconoce y produce `Hola, Miguel`.
Los identificadores de las variables siguen las reglas léxicas de las variables de la familia de lenguajes C, C++ o Java.

### Variable dinámica
Reconoce cualquier cadena de texto y almacena su valor en una variable de texto. Produce el valor de la variable, igual que las variables normales. Se escribe el identificador de la variable precedido por `>`.
`Me llamo >nombre` reconoce, por 
  - `Me llamo Juan` (nombre = `Juan`)
  - `Me llamo Tony Stark` (nombre = `Tony Stark`)
  - `Me llamo Bond, James Bond` (nombre = `Bond, James Bond`)
### Script
Reconoce y produce el resultado de evaluar una _expresión_. Se escribe dicha _expresión_ entre llaves `{}`.
`{3 + 2}` reconoce y produce `5`.

Los patrones pueden combinarse entre sí, por ejemplo:
- `Hola, (amigo[ mío]|$nombre), qué tal[ estás[ (hoy|este día)]][?]`
- `Qué (tiempo|clima) hará en >lugar (dentro de|en) >num días[?]`
