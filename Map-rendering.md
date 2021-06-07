After pre-generating your world, if you use a map rendering plugin such as Dynmap, BlueMap, or Pl3xMap, you will want to do a full render of your world to display new chunks. You may also have a [world border](https://github.com/pop4959/Chunky/wiki/World-borders) which you want displayed as well. Below you can find information on how to render, and set up a visible world border marker for your maps or a visibility limit.

If you do not want to set a visibility limit, another option is to generate slightly further than the render distance past your border. For example, if you have a 10k radius world border, with a 10 chunk render distance, you should be able to safely add 200 blocks to your pre-generation radius to have a relatively clean looking map.

## Dynmap

### Rendering

To render the map, use the following command:
```
dynmap fullrender <world>
```

### Visibility limits

To set a visibility limit for a world centered at 0, 0 with radius 10k, you would use a commands like this:
```
dynmap pause all
dmap worldaddlimit <world> corner1:-10000/-10000 corner2:10000/10000 style:air
dynmap pause none
```

Further documentation can be found in a reddit post [here](https://www.reddit.com/r/Dynmap/comments/hmkih7/new_visibility_limit_commands_in_v31_snapshot/) by mikeprimm. Keep in mind that the visibility limit will only affect newly rendered areas, so you may need to re-render your world to apply the limit to an existing world.

### World border markers

Assuming you have ChunkyBorder installed, first ensure you have `dynmap` enabled under the enable section of `map-options` in the ChunkyBorder configuration. Then, run the following commands for example to create a world border and marker in the world with a center at 0, 0 and radius 10k:
```
chunky radius 10k
chunkyborder add
```

Your world may look something like this when finished:

![](https://i.imgur.com/TAJxc8I.png)

## BlueMap

### Rendering

To render the map, use the following command:
```
bluemap render <world>
```

### Visibility limits

To set a visibility limit for a world centered at 0, 0 with radius 10k, you need to edit BlueMap's `render.conf` file with something like this:
```
		minX: -10000
		maxX: 10000
		minZ: -10000
		maxZ: 10000
```

More information can be found on the [BlueMap Wiki](https://github.com/BlueMap-Minecraft/BlueMap/wiki/Configuration#the-render-configuration-renderconf). Keep in mind that the visibility limit will only affect newly rendered areas, so you may need to re-render your world to apply the limit to an existing world. If the visibility limit still doesn't seem to be updating, try clicking "Update Map" from the BlueMap menu.

### World border markers

Assuming you have ChunkyBorder installed, first ensure you have `bluemap` enabled under the enable section of `map-options` in the ChunkyBorder configuration. Then, run the following commands for example to create a world border and marker in the world with a center at 0, 0 and radius 10k:
```
chunky radius 10k
chunkyborder add
```

Your world may look something like this when finished:

![](https://i.imgur.com/E0HpU8W.png)

## Pl3xMap

### Rendering

To render the map, use the following command:
```
pl3xmap fullrender <world>
```

### Visibility limits

To set a visibility limit for a world centered at 0, 0 with radius 10k, you need to edit Pl3xMap's `config.yml` file with something like this:
```
      visibility-limits:
      - type: rectangle
        min-x: -10000
        max-x: 10000
        min-z: -10000
        max-z: 10000
```

More information can be found in the Github [pull request](https://github.com/pl3xgaming/Pl3xMap/pull/41) that added visibility limits to Pl3xMap. Keep in mind that the visibility limit will only affect newly rendered areas, so you may need to re-render your world to apply the limit to an existing world.

### World border markers

Assuming you have ChunkyBorder installed, first ensure you have `pl3xmap` enabled under the enable section of `map-options` in the ChunkyBorder configuration. Then, run the following commands for example to create a world border and marker in the world with a center at 0, 0 and radius 10k:
```
chunky radius 10k
chunkyborder add
```

Your world may look something like this when finished:

![](https://i.imgur.com/TpJ2Bsv.png)