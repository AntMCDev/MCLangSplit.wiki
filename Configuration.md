# Installation
Just place the mod JAR in the mods subdirectory in your Minecraft directory.

**Note:** If running on Fabric - this mod requires the Fabric API JAR

# Information
The mod supports Cloth Config (Fabric and Forge) and Modmenu (on Fabric) - which you can use to update these settings on-the-fly and have them dynamically reload the secondary language.

## Hotkey
By default, the "R" key will cycle though the 3 language modes, so you don't need to update the config manually to quickly switch language.

## Configuration JSON
As with most mods, the configuration can be found in the config subdirectory in your Minecraft directory - under the name mclangsplit.json

```json
{
    "language": "ja_jp",
    "ignoreKeys": ["menu.*"],
    "includeKeys": ["menu.singleplayer"],
    "ignoreTooltips": false,
    "mode": "BOTH"
}
```

- "language" - Must be a valid locale code that is supported by minecraft.
- "ignoreKeys" - An array a keys to match against (accepts a trailing * wildcard)
- "includeKeys" - An array a keys to match against (accepts a trailing * wildcard) - this overrides exclusions
- "ignoreTooltips" [true / false] - This is used to determine if tooltips should show dual languages
- "mode" - This is a toggle between the 3 language modes (original, alternate, both)

## Finding Language Codes
Minecraft language codes are documented at: [https://minecraft.fandom.com/wiki/Language](https://minecraft.fandom.com/wiki/Language) - under the "in-game" column