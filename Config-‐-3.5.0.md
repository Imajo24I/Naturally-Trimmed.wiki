This page applies to Naturally Trimmed versions ranging from 3.5.0 - latest.

## Config File and Config Screen

## Config Entries

### Trim Material Filter / `material_filter`

It's a lot of text if explained thoroughly like here, but in the end it's relatively simple, as can be seen in the examples.\
Don't be afraid to open an issue if there are any questions about this.

The filter is a list of rules, which can be used to filter out specific trim materials from being used.

Other than mod customization, this can also be used as to concisely filter no-texture trims, when the texture_validation_filtering isn't available.
For more info about missing-texture trims, see the mod's description.

#### Rules
- Each rule can apply to zero, one or more trim materials
- Each rule can either be whitelisting or blacklisting a trim material (`+`/`-`)
- Multiple rules can influence the same trim material
  - If this is the case, the first/top in the list rule will take precedence (first-match wins)
- By default, every trim material is whitelisted

When a trim material is blacklisted, it will no longer be considered by the mod for random trims.\
When a trim material is whitelisted, it will be considered and potentially used by the mod for random trims.

#### Rule Syntax
A rule consists of the source and a bit of meta-data.
The source is either a regex pattern, or minecraft tag.

Regex patterns allow you to do very advanced text search matching, meanwhile minecraft tags allow you to use the pre-existing minecraft tags.

The meta-data are these optional prefixes: `+`, `-`, `#`.

A `#` before the source, marks the source as a minecraft tag. The `#` is essentially an identifier to differentiate between regex patterns and minecraft tags.\
If there's no `#`, the source will be interpreted as a regex pattern. If there is, it will be interpreted as a minecraft tag.

You can specify whether a rule will be blacklisting or whitelisting, by adding a `+` (whitelisting) or `-` (blacklisting) prefix before the source.
If there's no black-/whitelist prefix, the filter will default to blacklisting.

The `+`/`-` prefixes must come before the `#` prefix, otherwise it will be an invalid rule.

```
-#c:gold

- => meta-data prefix to specify that the rule should blacklist
# => meta-data prefix to specify that the source is a minecraft tag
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

// Blacklist just diamond through a c:gold_and_diamond and c:gold tags
["+#c:gold", "-#c:gold_and_diamond"]
```

### Trim Pattern Filter / `pattern_filter`
The same as [Trim Material Filter](#trim-material-filter--material_filter) but for trim patterns