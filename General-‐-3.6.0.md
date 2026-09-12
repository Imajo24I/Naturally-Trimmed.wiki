This page applies to Naturally Trimmed versions ranging from 3.6.0 - latest.

## Naturally Trimmed

This mod applies armor trims to naturally generated armor and equipment from mobs, loot tables and trades,
resulting in a more complete gameplay experience and making armor you find in the wild much more interesting.

- **Applies armor trims to equipment from mob spawns.** Newly spawned mobs will have their equipment trimmed.
- **Applies armor trims to equipment from loot tables.** This includes chests from all structures (for example
  blacksmiths, bastions or end cities), piglin bartering and more.
- **Applies armor trims to equipment from villager trades.** All traders, including villagers, wandering traders and modded traders, are supported.
- Supports trimming tools like pickaxes or sword through
  either [Trimmable Tools](https://modrinth.com/datapack/trimmable-tools) or [Tool Trims Mod](https://modrinth.com/mod/tool-trims-mod)
- All features are configurable. See the [Configuration section](#configuration)

## Configuration

All features of this mod have configuration options.\
See the [config wiki page](https://github.com/Imajo24I/Naturally-Trimmed/wiki/Config-%E2%80%90-3.6.0) for more information.

## Dependencies

This mod requires [Fabric API](https://modrinth.com/mod/fabric-api) on Fabric.\
Optionally, [Yet Another Config Lib](https://modrinth.com/mod/yacl) (+ [Mod Menu](https://modrinth.com/mod/modmenu) on Fabric)
can be used to access the config screen.

## Known Issues and Mod Compatibility

Although this mod should work with most other mods, there are two known issues:

- Trims with no texture: This is a very rare issue that only appears under very specific circumstances. See the [Missing-Texture-Trims page](https://github.com/Imajo24I/Naturally-Trimmed/wiki/Missing%E2%80%90Texture-Trims-%E2%80%90-3.6.0)
- Some modded mobs aren't trimmed. Due to the way minecraft spawns mobs, some modded mobs may not trigger this mods "execution point".
  These mobs typically have extra equipment. If you find a mob that consistently doesn't get trimmed, even with default mod config settings,
  please create an issue in the projects issue-tracker, so explicit support can be added