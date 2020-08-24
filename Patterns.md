## Patterns

Chunky has the ability to generate chunks in a few different patterns. This does not change anything about how many chunks generate, but will change the order that they are generated in.

The command for changing the generation pattern is `chunky pattern <pattern>`.

There are currently three patterns available, which are explained below.

***

### Concentric

The default (and recommended) generation pattern for Chunky. This pattern generates chunks on each annulus of a concentric square starting from the center.

### Loop

This pattern generates chunks from one side of the world, starting from the most negative X and Z coordinate, across to the most positive X and Z coordinate spanning the region to be generated.

### Spiral

This pattern generates chunks starting from the center, and in a square spiral outwards. In practice it's highly similar to concentric, but it's not as efficient which makes this pattern more of a novelty.

***

The following diagram illustrates how the alternative generation patterns work. Each square here is a chunk in the world, and you can follow the lines to visualize the order in which the chunks are generated in.

![](https://i.imgur.com/qEQPQc2.png)