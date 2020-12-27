#### Server-Side
```lua
Player.HasItem(Item)
```
> *This function determines if the player has a certain item.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Item | string | No | - | Item name |

#### Example
```lua
local _Player = Player(source)
local HasItem, Count = _Player.HasItem("item")
if HasItem then
   print("Player has item x".. Count .." in his inventory")
end

-- or

if _Player.HasItem("item") then
    print("Player has item in his inventory")
end

```