#### Server-Side
```lua
Player.GetSkin()
```
> *This function gets player skin.*

#### Example
```lua
local _Player = Player(source)
local Skin = _Player.GetSkin()
for i in pairs(Skin) do
    print(i, Skin[i]) -- Returns a table with the player inventory
end
```