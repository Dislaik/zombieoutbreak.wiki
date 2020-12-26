#### Server-Side
```lua
Player.Identifier()
```
> *This function gets player identifier.*

#### Example
```lua
RegisterNetEvent(<Module:EventName>)
AddEventHandler(<Module:EventName>, function()
    local _Player = Player(source)
    local Identifier = _Player.Identifier()
    print(Identifier) Returns player identifier
end)
```