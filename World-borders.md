Either before or after pre-generating your world, you can set up a world border to prevent players from exploring too far into your world and generating new chunks, or to ensure that map renders look nice.

## Vanilla

This is the most common option for setting up a world border, and doesn't require an additional plugin to be installed on your server. One benefit of the vanilla world border is that it can be seen visibly in the world. However, it only supports square shaped worlds.

The vanilla world border is documented on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Commands/worldborder).

If we wanted to set a world border centered at 0, 0 with 10k radius in the overworld, we could use the following commands:
```
worldborder center 0.0 0.0
worldborder set 20000
```

Note that above, we use `20000` since the vanilla world border is defined by its diameter. The radius will always be half of this number. If you teleport to 10000, 10000 you will see the corner of this world border.

## ChunkyBorder

ChunkyBorder (CB) is an addon for Chunky which lets you set up custom world borders. One benefit of CB is that it lets you define borders using any shape that Chunky supports. It also supports every map rendering plugin (Dynmap, BlueMap, Pl3xMap), and has a wide range of configuration. Unlike the vanilla world border however, you cannot see it. However, players will be knocked back inside of the border if they attempt to walk or teleport too far.

You can find ChunkyBorder [here](https://www.spigotmc.org/resources/chunkyborder.84278/).

For a world border centered at 0, 0 with 10k radius in the overworld, we could use these commands:
```
chunky radius 10k
chunkyborder add
```

## WorldBorder

WorldBorder (WB) is an old but popular option for setting up custom world borders. It supports square and circular world borders, and supports Dynmap. Like ChunkyBorder, it is not a border that you can see, and players will be knocked back inside of the border.

You can find an updated version of WorldBorder [here](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/).

For a world border centered at 0, 0 with 10k radius in the overworld, we could use these commands:
```
worldborder:wb shape square
worldborder:wb world set 10000 10000 0 0
```