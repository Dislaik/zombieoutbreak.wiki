#### Server-Side
```lua
Player.RemoveItem(Item, Count)
```
> *This function remove items to player inventory*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Item | string | No | - | Item name |
| Count | integer | No | - | Item count |

#### Example
```lua
local _Player = Player(source)
_Player.RemoveItem("<Item>", 1)
```