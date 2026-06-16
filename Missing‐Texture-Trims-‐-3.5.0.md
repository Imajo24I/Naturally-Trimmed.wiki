This page applies to Naturally Trimmed versions ranging from 3.5.0 - latest.

## Missing-Texture Trims

First of all, if you aren't already experiencing this issue, you won't need to know about it. The mod has multiple ways in which it prevents this issue from appearing.

Missing-Texture Trims are armor trims, that don't have any valid corresponding texture.\
This means, when they are applied to an armor piece, the armor piece will also have no texture and will fall back to the missing-textures texture.\
This texture looks like a 2x2 magenta-black checkerboard.

Missing-Texture Trims isn't an issue caused by this mod, but it is triggered by this mod.\
Most times, the Missing-Texture Trims appear when a modded trim material is combined with another mod's trim pattern, though there are some other cases where these trims can appear.

Since this mod randomly picks trims with the default config settings, there's a chance it will pick a missing-texture trim.

## Avoiding this issue

This mod avoids the issue by filtering the trims the mod can randomly choose:

- Texture-Validation filtering:\
  The mod checks concretely if the chosen trim is valid, by looking for the trim texture in the texture atlas. This detects missing-texture trims accurately.\
  However, due to the texture atlas only being available on the client, this filtering is not available on dedicated servers.\
  See also the documentation about this in the config wiki page

- Precautionary filtering:\
  If Texture-Validation Filter is not available (either due to being on a dedicated server, or because it is disabled via the config setting), the mod will fall back to some precautionary filtering.\
  This includes filtering all trim patterns added by elytra trims and ensuring the trim has either a vanilla trim material or a vanilla trim pattern.\
  See also the Trim-Validation Filtering Section in the Config Wiki Page

- Configurable filtering:\
  The mod contains several config entries to filter usable trims. These config entries are `material_filter`, `pattern_filter` and `vanilla_only`.\
  They allow fine control for the user over usable trims. If even with the previously mentioned filters missing-texture trims appear, then among other use-cases, this can be used to manually filter out these trims.