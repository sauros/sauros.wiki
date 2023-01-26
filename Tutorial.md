## List Setup

Each executable bit of code is in a list denoted by `[]`. The first item in the list is the command/ function that is to be executed followed by the parameters to that command/ function. Each individual unit within a list is called a `cell` which takes on one of the following types : `symbol`, `list`, `lambda`, `string`, `integer`, `double`. These types are determined at runtime based on their definition. 

## Comments

All comments in Sauros start off with the `;` symbol. 

```
; Each of these lines will be ignored
; by the interpreter as they are for
; humans only
```
## Imports

Any valid `.sau` file can be imported via the `import` command as such:

```
[import "relative/path/to/some.sau"]
[import "/absolute/path/to/some/other.sau"]
```

## Packages

Packages are a way to extend sauros using groups of `.sau` files and/or shared libraries. Check out the [sau packages](https://github.com/bosley/sauros/wiki/Packages) wiki page to see how to make/ install them. 

Using a package can be done with the `use` keyword as so:

```
[use "random"]
[putln [random.uniform_int 0 100]]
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

; A list containing [3 4 5]
[var my_list [list 3 4 5]]
```

Variables _can_ be modified via the `var` command, but they can also be updated via the `set` command. The difference being that `var` will create / overwrite the object no matter what as long as the definition is valid, however, `set` requires that the variable has already been defined.

### Reflection

Basic type reflection can be done with the command `type` which will give back a string cell containing either `symbol`, `list`, `lambda`, `string`, `integer`, or `double` to indicate the type given.

```
> [var x -3.14]
-3.14 
> [type x]
real
```

### Type conversion

`as_int` - Attempt to convert a cell to an integer type
`as_real` - Attempt to convert a cell to a real type
`as_str` - Attempt to convert a cell to a string
`as_list` - Attempt to convert a cell to a list

```
[var x [as_int "3"]]
[putln [type x]]
```

### Naming Conventions

Variables can be made with most characters so some conventions have been made to help identify certain properties of a given variable. 

`@` prefixed - Any command/ function that has been added directly by a host application (not built into language.)

`::` joiner - Artificial scoping - A way to group variables together in a way thats not enforced by the interpreter.

Example:
```
[var my_imported_thing::A_VAR 45]

[var result [@my_added_function "Hello"]]
```

Note:

The Sauros application offers the following embedded cells:

```
@build - A string cell of the git hash of the current build
@version - A string cell of the current version of sauros
@args - A list cell that gives a list of stringed arguments that were fed to the application (excluding program name)
@entry_file - A string cell containing the name of the entry file for the program
@piped - A list cell containing any information that was given to the application via a pipe `cat file.txt | sauros file_handler.sau`
```

## Try

The try command catches errors thrown when processing a list and has an error occur. If no error occurs the value of the first list present as an argument to try is given, if an error occurs a temporary variable `$` is available in the second list present as an argument to try to detail the error. In the event of an error, the result of the second list is given.

```
[var y [try [+ 1 2 3] [
   [assert "this assert won't be executed" [== 0 1]]
]]]

; y now has the value 6

[var z [try [+ "can't add this" 100] [block
   [putln "The error that happened was: " $] ; The variable $ will not exist outside of the fail condition
   [-1] ; Telling the fail block to give the value -1
]]]

; z now has the value of -1
```

## Throw

Using throw, a runtime exception can be raised in Sauros. These exceptions can be caught by the above `try`.

```
[throw "The message"]
```

## Arithmetic

The base arithmetic operations are subtraction, addition, division, multiplication, and modulus. The symbols used to represent these are the standard symbols, but the use of them is what you'd expect out of LISP or any other list processing language.

```
; Set x to 21
[var x [+ 1 [* 10 2]]]
```

## Bitwise

`bw_and` 

`bw_or`

`bw_xor`

`bw_not`

`bw_lsh`

`bw_rsh`

## Assertions

Assertions are implemented to help with testing the development of Sauros, but they can be useful for ensuring conditions are met at run time. 
They are defined with `assert`, a string label, and the condition. If the assertion fails an exception will be thrown with the label being indicated in the exception.

```
[assert "My assertion label" 1]
```

## Exit

The exit command takes in one parameter and it must resolve to be an integer type. Anywhere an exit command is executed it will cease the program and the process will return the integer given.

```
[exit 1]
```

## Printing

The built-in printing mechanism in sauros is primitive, but useful. Using `put` or `putln` any number of items can be put on the screen via stdout. 

```
[put my_list 3 432.23 "Some thing"]
```

## Comparison operators

The following operators are implemented to compare integer/ double cells: `==`, `!=`, `<`, `>`, `<=`, `>=`, and for string comparisons `seq` and `sneq` can be used to determine if `strings equal` and `strings not equal` respectively.

## If statements

Ifs take the form `IF <condition> <true_list> <false_list>` and `IF <condition> <true_list>`. If the condition is evaluated to true then the `true_list` will be executed, and if a the condition evaluates to false and a `false_list` is present, it will be executed.

```
[if [> 10 2] [1] [0]]  ; If with a true and false list defined
[if [!= 4 3] [1]]      ; If with only a true list


> [var x -3.14]
-3.14 
> [if [seq "double" [type x]] [putln "its a double"] [putln "its not a double"]]
its a double
```

To negate a condition `not` can be used:

```
[if [not 0] [1]]
```
Along with not, there also exists `and` which checks to see if two conditionals are both true, `or` which checks if either of two conditionals are true, and `xor` which checks to see if one and only one of two given conditionals are true. 


## Loops

Loops take the form [loop (pre condition) (condition) (post condition) (body)]

**Explicit post condition**
```
[loop [var i 0] [< i 10] [set i [+ 1 i]] [put i]]
```

Loops can have their processing stopped with the `break` keyword at any time.

If the pre or post condition should be excluded an empty list such as `[]` may be used.

## Lambdas

Lambda defines a function. The command takes two lists after the `lambda` command. The first list being the parameters, the second being the lambda body.

Lambdas have their own internal environments for variables, but they can access the scope that they were called from as well. This permits variable shadowing and updating variables outside of the lambda. It is important to note again that the lambda captures the environment that they are `called` from not the environment that they are `defined` in. This means that lambdas in boxes can not update other box members without an external reference cell to the specific box instantiation. 

Due to lambdas containing their own environments, all parameters passed into a lambda are done so by copy, not by reference. As of writing this, it is intended to stay this way. This means any modifications performed on parameters will be to the lambda-local copy of the parameters. The only notable exception to this is `reference cells` which contain an internal reference that can be modified within a lambda.

```
[var add_two_integers [lambda [lhs rhs] [+ lhs rhs]]]
```

## Multi-list block

A simple way to execute multiple lists is to use `block`. This allows us to make multi-step loops and lambdas. 

## List operations

`set_at` - Set a specific index of a list directly : ```[set_at idx target_list value]```

`rev` - Reverse a list

`len` - Retrieve the length of a given list

`front` - Retrieve the first item of a given list

`back` - Retrieve the last item of a given list

`pop` - Remove an item from the end of a list

`push` - Add an item to the end of a list

`at` - Retrieve the cell at a given list's index, returns nil if index is out of range.

## Yield

The yield command ceases a processor and immediately returns whatever value is given to the yield. This means that if a `yield` is used in a lambda, the processing of the lambda will cease immediately and return a value. 

Using yield in a global space will cease the program and return the cell to the app executor which will disregard the value. If exiting the program and returning a status integer is desired use the `exit` command.

```
[var fn [lambda [] [block
    [var x 3]
    [yield x]   ; Lambda will cease operation here and yield x giving a value of 3
    [set x 10]
    [yield x]   ; This yield will not be reached
]]]
```

## Iterators

Iterating over a list can be done with `iter`. Whenever a list is iterated over.

Example:
```
[var my_list [list 1 2 3 4 5 6]]

[iter x my_list [block
   [set x [+ x 1]]
]]
```

In the above example `x` is a temporary variable that will shadow any existing `x` and directly represents an item in `my_list` and modification to the `x` will be directly reflected in `my_list` after the body of the iteration loop is completed. 

Like loops, iters can have their processing stopped with the `break` keyword.

## Box

Boxes can be used similarly to objects in other languages. They are called `box` here as there are some important differences between a classical object, and a sauros `box`. 

A `box` definition describes an environment to be instantiated when an object of said definition is created. This means that member methods (lambda) can be later altered to be a member variable that contains an integer. While this is a distinct difference, a similarity to classes that `box` has is that once defined, no more members may be added. 

Example:

```
; Define the box
[box my_box_b [block
   [var member_one]  ; Default not set for first two members
   [var member_two]
   [var member_three [lambda [] [putln "Member three called"]]]
]]

; Instantiate the box definition
[var the_box my_box_b]

; Set the members
[set the_box.member_one [lambda [a b c] [+ a b c]]]
[set the_box.member_two 42]

; Display the members
[putln [the_box.member_one 1 2 3]]
[putln [the_box.member_two]]
[the_box.member_three]
```

Will produce the following result:

```
6
42
Member three called
```
## true/ false/ nil/ is_nill

These items get their own section to clear things up. Each of the items (true, false, nil, is_nill) are built-in `functions` that return the values that are used to represent true, false, and nil, with the last of the `functions` being able to be used to check if a single variable is set to `nil`. 

Example:

```

[var my_item true]  ; This is invalid, and will fail. `var` does not allow non-variable and non-data members to be assignable.

; Instead, the following is what is wanted

[var my_item [true]] ; This calls the true function and returns the underlying representation of true (1)

```

The above example is representative of how `false`, and `nil` should also be used, with `is_nil` being used to see if something was created by the result of the `nil` function.

## Concurrency

Sauros has some baked in concurrency functionality!

Using the `async` and `chan` commands it is possible to launch a lambda in an asynchronous manner, and communicate with it in a safe way.

For example code showing how async and chans can work together check out examples/example_code/async

### async

The async keyword is used to define an asynchronous cell. These cells contain features needed to keep track of and interact with the asynchronously called lambda given to them on creation.

Example demonstrating the creation of an async cell:

```
[var my_handle [async [some_lambda]]]
```

The parameters to async are the variable name, and the list to execute. Since we want to ensure that the target is not required to be a lambda, the second parameter must be a list. This means that the actual asynchronous execution is that of the execution of a list, not just a function (lambda). - Note: If the list given to the lambda throws the async execution will fail silently.

All async cells contain the following methods you can use to interact it with them :

`wait` - Waits for the termination of the call, returns `1` when completed

`get` - Waits for the termination of the call, and returns the value produced by the given list

### thread

Similar to async in construction, but it starts up a thread. 

All thread cells have the following methods:

`is_joinable` Returns a boolean indicating if join can be ran on the target thread

`join` Returns true once the thread joins (may block if thread isn't complete)

`detach` Detach the thread

`get_id` Retrieve the thread id

### chan

Chan constructs for us a channel cell, that is, a cell that wraps a mutexed queue and permits the safe transmission of data to/from async lists being processed. 

```

; Remember that while chan takes no params it isn't syntactically correct to not-include the surrounding `[]`

[var my_channel [chan]]
```

Channels have the following methods attached to them to interact with them : 

`put` - Pushed a copy of a cell into the queue

`has_data` - Checks if the queue has cells that can be processed

`get` - Retrieve a cell from the queue

`drain` - Retrieve a list of all queued cells (emptying the channel)

### ref

A ref cell is a thread-safe reference cell that can be passed around to lambdas and threads/ async cells and used as a reference, that meaning, the caller and callee can update the value.

Methods on a ref cell:

`put` Put a value into the ref cell

`get` Retrieve the value of the ref cell


```
[var x [lambda [ref_item] [block
    [ref_item.put 3]
]]]

[var my_ref [ref 10]]

[x my_ref]

; Will display 3
[putln [my_ref.get]]
```

## A note on scopes

```
; Everything out here is a "global" scope

[var a 4]

[var fn [lambda [x] [block

    ; Everything in here can access the "global" scope
    [putln "global value (a): " a]

    ; But it also has its own so at the end of the function
    ; the environment in here is freed

    ; In typical languages everything in the global scope 
    ; prior to the definition of this function would be reachable
    ; while everything after in the global scope would be not reachable

    ; However, in sauros, everyting before the point of call to a function
    ; is accessable. This is beacuse the environment for the function is
    ; created at the moment it is called with whatever the current global
    ; environment contains. 
    [putln "global value defined after lambda, but before call (b): " b]

    ; In a threaded scenario this gets weird. 

    ; As a rule, don't rely on anything after the definition for 
    ; single threaded things, and for threaded things only do that
    ; but also ensure that everything is done via a channel `chan`
    ; to ensure things don't get wack

    ; Also note: lambda parameters are copied by value, so changing them
    ; within the function will not modify them externally
    ; - With the exception of "ref" cells 
    [set x 100]
    [putln "copied parameter (x) set to: " x]
]]]

[var b 22]

[var c 0]

[fn c]

[putln "item sent to lambda (c) is still: " c]
```