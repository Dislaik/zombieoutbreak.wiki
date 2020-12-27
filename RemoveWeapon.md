#### Server-Side
```lua
Player.RemoveWeapon(WeaponName)
```
> *This function remove a weapon to player inventory*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| WeaponName | string | No | - | Weapon name |

#### Example
```lua
local _Player = Player(source)
_Player.RemoveWeapon("weapon_pistol")
```