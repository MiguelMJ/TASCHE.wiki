TASCHE loads the answers from a JSON file. Every time it receives an user entry, it uses all possible responses, not stopping at the first valid one it finds. We will call this user input **question**.

#### Contents

- [Basic structure](#Basic-structure)
- [Simple answer](#Simple-answer)
- [Recursive response](#Recursive-response)
- [Default answers](#Default-answers)

### Basic structure

The JSON file must have the following structure:

```JSON
{
"init": "expression",
"responses": [      ]
}
```

- The `init` contains the expression that is evaluated at the start of the application. All initial values must be assigned here.
- `responses` contains the list of responses.

### Simple answer

```JSON
{
    "input": "pattern",
    "condition": "expression",
    "output": "pattern"
}
```

If the `input` pattern recognizes the user's question and the `condition` expression is evaluated to _true_, then the `output` pattern produces an answer.  

### Recursive response

```JSON
{
    "input": "pattern",
    "condition": "expression",
    "question": "pattern",
    "responses": [      ]
}
```

If the `input` pattern recognizes the user's question and the `condition` expression is evaluated to _true_, then an answer is sought from the `response` list, using the question produced by the `question` pattern. If the latter attribute is not specified, the same question is used as before.

Even if the pattern matches and the condition is met, these answers are not considered valid if none of the answers in `responses` is valid.

### Default answers

```JSON
{
    "condition": "expression",
    "output": "pattern"
},{
    "condition": "expression",
    "question": "pattern",
    "responses": [      ]
}
```

These answers are only considered when, in the current list of answers, no answer has been considered valid. They work in the same way as those described above, but they omit the recognition of an input pattern, limiting themselves to checking a condition.


#### Example

_example.json_

```JSON
{
"init": "Starting at {@location = ''lobby'';@location}\n",
"responses":[
    {
        "input": "where am I[?]",
        "condition": "1",
        "output": "You\\'re in $location"
    },{
        "input": "(move|go) to[ the] >new_dir",
        "condition": "1",
        "question": "$new_dir",
        "responses": [{
                        "input": "$location",
                        "condition": "1",
                        "output": "You\\'re already in $location"
                    },{
                        "condition": "1",
                        "output": "Moving to $new_dir.{@location = @new_dir}"
                    }]
    },{
        "input": "(quit|exit|bye)",
        "condition": "1",
        "output": "Exiting{#_TA_RUNNING_ = 0}"
    },{
        "condition": "1",
        "output": "I didn\\'t understand that"
    }]
}
```

Console output

```
Starting in the lobby
>move to the living room
Moving to living room.
>where am i?
You're in living room.
>move to the lobby
Moving in lobby.
>where am i
You're in lobby.
>go to the bathroom
Moving to bathroom.
>where am i
You're in bathroom.
>exit
Exiting
```
