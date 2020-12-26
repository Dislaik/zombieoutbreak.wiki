`<MODULE>/Data/Locales/<LANG>.lua`
```lua
Translations = {
    ["Test"] = "This is a example test"
}
```
*Load in a lua file*
```lua
LoadModuleTranslations("Data/Locales/" .. "<LANG>" .. ".lua")

print(Translate("Example:Test")) --Prints "This is a example test"
```


> **_NOTE:_**  You can see a example in `@zombieoutbreak/Modules/User/Example`
