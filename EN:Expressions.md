TASCHE expressions are a minimalist scripting language. They serve to manipulate the internal state of the program. They are always translated into a text string.

#### Contents

- [Numerical expressions](#Numerical-expressions)
- [Textual expressions](#Textual-expressions)
- [Numerical comparisons](#Numerical-comparisons)
- [Text comparisons](#Text-comparisons)
- [Logical operations](#Logical-operations)
- [Assignments](#Assignments)
- [Sequence of expressions](#Sequence-of-expressions)
- [Expressions as conditions](#Expressions-as-conditions)

### Numerical expressions 

They return numeric text strings.
They return the number resulting from the operations.

- Natural numbers: `1`, `2`, `3`, `42`, etc.
- Variables preceded by a pad: `#age`, `#entry_number`. If the variable contains text or is empty, return `0`.
- Arithmetic operations: `+`, `-`, `*`, `/`, `^`(power), `%`(module).
- Any other expression contained in brackets `()`.

### Textual expressions

They return text strings.

- Strings between double simple quotes: `''text''` (and not `"text"`).
- Variables preceded by at: `@name`, `@place`.

### Numerical comparisons

They return `1` or `0`.

- `-eq`: equals
- `-ne`: different
- `-lt`: minor
- `-le`: less than or equal to
- `-gt`: major
- `-ge`: greater than or equal to

### Text comparisons

They return `1` or `0`.

- `==`: equals
- `!=`: different

### Logical operations

They return `1` or `0`.

- `!`: negation (not)
- `&&`: conjunction (and)
- `||`: disjunction (or)

### Assignments

They return an empty string.

- `@var =` assigns any expression to `var`.
- `#var =` assigns only one numerical expression to `var`.

### Sequence of expressions

Expressions separated by `;` are evaluated sequentially and return the last of the evaluated expressions.

- `3+4; 12-3; 9*2` returns `18`.
- `#a = 8; #b = 3; #a % #b` returns `2`.

### Expressions as conditions

Both in logical operations and in the evaluation of conditions for the answer, the logical value of an expression is true if and only if the value it returns is not an empty string and does not have a numerical value of 0.

_Examples_

- They are evaluated as false:
  -`0`
  - `000`
  - `''''`
  - 1 && 2 -ne 2`
  - `@undefined_variable`
  - `#variable_with_text`
- They are evaluated as true:
  - `22`
  - `''blue''`
  - ``''ab''==''ab''` || 0`
  - `@variable_not_null`
