TASCHE patterns are used both to recognize text strings and to generate them.
#### Contents
- [Simple pattern](#simple-pattern)
- [Omissible pattern](#omissible-pattern)
- [Multiple pattern](#multiple-pattern)
- [Variable](#variable)
- [Dynamic variable](#dynamic-variable)
- [Script](#script)

### Simple pattern
Recognizes a text string regardless of upper or lower case. Produces text as it is written. It is written as plain text.

|Pattern|Recognizes|Produces|
|---|---|---|
|`text here`|- `text here`<br>- `TEXT Here`|`text here`|

### Omissible pattern
It recognizes and produces a text string, as well as its absence. It is written in square brackets `[ ]`.

|Patron| Recognizes / Produces|
|---|---|
|`text [here]`|- `text here`<br>- `text`|
|`There was a [big [brown ]] dog` | -`There was a dog`<br> -`There was a big dog`<br> -`There was a big brown dog`<br> |

### Multiple pattern
Recognizes and produces one of several text strings. It is written in parentheses `()` separating options with vertical slashes `|`.

|Pattern| Recognizes / Produces|
|---|---|
|`text (here\|there)` | - `text here`<br>- `text there`|
|`I (l(ike\|ove)\|enjoy) your company` | -`I like your company`<br> -`I love your company` <br>-`I enjoy your company`|

### Variable
Recognizes and produces the content of a program variable. The variable identifier is written, preceded by `$`.

|Variable|Content|
|---|---|
|`Name`|`Miguel`|
|`Place`|`Spain`|

|Patron| Recognize / Produce|
|---|---|
|`"Hello, $nombre"`| `"Hello, Miguel"` |
|`We're in $lugar`| `We're in Spain` |

The variable identifiers follow the lexical rules of the variables of the C, C++ or Java family of languages.

### Dynamic variable
Dynamic variables are the first way to modify the content of the program variables. To produce an output, they work just like the normal variables described above, but to recognize a user input, they take the value needed for the pattern to fit that input.
They are written as the variable identifier, preceded by `>` or `>.`.

|Pattern|Recognizes|Assigns|
|---|---|---|
|`My name >nombre`|- `My name John`<br>- `My name John Doe`<br>- `My name Bond, James Bond`|- `nombre`=`John`<br>- `nombre`=`John Doe`<br>- `nombre`=`Bond, James Bond`|

The difference between using `>` and `>.` is the length that the variable chooses. With `>`, it will fit the longest possible pattern and with `>.` the shortest. The variables on the left have priority for choosing length.

|Pattern| Recognizes|Assigns|
|---|---|---|
|`>p1 >p2 >p3`|`one two three four`|- `p1`=`one two`<br>- `p2`=`three`<br>- `p3`=`four`|
|`>.p1 >p2 >p3`|`one two three four`|- `p1`=`one`<br>- `p2`=`two three`<br>- `p3`=`four`|

### Script
Recognizes and produces the result of evaluating a _expression_. They also serve to modify the state of the variables. They are written between `{}` braces.
The _expressions_ are explained in detail [here](/MiguelMJ/TASCHE/wiki/EN:Expressions). 

|Pattern|Produce/Recognize|Assign|
|---|---|---|
|`{3 + 2}`|`5`| - |
|`{@age=30}`|` `|`age`=`30`|

