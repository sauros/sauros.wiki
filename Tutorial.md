## List Setup

Each executable bit of code is in a list denoted by `[]`. The first item in the list is the command/ function that is to be executed followed by the parameters to that command/ function. Each individual unit within a list is called a `cell` which takes on one of the following types : `symbol`, `list`, `lambda`, `string`, `integer`, `double`. These types are determined at runtime based on their definition. 

## Comments

All comments in Sauros start off with the `;` symbol. 

```
; Each of these lines will be ignored
; by the interpreter as they are for
; humans only
```

## Variables

Variables are defined by the `var` keyword as follows:

```
; A string
[var my_variable "This is an example of a \"String\" type"]

; A double
[var pi 3.14159]

; An integer (signed 64-bit)
[var answer 42]
```

## Loops

There are two variants of loops; one that has an explicit post condition, and another with no post condition.

**Explicit post condition**
```

[var i 0]
[loop [< i 10] [set i [+ 1 i]]
  [put i]
]

```

**No post condition**

The example here will run forever as `i` is not being increased at all. 
```

[var i 0]
[loop [< i 10]
  [put i]
]

```


