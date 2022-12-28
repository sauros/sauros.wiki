# fmt

The format (fmt) package's purpose is to encode cells into strings, and to ensure that chars in sauros that have a specific purpose are translated properly to be displayed on the screen.

## Functions

### string

**description**: Encodes special characters into a string (`\n` `\t` `\r` etc)

**parameters**: `string`

**returns**: formatted string 

**example**:

```
[var example [fmt.encode "\t first line \n second line"]]
```

**notes**:

This function is used specifically to format human output to a string

### encode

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

