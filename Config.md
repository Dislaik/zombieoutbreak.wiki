`<MODULE>/Data/Config.lua`
```lua
Config = {}
Config.Test = "Example config test"
```
*Load in a lua file*
```lua
local Config = LoadModuleConfig("Data/Config.lua")

print(Config.Test) -- Prints "Example config test"
```
> **_NOTE:_**  You can see a example in `@zombieoutbreak/Modules/User/Example`
