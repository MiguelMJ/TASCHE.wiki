Las expresiones TASCHE son un lenguaje de scripting minimalista. Sirven para manipular el estado interno del programa. Siempre se traducen a una cadena de texto.

#### Contenidos
- [Expresiones numéricas](#Expresiones-numéricas)
- [Expresiones textuales](#Expresiones-textuales)
- [Comparaciones numéricas](#Comparaciones-numéricas)
- [Comparaciones de texto](#Comparaciones-de-texto)
- [Operaciones lógicas](#Operaciones-lógicas)
- [Asignaciones](#Asignaciones)
- [Secuencia de expresiones](#Secuencia-de-expresiones)
- [Expresiones como condiciones](#Expresiones-como-condiciones)

### Expresiones numéricas 
Devuelven cadenas de texto númericas.
Devuelven el número resultado de las operaciones.
- Números naturales: `1`, `2`, `3`,`42`, etc.
- Variables precedidas por almohadilla: `#edad`, `#numero_entrada`. Si la variable contiene texto o está vacía, devuelve `0`.
- Operaciones aritméticas: `+`, `-`, `*`, `/`, `^`(potencia), `%`(módulo).
- Cualquier otra expresión contenida entre paréntesis `()`.
### Expresiones textuales
Devuelven cadenas de texto.
- Cadenas entre dobles comillas simples: `''texto''` (y no `"texto"`).
- Variables precedidas por arroba: `@nombre`, `@lugar`.
### Comparaciones numéricas
Devuelven `1` ó `0`.
- `-eq`: igual
- `-ne`: distinto
- `-lt`: menor
- `-le`: menor o igual
- `-gt`: mayor
- `-ge`: mayor o igual
### Comparaciones de texto
Devuelven `1` ó `0`.
- `==`: igual
- `!=`: desigual
### Operaciones lógicas
Devuelven `1` ó `0`.
- `!`: negación (not)
- `&&`: conjunción (and)
- `||`: disyunción (or)
### Asignaciones
Devuelven una cadena vacía.
- `@var =` asigna cualquier expresión a `var`.
- `#var =` asigna sólo una expresión numérica a `var`.

### Secuencia de expresiones
Las expresiones separadas por `;` se evalúan secuencialmente y devuelven la última de las expresiones evaluadas.

- `3+4; 12-3; 9*2` devuelve `18`.
- `#a = 8; #b = 3; #a % #b` devuelve `2`

### Expresiones como condiciones
Tanto en las operaciones lógicas como en la evaluación de las condiciones para las respuestas, el valor lógico de una expresión es verdadero si y solo si el valor que devuelve no es una cadena vacía y no tiene valor numérico 0.

_Ejemplos_
- Se evalúan como falso:
    -`0`
    - `000`
    - `''''`
    - `1 && 2 -ne 2`
    - `@variable_indefinida`
    - `#variable_con_texto`
- Se evalúan como verdadero:
    - `22`
    - `''azul''`
    - `''ab''==''ab'' || 0`
    - `@variable_no_nula`

