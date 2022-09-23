# IO

## Functions

`get_int`
`get_str`
`get_double`

# Math

## Constants

`pi` - 3.14159265359

`phi` - 1.61803398875

`e` - 2.71828182845

## Functions

The following functions are implemented and can take any number of parameters. If a single item is given a direct numerical value will be returned. If there is more than one item a list will be returned with the function having been run over each member of the parameters.

`log`
`log2`
`log10`
`sin`
`cos`
`tan`
`asin`
`acos`
`atan`
`sinh`
`cosh`
`tanh`
`asinh`
`acosh`
`atanh`
`exp`
`sqrt`
`ceil`
`floor`
`abs`

This function takes 2 and only 2 parameters. The first being the numerical value, and the second being the power to raise it to.

`pow`

# FS

The file system module is the minimum viable implementation of a filesystem interface. This should be updated to be more full featured, but for now the following functions are exposed:

## Functions

`cwd` - Retrieve the current working directory as a string

`ls` - Retrieve a list of strings representing all files and directories visible in the current working directory

`chdir` - Change the current working directory to some given string

`is_file` - Check a given string to see if its a file, returns 1 if it is, and 0 otherwise

`is_dir` - Same as is_file but for directories, with the same return data

`read` - Reads the contents of a file line by line and returns a list of strings with the file data

`write` - Given a file name and any number of non-lambda and non-list items

`app` - Append data to a given file after inserting a new line