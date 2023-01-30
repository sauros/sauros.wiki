_**Dino, the package manager for Sauros is still under `HEAVY` development**_

Git repositories that contain sauros apps or packages that want to be able to be installed directly from dino must contain a `dino.saur` file at their top level detailing the location of the apps and packages within the repo. 

Example:

```
[var packages [list 
    "net"
]]
```