#### Server-Side
```lua
Player.RemoveWeaponAmmo(WeaponName, Ammo)
```
> *This function remove ammo from a weapon of player*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| WeaponName | string | No | - | Weapon name |
| Ammo | integer | No | - | Weapon ammo |

#### Example
```lua
local _Player = Player(source)
_Player.RemoveWeaponAmmo("weapon_pistol", 60)
```