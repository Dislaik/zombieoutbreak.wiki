#### Server-Side
```lua
Player.CanCarryItem(Item, Count)
```
> *This function determine if you can carry an item.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Item | string | No | - | Item name |
| Count | integer | No | - | Item count |

#### Example
```lua
local _Player = Player(source)
if _Player.CanCarryItem("<Item>", 1) then
    _Player.AddItem("<Item>", 1)
else
   print("Player can't carry more items")
end
```