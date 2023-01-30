Sauros applications can be created as simple scripts by having a single `saur` file be handed to sauros manually, or by adding the `#!/path/to/sauros` as the first line of the script with execution permissions given to the script.

Applications can also be made as a directory containing `saur` files and packages. 

TO make a directory-based application, a directory must contain an `app.saur` file that details the entry file, and an optional `requirements` list.

Example:

```
[var app_name "my_app"]

[var authors "<your name here>"]
[var license "<license>"]

[var requires [list 
    "std"
    "fmt"
    "io"
    "os"
]]

[var entry "main.saur"]
```

A good example of a sauros app built this way is [Dino](https://github.com/sauros/dino), the package manager. 

These application types can be ran by manually calling their `entry` file, or by calling sauros on the directory itself. 

To easily create a stubbed out application you can use `sauros --new-app my_app`


