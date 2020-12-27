#### Server-Side
```lua
Player.ShowNotification(Message)
```
> *This function show a notification*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Message | string | No | - | Message content |

#### Example
```lua
local _Player = Player(source)
_Player.ShowNotification("Test")
```