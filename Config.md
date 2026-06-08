## Config File and Config Screen

## Config Entries

### Trim Material Filter List / `material_filters`

This is a list of filters, which can be used to specify which trim materials are allowed.

- Each filter can apply to zero, one or more trim materials
- Each filter can either be blacklisting or whitelisting a trim material
- Multiple filters can apply to the same trim material
  - If this is the case, the first/top filter will take precedence (first-match wins)
- By default, every trim material is whitelisted

A filter can either be a regex pattern, or a minecraft tag.
If filter contents is lead by a '#' (e.g. '#c:gold'), the filter will be interpreted as a minecraft tag. If there's no `#`, the filter will be interpreted as a regex pattern.

You can specify whether a filter will be blacklisting or whitelisting, by adding a `+` (whitelisting) or `-` (blacklisting) prefix to the filter.
If there's no black-/whitelist prefix, the filter will default to blacklisting.

Examples:
```
// Blacklist tag c:gold
["-#c:gold"]

// Blacklist everything but tag c:gold (regex pattern '.*' matches everything)
["+#c:gold", "-.*"]

// Blacklist just diamond through a c:gold_and_diamond and c:gold tags
["+#c:gold", "-#c:gold_and_diamond"]
```