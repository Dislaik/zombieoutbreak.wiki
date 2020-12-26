#### Server-Side
```lua
Player.GetSkin()
```
> *This function gets player inventory.*

#### Example
```lua
local _Player = Player(source)
local Inventory = _Player.GetInventory()
print(Inventory) -- Returns a table with the player inventory
```