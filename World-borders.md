A world border can be used to prevent players from generating new chunks, and to ensure that map renders look nice. This is often preferred both for performance reasons and since disk space can become a serious issue with limitless worlds, especially when it comes to making backups. Below you'll find a few different options for setting up a border on your server, along with some example commands to get started with.

## Vanilla

This is the most common option for setting up a world border, which doesn't require an additional plugin to be installed on the server. One benefit of the vanilla world border is that it appears physically in the world and can be seen by players. However, it only supports square shaped worlds.

Here's an example setting a world border centered at 0,0 with a radius of 10000 in the overworld:
```
worldborder center 0.0 0.0
worldborder set 20000
```

> Note that above, we use the number `20000` since the vanilla world border is defined by diameter, so the radius would be half this number. You can convince yourself of this by teleporting to the corner which would be at 10000, 10000.

Further documentation of the vanilla world border can be found on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Commands/worldborder).

## ChunkyBorder

ChunkyBorder (CB) is the official addon for setting up custom world borders. It supports any world shape that Chunky allows in pre-generation. It also supports every major map rendering plugin (Dynmap, BlueMap, Squaremap), and has extensive configuration when compared to similar plugins. However unlike the vanilla world border, it is not visible in-game. If players attempt to walk or teleport beyond the border they are teleported back inside.

Here's an example setting a world border centered at 0,0 with a radius of 10000 in the overworld:
```
chunky radius 10k
chunky border add
```

Further information on ChunkyBorder can be found on [SpigotMC](https://www.spigotmc.org/resources/chunkyborder.84278/).

## WorldBorder

WorldBorder (WB) is an older but still relatively popular option for setting up custom world borders. It only supports square and circle shaped worlds, and map rendering with Dynmap. Unlike the vanilla world border, it is not visible in-game. Players are teleported if they move beyond the border.

Here's an example setting a world border centered at 0,0 with a radius of 10000 in the overworld:
```
worldborder:wb shape square
worldborder:wb world set 10000 10000 0 0
```

Further information on WorldBorder can be found on [SpigotMC](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/).