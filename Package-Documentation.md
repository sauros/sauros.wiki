# Packages

Sauros packages are groups of sauros code and optionally, shared libs, that can be imported into sauros to add functionality. 

Packages are installed to the `SAUROS_HOME` environment variable, but they can also be imported if they are in the same directory as the sauros application.

The packages documented here are the "sauros core packages" that are maintained to ensure compatibility with sauros as it grow/ evolves.


# signal

Intercepts system signals and pipes them to specified lambdas 

**operational notes**

If an exception is thrown within the signal handler lambda that is given, the signal package will display the error and kill program execution.

## variables

```
[var hup 1]     ; Hangup
[var int 2]     ; Interrupt process
[var quit 3]    ; Quit process
[var ill 4]     ; Illegal instruction
[var trap 5]    ; Trace trap
[var abrt 6]    ; Abort
```

All variables accessible via `signal`

**example**:

```
[putln [signal.abrt]]
```

## set_handler_all

**description**: Set the handler for all signals to a lambda function

**parameters**: `target_fn`

 - target_fn : A lambda that receives an integer that will be called when a signal is intercepted

**returns**: True upon setting handler

**example**:

```
[use "signal"]
[var sig_handler [lambda [sig] [block
    [putln ""]
    [putln "Received signal: " sig]
    [exit 0]
]]]
[signal.set_handler_all sig_handler]
```

## set_handler

**description**: Set the handler for a signal to a lambda function

**parameters**: `sig_num`

**parameters**: `target_fn`

 - sig_num : The specific signal number to handle 

 - target_fn : A lambda that receives an integer that will be called when a signal is intercepted

**returns**: True upon setting handler

**example**:

```
[use "signal"]
[var sig_handler [lambda [sig] [block
    [putln ""]
    [putln "Received signal: " sig]
    [exit 0]
]]]

; Handle the interrupt signal
[signal.set_handler signal.int sig_handler]
```


# file_io
A file i/o package that makes file operations simple

## get_handle

**description**: Generate a file handle for a given file

**parameters**: `file_name` 

 - file_name: A string containing the path to a file to get a handle of

**returns**: A box object containing methods to interact with the file

**example**:

```
[var handle [file_io.get_handle "/tmp/test.data"]]
```

### .open

**description**: Open the file

**parameters**: None

**returns**: `true` if success, throws otherwise 


### .close

**description**: Close the file

**parameters**: None

**returns**: `true`


### .seek

**description**: Seek to a location in the file

**parameters**: Integer index of location to jump to in the file

**returns**: True if seek success, false otherwise


### .get_pos

**description**: Retrieve the current location in the file

**parameters**: None

**returns**: `nil` if the file isn't opened, integer containing the position otherwise


### .get_size

**description**: Retrieve the current size of the file in bytes

**parameters**: None

**returns**: `nil` if the file isn't opened, integer containing the size otherwise

### .get_n

**description**: Retrieve `n` bytes from the file at the current location

**parameters**: Integer representing `n` number of bytes to read

**returns**: `nil` if the file isn't opened, string with bytes up-to `n`

### .get_line

**description**: Read file data until the end of the current line

**parameters**: None

**returns**: A string containing read data

### .write_string

**description**: Write a string to the file at the current location

**parameters**: The string to write to file

**returns**: `nil` if the file isn't opened, `true` otherwise


# fmt

The format (fmt) package's purpose is to encode cells into strings, and to ensure that chars in sauros that have a specific purpose are translated properly to be displayed on the screen.

## string

**description**: Encodes special characters into a string (`\n` `\t` `\r` etc)

**parameters**: `string`

 - string : string containing escaped chars that needs to be formatted for the user

**returns**: formatted string 

**example**:

```
[var example [fmt.string"\t first line \n second line"]]
```

**notes**:

This function is used specifically to format human output to a string

## encode

**description**: Encodes cells and special characters (as mentioned above) into a string

**parameters**: `string, data`

 - string : string containing escaped chars and markers (`%`) to place cells
 - data : data to be embedded into the string

**returns**: formatted string 

**requires**: Equal number of cells in `data` as number of cell markers in `string`

**example**:

```
[var real_data 3.14159]
[var int_data 32]
[var formatted [fmt.encode "real_data: %, int_data: %" [list real_data int_data]]]
```

**notes**:

The cell placement marker `%` can be escaped with a `\` to ensure that it is placed into the resulting string and ignored as a placement marker.


## join

**description**: Takes in a list and makes a string from all of its elements

**parameters**: `source`

 - source: The source list to generate a string with

**returns**: string

**example**:

```
[var x [fmt.join [list 1 2 3 4 " five " 6 7 8 ]]

; x = "1234 five 678"
```

## expand

**description**: Split a string into a list of its individual piece strings

**parameters**: `source`

 - source: The source string to generate a list with

**returns**: string

**example**:

```
[var x [fmt.expand "abcde"]]

; x = [ "a" "b" "c" "d" "e" ]
```

## split

**description**: Split a string into a list of strings around a delimiter

**parameters**: `source` `delimiter`

 - source: The source string
 - delimiter: The value to split the string by

**returns**: string

**example**:

```
[var x [fmt.split "hello, world" ","]]

; x = [ "hello" " world" ]
```

# io

The io package enables retrieving ints/ reals/ and strings from a user in a way that doesn't permit incorrect data types being brought in via a prompting loop that checks the data until it is valid.

## get_int

**description**: Retrieves a valid integer from the user

**parameters**: `prompt` 

 - prompt: A string to prompt the user with while awaiting input

**returns**: an integer

**example**:

```
[var example [io.get_int "please enter an integer> "]]
```

## get_real

**description**: Retrieves a valid real from the user

**parameters**: `prompt` 

 - prompt: A string to prompt the user with while awaiting input

**returns**: a real (double)

**example**:

```
[var example [io.get_real "please enter a real> "]]
```

## get_string

**description**: Retrieves a valid string from the user

**parameters**: `prompt` 

 - prompt: A string to prompt the user with while awaiting input

**returns**: a string 

**example**:

```
[var example [io.get_string "please enter a string> "]]
```

# os

A package that enables the interaction with the host operating system.

## copy

**description**: Copy something from a source to a destination

**parameters**: `source` `destination`

 - source: A string containing the path to the item to be copied
 - destination: A string containing the path to the destination

**returns**: A boolean value to indicate success

**example**:

```
[os.copy source destination]
```

## chdir

**description**: Change working directory

**parameters**: Directory to change to

**example**:

```
[os.chdir "/tmp"]
```


## cwd

**description**: Retrieve the current working directory

**parameters**: none

**example**:

```
[putln [os.cwd]]
```


## ls

**description**: List everything in a given directory, or directories

**parameters**: `dir`

 - dir: A string, or list of strings to execute the command over

**returns**: A list of lists that each contain the directory the command was issued over, followed by the results pertaining to that directory

**example**:

```
[os.ls "/tmp"]
[os.ls [list "/tmp" "/"]]
```

## mkdir

**description**: Make a directory, or directories

**parameters**: `dir`

 - dir: A string, or list of strings to execute the command over

**returns**: A list of lists that each contain the directory the command was issued over, followed by the results pertaining to that directory

**example**:

```
[os.mkdir "/tmp/moot"]
[os.mkdir [list "/tmp/moot" "/home/moot"]]
```

## delete

**description**: Delete an empty directory

**parameters**: `dir`

 - dir: A string, or list of strings to execute the command over

**returns**: A list of lists that each contain the directory the command was issued over, followed by the results pertaining to that directory

**example**:

```
[os.delete"/tmp/moot"]
```

**note**: This function can only delete an empty directory, it will return `0` if it can't delete the target

## delete_all

**description**: Delete a directory and everything it contains recursively

**parameters**: `dir`

 - dir: A string, or list of strings to execute the command over

**returns**: A list of lists that each contain the directory the command was issued over, followed by the results pertaining to that directory

**example**:

```
[os.delete_all"/tmp/moot"]
```


## is_file

**description**: Checks if a given string is a file

**parameters**: `path`

 - path: A string indicating the path of something to check if it is a file

**returns**: A boolean representing if the item exists as a file

**example**:

```
[os.is_file "/tmp/moot.txt"]
```

## is_dir

**description**: Checks if a given string is a directory

**parameters**: `path`

 - path: A string indicating the path of something to check if it is a directory

**returns**: A boolean representing if the item exists as a directory

**example**:

```
[os.is_dir "/tmp/"]
```


## exists

**description**: Checks if a given string is a file or directory

**parameters**: `path`

 - path: A string indicating the path of something to check if it is a file or directory

**returns**: A boolean representing if the item exists as a file or directory

**example**:

```
[os.is_file "/tmp/"]
```

## file_append

**description**: Append a string or list of strings to a given file

**parameters**: `file` `data`

 - file: The file to append to
 - data: The data to append to the file

**returns**: A boolean representing success

**example**:

```
[os.file_append "/tmp/moot" "Some text"]
[os.file_append "/tmp/moot" [list "Some text" " and more text"]]
```

## file_write

**description**: Overwrite a file with a string or list of strings

**parameters**: `file` `data`

 - file: The file to write to
 - data: The data to write to the file

**returns**: A boolean representing success

**example**:

```
[os.file_write "/tmp/moot" "Some text"]
[os.file_write "/tmp/moot" [list "Some text" " and more text"]]
```

## file_read

**description**: Read an entire file line-by-line into a list of strings

**parameters**: `file`

 - file: The file to read into a list

**returns**: A list of strings containing the lines from the file, or `nil` if the file can not be read

**example**:

```
[os.file_read "/tmp/moot.txt"]
```

## clear_screen

**description**: Clears the terminal

**example**:

```
[os.clear_screen]
```

## get_env

**description**: Get an environment variable

**parameters**: `variable`

 - variable: A string indicating the environment variable to get

**returns**: A string containing the data pulled from the environment unless it does not exist, then an empty string is returned

**example**:

```
[os.get_env "PATH"]
```

## sleep_ms

**description**: Sleep for some milliseconds

**parameters**: `time`

 - time: A numerical value indicating how many milliseconds to sleep

**returns**: The integer 1 upon completion

**example**:

```
[os.sleep_ms 1000]
```

## path_join

**description**: Concatenate two strings that represent filesystem paths in a platform agnostic way

**parameters**: `lhs` `rhs`

 - lhs: A string that represents part of the path
 - rhs: Another string that represents part of a path

**returns**: Concatenated path string 

**example**:

```
[os.path_join "/tmp" "some_file.txt"]
```

## path_get_filename

**description**: Retrieve the last item at the end of a filesystem path

**parameters**: `path`

 - path: A string that represents a system path

**returns**: Last item in filesystem path

**example**:

```
[os.path_get_filename "/tmp/moot.txt"]

>>> moot.txt
```



## path_get_abs

**description**: Retrieve the absolute path of a given dir

**parameters**: `path`

 - path: A string that represents a system path

**returns**: Full path of dir or file

**example**:

```
[os.path_get_abs "./"]
```





# random

The random package generates various expressions of randomized data

## string

**description**: Generate a random string

**parameters**: `length`

 - length: The length (integer) of a string to generate

**returns**: A random string of given length

**example**:

```
[random.string 10]
```



## alpha_string

**description**: Generate a random alphanumeric string

**parameters**: `length`

 - length: The length (integer) of a string to generate

**returns**: A random string of given length

**example**:

```
[random.alpha_string 10]
```

## sourced_string

**description**: Generate a random string containing data randomly selected from a source string

**parameters**: `source_string ` `length`

 - source_string: A non-empty string of chars that will be used to create a random string
 - length: The length (integer) of a string to generate

**returns**: A random string of given length

**example**:

```
[random.sourced_string "Some data that can be randomly selected" 100]
```

## uniform_int

**description**: Generate a random integer

**parameters**: `min` `max`

 - min: An integer (>= 0) that represents the minimum possible generated number
 - max: An integer (> min) that represents the maximum possible generated number

**returns**: A random integer

**example**:

```
[random.uniform_int 0 1000]
```

## uniform_real

**description**: Generate a random real

**parameters**: `min` `max`

 - min: A real number (>= 0.00) that represents the minimum possible generated number
 - max: A real number (> min) that represents the maximum possible generated number

**returns**: A random real

**example**:

```
[random.uniform_real0 1000]
```

# time

The time library gives the ability to get time stamps (milliseconds) since epoch, calculate their differences, and convert them to UTC time. It also gives the ability to get the current UTC time without stamping.

## stamp

**description**: Retrieve the current unix time (milliseconds)

**parameters**: none

**returns**: Integer representing the current unix time

**example**:

```
[var example [time.stamp]]
```

## diff_sec

**description**: Retrieve the difference between two stamps in terms of seconds

**parameters**: `start` `end`

 - start: The start timestamp (milliseconds)
 - end: The end timestamp (milliseconds)

**returns**: Difference in seconds unless start >= end, then `0` is returned

**example**:

```
[var start [time.stamp]]
[var end [time.stamp]]
[var example [time.diff_sec start end]]
```

## stamp_to_utc

**description**: Convert a time stamp to UTC time

**parameters**: `stamp`

 - stamp: The timestamp to convert to UTC

**returns**: A string of the current UTC time

**example**:

```
[var stamp [time.stamp]]
[var example [time.stamp_to_utc stamp]]
```

## get_utc

**description**: Retrieve a string of the current UTC time

**parameters**: none

**returns**: A string of the current UTC time

**example**:

```
[var example [time.get_utc]]
```

# math

The math package offers up multiple functions and constants. For the sake of brevity it will be assumed that the reader knows what the functions do. All except `pow` take a single parameter, with `pow` taking `base` and then `power` as its parameters

## constants

The following constants are placed into the math module, accessible under `math.`
```
[var pi "3.14159265359"]
[var phi "1.61803398875"]
[var e "2.71828182845"]
```

## function list
 - log
 - log
 - log2
 - log10
 - sin
 - cos
 - tan
 - sinh
 - cosh
 - tanh
 - asin
 - acos
 - atan
 - asinh
 - acosh
 - atanh
 - exp
 - sqrt
 - ceil
 - floor
 - abs
 - pow








