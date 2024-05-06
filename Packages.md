## Introduction

You can require packages and other files within your Lua script. This will make it easier to separate game logic.

## Example 1

Let's say we have a file, `data/scripts/variables.lua`:

```
variables = {
  speed = 10,
  gravity = {
    x = 0,
    y = 100
  }
}

return variables
```

We can import this file and the variables in a script that is already being executed by Spark (e.g. `spark.lua`):

```
local variables = require "variables"

print(variables.speed)
print(variables.gravity.x)
print(variables.gravity.y)
```

> [!NOTE]
> Due to the nature of Lua's package loader, we could also place our `variables.lua` in its own directory of its name (e.g. `data/scripts/variables/variables.lua`, and it will be discovered without modification to the code example for `spark.lua`. When creating larger packages this kind of structure will help keep things contained.