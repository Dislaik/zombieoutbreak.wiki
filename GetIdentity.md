#### Server-Side
```lua
Player.GetIdentity()
```
> *This function gets player identity.*

#### Data
| Data | Type | Explanation |
|------|------|-------------|
| Name | string | Player Name |
| Date Of Birth | string | Player Date of Birth |
| Sex | string | Player Gender |
| Occupation | string | Player Occupation |

#### Example
```lua
local _Player = Player(source)
local Identity = _Player.GetIdentity()
for i in pairs(Identity) do
    print(i, Identity[i]) -- Returns a table key-value of the player identity
end
```