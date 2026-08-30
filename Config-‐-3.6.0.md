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

### Missing Texture Filtering
<details>
<summary>Details</summary>

See the [Missing-Texture Trims Page](https://github.com/Imajo24I/Naturally-Trimmed/wiki/Missing%E2%80%90Texture-Trims-%E2%80%90-3.6.0) for more context.
This is an option with three different possible values:

- Texture Validation (`TEXTURE_VALIDATION`):\
  Enables filtering trims by checking for the corresponding textures of the trim.\
  The benefit of this is that it strictly only filters out trims that will definitely not work.\
  However, this only works on the client, it won't be applied on dedicated servers, due to textures not being available. Instead, the mod will
fall back to Precautionary Filtering

- Precautionary Filtering (`PRECAUTIONARY):\
  The benefit of this is availability on dedicated servers and better performance compared to Texture Validation. Drawback is that it potentially filters out valid trims, unnecessarily limiting the amount of trims this mod can use.
    - Ensures no trim patterns by `elytra_trims` are used (`elytra_trims` adds trim patterns, that are only usable on elytras, into the trim pattern registry)
    - Ensures, if neither trim material nor pattern are vanilla, that both are from the same mod. This helps prevent no-texture trims, as they most often appear when both trim parts are from different mods

- None (`NONE`):\
  No filtering for missing-texture trims is done. Note that the other `trimFiltering` config entries still apply
</details>

### Trim Material Filter / `material_filter`
<details>
<summary>Details</summary>

It's a lot of text if explained thoroughly like here, but in the end it's relatively simple, as can be seen in the examples.\
Feel free to open an issue in this repository if there are any questions about this.

The filter is a list of rules, which can be used to filter out specific trim materials from being used.

#### Rules
- Each rule can apply to zero, one or more trim materials
- Each rule can either be whitelisting or blacklisting a trim material (`+`/`-`)
- Multiple rules can influence the same trim material
  - If multiple rules match the same trim material, the first matching rule takes precedence (first-match wins)
- By default, every trim material is whitelisted

When a trim material is blacklisted, it will no longer be considered by the mod for random trims.\
When a trim material is whitelisted, it will be considered and potentially used by the mod for random trims.

#### Rule Syntax
A rule consists of the source and optional prefixes.
The source is either a regex pattern, or minecraft tag.

Regex patterns allow you to do very advanced text search matching. They apply to the trim material identifier and test for a full match.\
Meanwhile minecraft tags allow you to use the pre-existing minecraft tags. If the tag contains the trim material, the rule will match.

These are the optional prefixes: `+`, `-`, `#`.

A `#` before the source, marks the source as a minecraft tag. The `#` is essentially an identifier to differentiate between regex patterns and minecraft tags.\
If there's no `#`, the source will be interpreted as a regex pattern. If there is, it will be interpreted as a minecraft tag.

You can specify whether a rule will be blacklisting or whitelisting, by adding a `+` (whitelisting) or `-` (blacklisting) prefix before the source.
While by default all trim materials are whitelisted, if there's no black-/whitelist prefix, the specific filter will default to blacklisting.

The `+`/`-` prefixes must come before the `#` prefix, otherwise it will be an invalid rule.

```
-#c:gold

- => prefix to specify that the rule should blacklist
# => prefix to specify that the source is a minecraft tag
c:gold => the source
```

#### Examples:
```
// The ["",""] part of the examples are json5 syntax. These are not necessary for the config screen entry, where just the raw rule can be used

// Blacklist everything
[".*"]

// Blacklist everything from the biomes_o_plenty mod
["-biomes_o_plenty:.*"]

// Blacklist tag c:gold
["-#c:gold"]

// Blacklist everything but tag c:gold (regex pattern '.*' matches everything)
["+#c:gold", "-.*"]

// Blacklist just diamond through a c:gold_and_diamond and a c:gold tag
["+#c:gold", "-#c:gold_and_diamond"]
```
</details>

### Trim Pattern Filter / `pattern_filter`
<details>
<summary>Details</summary>

The same as [Trim Material Filter](#trim-material-filter--material_filter) but for trim patterns
</details>