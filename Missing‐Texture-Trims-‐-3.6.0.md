This page applies to Naturally Trimmed versions ranging from 3.6.0 - latest.

## Missing-Texture Trims

Missing-Texture Trims are armor trims, that don't have any valid corresponding texture.\
This means, when they are applied to an armor piece, the armor piece will also have no texture and will fall back to the missing-textures texture.\
This texture looks like a 2x2 magenta-black checkerboard.

This is an issue you may see regularly when using this mod under certain conditions.

## Typical Circumstances

This issue typically appears under one of these circumstances:
- Missing-Texture Filtering is specifically set to `None` ***and*** two separate trim material/-and pattern-adding mods are installed ***and*** both of these aren't explicitly compatible with each other -> The mod already tries to avoid the issue using the mentioned config entry. Setting it to `None` means intentionally disabling built-in ways to avoid the issue
- Environment is Dedicated Server ***and*** biomes_o_plenty is installed ***and*** another (currently unknown, seemingly not-so popular) 3rd mod is installed -> There are multiple reports that potentially biomes_o_plenty is triggering this issue. However, I've never been able to reproduce this issue, due to a lack of info. I suspect another 3rd mod is at play here. If you encounter this, please create an issue in this projects issue-tracker!

As can be seen, these circumstances are quite niche and should typically not be a problem. If you *do* encounter the issue, please create an issue in this projects issue-tracker.

## How to avoid

This mod already avoids this issue in multiple ways:

- **Missing-Texture Filtering:**\
  Config Entry that specifies which built-in filtering to use, for filtering out missing-texture trims.\
  [See the documentation about this config entry](https://github.com/Imajo24I/Naturally-Trimmed/wiki/Config-%E2%80%90-3.6.0#missing-texture-filtering--missingtexturefiltering)

- **Further filtering:**\
  There are several other config entries to filter the trims the mod uses: `trimFilter` and `vanilla_only`.\
  They allow fine control for you over the trims. If even with the help of missing-texture filtering missing-texture trims appear, then among other use-cases, this can be used to manually filter out these trims.