This page applies to Naturally Trimmed versions ranging from 3.6.0 - latest.

## Viewing and Editing the Config

The config can be found either via the config file, or the config screen in minecraft.

Most config entries are self-explanatory and don't require much explanation. They are only listed here, though they are further documented in the descriptions inside the config file/screen.\
Those that do require some better documentation and explanation will be thoroughly mentioned on this page.

The config file can be found under `.minecraft/config/naturally_trimmed.json5` and uses the `json5` file format.\
The config screen requires YetAnotherConfigLib on all modloaders and additionally ModMenu on Fabric.

Compared to the config file, the config screen has utility buttons and is a lot more user-friendly. However, it doesn't allow viewing and editing the `trimFilter` config entry. This has to instead be done via the config file.

## Config Entries

### List of all config entries
<details>
<summary>Details</summary>

- enableTrimMobs
- enableTrimLootTables
- enableTrimTrades
- trimFiltering (category)
  - missingTextureFiltering
  - vanillaOnly
  - trimFilter
- trimMobs (category)
  - trimChance
  - pieceTrimChance
- trimLootTables (category)
  - trimChance
- trimTrades (category)
  - trimChance
  - minLevel

</details>

### Missing Texture Filtering / `missingTextureFiltering`
<details>
<summary>Details</summary>

See the [Missing-Texture Trims Page](https://github.com/Imajo24I/Naturally-Trimmed/wiki/Missing%E2%80%90Texture-Trims-%E2%80%90-3.6.0) for more context.
This is an option with three different possible values:

- **Texture Validation** (`TEXTURE_VALIDATION`):\
  Enables filtering trims by **checking for the corresponding textures** of the trim.\
  The benefit of this is that it strictly only filters out trims that will definitely not work.\
  However, this only works on the client, it won't be applied on dedicated servers, due to textures not being available. Instead, the mod will
fall back to Precautionary Filtering

- **Precautionary Filtering** (`PRECAUTIONARY`):\
  The benefit of this is availability on dedicated servers and better performance compared to Texture Validation. Drawback is that it potentially filters out valid trims, unnecessarily limiting the amount of trims this mod can use.
    - **Ensures no trim patterns by `elytra_trims` are used** (`elytra_trims` adds trim patterns, that are only usable on elytras, into the trim pattern registry)
    - **Ensures, if neither trim material nor pattern are vanilla, that both are from the same mod.** This helps prevent no-texture trims, as they most often appear when both trim parts are from different mods

- **None** (`NONE`):\
  **No filtering** for missing-texture trims is done. Note that the other `trimFiltering` config entries still apply
</details>

### Trim Filter / `trimFilter`

<details>
<summary>Details</summary>

This config entry is a filter used to configure, which trims the mod randomly chooses from.

The explanation below is fairly detailed, but the underlying concept is simple. There are multiple examples at the bottom to show basic capabilities.\
Feel free to open an issue in this repository if there are any questions about this.


The filter consists of a list of **filter rules**.

#### Filter Rules
Filter rules contain data that specifies which trims the rules match. Affected trims will then be either whitelisted or blacklisted by the rule.

Each rule consists of following properties:
- **Direction** -> whether the rule whitelists or blacklists matching trims
- **Material Source** -> will be matched against the material of the trim
- **Pattern Source** -> will be matched against the pattern of the trim

A rule affects a given trim only, if both its material source and pattern source match **and** if no earlier rule already matched the given trim.

This "first-match wins" allows for example for:
Rule A whitelist a specific trim
Rule B blacklists everything
-> Everything is blacklisted, except the trims Rule A matched, which are whitelisted and will used by the mod

Rules are evaluated in a top-down-order.
- A rule can match 0, 1 or more trims
- Multiple rules may match the same trim -> The first rule wins, later ones are ignored for already matched trims
- By default, every trim is whitelisted

Whitelisted trims will be considered by the mod for usage, blacklisted ones won't be considered.

#### Filter Source
A source is either a regex pattern or a minecraft tag:

- **Regex Patterns** allow you to do advanced text matching - Regex Pattern must match the given material or pattern string in full
- **Minecraft Tags** allow you to reuse existing (vanilla or modded) minecraft tags. Matches when the given material or pattern contains the tag

A source starting with `#` is treated as a minecraft tag. A source without is treated as a regex pattern.

#### Examples:
```json5
// Blacklist everything (".*" is a regex that matches everything)
[
  {
    "direction": "Blacklist",
    "materialSource": ".*",
    "patternSource": ".*"
  }
]

// Blacklist every trim where the material or pattern is from biomes_o_plenty
[
  // Blacklists every trim whose material is from biomes_o_plenty 
  {
    "direction": "Blacklist",
    "materialSource": "biomes_o_plenty:.*",
    "patternSource": ".*"
  },
  // Blacklists every trim whose pattern is from biomes_o_plenty
  {
    "direction": "Blacklist",
    "materialSource": ".*",
    "patternSource": "biomes_o_plenty:.*"
  }
]

// Blacklist every trim with a material tagged "c:gold"
[
  {
    "direction": "Blacklist",
    "materialSource": "#c:gold",
    "patternSource": ".*"
  }
]

// Blacklist every trim except trims with a material tagged "c:gold"
[
  // Whitelist every trim with a material tagged "c:gold"
  {
    "direction": "Whitelist",
    "materialSource": "#c:gold",
    "patternSource": ".*"
  },
  // Blacklist every trim
  {
    "direction": "Blacklist",
    "materialSource": ".*",
    "patternSource": ".*"
  }
]

// Blacklist every trim except a few specific ones
[
  {
    "direction": "Whitelist",
    "materialSource": "minecraft:netherite",
    "patternSource": ".*flow"
  },
  {
    "direction": "Whitelist",
    "materialSource": "minecraft:gold",
    "patternSource": "minecraft:silence"
  },
  {
    "direction": "Blacklist",
    "materialSource": ".*",
    "patternSource": ".*"
  }
]
```

</details>