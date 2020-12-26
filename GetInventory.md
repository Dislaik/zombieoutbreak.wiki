#### Server-Side
```lua
Player.GetInventory()
```
> *This function gets player inventory.*

#### Example
```lua
local _Player = Player(source)
local Inventory = _Player.GetInventory()
for i in pairs(Inventory) do
    print(i, Inventory[i]) -- Returns a table key-value of the player inventory
end
```