The trim command in Chunky allows you to trim your worlds. What does this mean? Any and all chunks outside of the region selected will be permanently deleted. This is great when you make a mistake while pre-generating and generate too many chunks, or if you are trying to clean up chunks outside of your world border.

**Warning:** Chunks that are deleted **CANNOT** be restored without a backup. Before continuing, you should ensure that you have a full and working backup of your server in case you make a mistake or anything bad happens as a result. Do not ask for support if you've accidentally deleted your world. We will not be able to help you.

To trim, simply select the region you wish to keep using the [selection commands](https://github.com/pop4959/Chunky/wiki/Commands#selection-basic), or run the full [trim command](https://github.com/pop4959/Chunky/wiki/Commands#trim) with all parameters (recommended, so you don't forget something).

For example, if you want to delete all chunks outside of a square region in your main world, centered at 0, 0 with radius 10k, you could use the following command:
```
chunky trim world square 0 0 10k
```

Read the confirmation message carefully before committing to the trim. Double check that the selection is accurate, and make sure you have a backup of your world. After finishing the trim, you must restart your server to ensure that deleted chunks do not remain in memory. Minecraft and plugins may misbehave in unexpected ways when chunks are deleted unless you do this.

If you use a map rendering plugin, such as Dynmap, you may need to re-render it as the plugin will not automatically detect deleted chunks.

For example, with Dynmap, you would need to to run the following commands to delete your existing render and then re-render it:
```
dynmap pause all
dynmap purgemap <world> flat
dynmap pause none
dynmap fullrender <world>:flat
```

Below is a visual demonstration of trim.

| Before Trim   | After Trim    |
| ------------- |:-------------:|
| ![](https://i.imgur.com/SRXwVbo.png) | ![](https://i.imgur.com/UiY0AXW.png) |