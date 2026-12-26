# Backrooms releases

Downloads for Backrooms, an endlessly recursive Backrooms mod for Minecraft. The source code lives in [MinecraftMod01](https://github.com/0skrrr/MinecraftMod01).

Under your world there is another world, and under that one another, without end. Every layer has its own hallways, and it copies villages, monuments and the things players built from the layer above. Every copy is damaged a little more.

## Install

1. Open the [releases page](https://github.com/0skrrr/backrooms-releases/releases) and download the file for your loader.
2. Put it in the `mods` folder of your Minecraft installation.
3. On Fabric and Quilt, also add the [Fabric API](https://modrinth.com/mod/fabric-api).

| Loader | File |
|---|---|
| Fabric, Quilt | `backrooms-fabric-….jar` |
| NeoForge | `backrooms-neoforge-….jar` |

Take the file with your Minecraft version in its name: 26.1, 26.3 or 26.4 (also for 26.4.1). The mod needs Java 25. On Minecraft 26.3 and 26.4, Fabric needs Fabric Loader 0.20.1 or newer. On a server, install it on the server and on every player's game, in the same version.

## Start a world

From version 0.3.0 on, you choose which worlds have the Backrooms. When you create a world, set **World Type** to **Backrooms** on the World tab. In a world of any other type, you won't find a way in.

On a server, put this in `server.properties` before the world is created:

```
level-type=backrooms\:backrooms
```

A world from an older version keeps its Backrooms if a rift has already opened in its Overworld. In any other world, an operator can turn them on by placing a rift. This one goes into the floor where you stand:

```
/backrooms rift place floor ~ ~ ~ x 5
```

## Licence

[CC0 1.0](https://github.com/0skrrr/MinecraftMod01/blob/main/LICENSE)
