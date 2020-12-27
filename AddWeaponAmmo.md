#### Server-Side
```lua
Player.AddWeaponAmmo(WeaponName, Ammo)
```
> *This function add ammo to a weapon of player*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| WeaponName | string | No | - | Weapon name |
| Ammo | integer | Yes | 0 | Weapon ammo |

#### Example
```lua
local _Player = Player(source)
_Player.AddWeaponAmmo("weapon_pistol", 60)
```