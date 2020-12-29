#### Client-Side
```lua
Register.Clothes(Item, Sex, Component, DrawableId)
```
> *This function register an item how a usable clothes.*

#### Arguments
| Argument | Type | Optional | Default Value | Explanation |
|----------|------|----------|---------------|-------------|
| Item | string | No | - | Item that can be usable |
| Sex | string | No | - | Clothes for player sex |
| Component | integer | No | - | Component of skin |
| DrawableId | integer | No | - | DrawableId of component |

#### Components
| Component | Id |
|-----------|-----|
| Hat | 0 |
| Glasses | 1 |
| Earrings | 2 |
| Watch | 3 |
| Bracelet | 4 |
| Mask | 5 |
| Accessory | 6 |
| Tshirt | 7 |
| Gloves | 8 |
| Armor | 9 |
| Bag | 10 |
| Pants | 11 |
| Shoes | 12 |

#### Example
```lua
Register.Clothes("test", "Male", 0, 52)
Register.Clothes("test", "Female", 0, 55)
```