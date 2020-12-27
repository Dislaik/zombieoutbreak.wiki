#### Server-Side
```lua
Player.HasWeapon(WeaponName)
```
> *This function determines if the player has a weapon.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| WeaponName | string | No | - | Weapon name |

#### Example
```lua
local _Player = Player(source)
if _Player.HasWeapon("weapon_pistol") then
    print("Player has pistol in his inventory")
end

```