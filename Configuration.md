Plugin settings are stored in `plugins/SunBurnsTrees/config.yml`.

# Settings
## worldTime
Integer. The Minecraft time (in ticks) during which blocks should be set on fire. Defaults to the time during which the sun has the highest light level (15). Currently, the `start` time always has to be smaller than the `end` time, it cannot "wrap around" the 24000 / 0 ticks mark. Also see <http://minecraft.gamepedia.com/Day-night_cycle>.

## materials
A list of [Bukkit Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html#enum_constant_summary) subject to being set on fire.

## checkChunksCompletely
Boolean. Whether to rely on `blocks.yml` and only add newly created blocks to the checker (`false`, default), or completely scan chunks upon their first load after boot (`true`, experimental, expect performance hit, does not work on spawn area right now).
It is recommended that you delete `plugins/SunBurnsTrees/blocks.yml` when you enable this as it will not be updated.

# Restrictions
a.k.a. stuff you can't change right now. These may become configurable in the future.

## Worlds
The plugin currently runs in all the worlds present on the server it is installed on. As a workaround, use BungeeCord and a second Minecraft server instance to separate worlds with/without SunBurnsTrees.

## Time
As mentioned above, the `worldTime` parameters currently need to satisfy the `start < end` condition.

## SkyLightLevel
Currently, only those blocks with a direct line of sight to the sky will be set on fire.