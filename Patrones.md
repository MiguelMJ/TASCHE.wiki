Los patrones TASCHE sirven tanto para reconocer cadenas de texto como para generarlas. Los tipos de patrones son los siguientes:

#### Texto plano
Reconoce y produce directamente, sin tener en cuenta mayúsculas y minúsculas, una cadena de texto.

|Patrón|Reconoce|Produce|
|---|---|---|
|`texto aquí`|<ul><li>`texto aquí`</li><li>`TEXTO Aquí`</li><ul>|`texto aquí`|

#### Texto omisible
Reconoce y produce una cadena de texto, así como su ausencia. Se escribe entre corchetes `[]`.
`Texto[ aquí]` reconoce y produce tanto `Texto` como `Texto aquí`.

#### Opción múltiple
Reconoce y produce una de varias cadenas de texto. Se escribe entre paréntesis `()` separando las opciones con barras verticales `|`.
`Texto (aquí|allí)` reconoce y produce tanto `Texto aquí` como `Texto allí`.

#### Variable
Reconoce y produce el valor de una variable del estado interno del programa. Se escribe el identificador de la variable precedido por `$`.
Si, por ejemplo, la variable `nombre` contiene el valor `Miguel`, entonces:
`Hola, $nombre` reconoce y produce `Hola, Miguel`.
Los identificadores de las variables siguen las reglas léxicas de las variables de la familia de lenguajes C, C++ o Java.

#### Variable dinámica
Reconoce cualquier cadena de texto y almacena su valor en una variable de texto. Produce el valor de la variable, igual que las variables normales. Se escribe el identificador de la variable precedido por `>`.
`Me llamo >nombre` reconoce, por 
  - `Me llamo Juan` (nombre = `Juan`)
  - `Me llamo Tony Stark` (nombre = `Tony Stark`)
  - `Me llamo Bond, James Bond` (nombre = `Bond, James Bond`)
#### Script
Reconoce y produce el resultado de evaluar una _expresión_. Se escribe dicha _expresión_ entre llaves `{}`.
`{3 + 2}` reconoce y produce `5`.

Los patrones pueden combinarse entre sí, por ejemplo:
- `Hola, (amigo[ mío]|$nombre), qué tal[ estás[ (hoy|este día)]][?]`
- `Qué (tiempo|clima) hará en >lugar (dentro de|en) >num días[?]`
