## Start
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#start).

TODO

## Scene
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#scene).

TODO

## Output
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#output).

TODO

## Bake Maps
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#bake-maps).

Every available baker type in GrabDoc (except `Custom`) uses a snippet of Blender shader code to efficiently construct and deconstruct a desired render target.

Creating multiple of the same baker is as simple as clicking the plus (+) button to the far right of each baker.

### Connecting Node Sockets
GrabDoc can parse the inputs of the LAST node in your material's node chain (the node before `Material Output`). If any input names on the node match accepted inputs on the Baker, GrabDoc will automatically link these sockets to the Baker non-destructively, allowing you to bake with that data mixed in. Once the baking operation is finished, GrabDoc will return all originally placed socket connections.

A good example of this in action is mixing normal maps or getting occlusion data from pre-baked normal textures: TODO

### Map Preview
While Map Preview is quite stable, it is technically a separate; temporary environment, which comes with some intrinsic risk of instability. There are a few edge cases that may require you to undo once back to "safety", but these cases only tend to happen when doing excessive work inside the preview. Scene corruption is INCREDIBLY unlikely, but crashes can occur on rare occasion while exiting preview in very heavy scenes.

## Pack Maps
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#pack-maps).

When packing with RGB bakers (as opposed to grayscale), the channel packer will pick the respective channel of the selected slot it is being packed into. For example, if you plug in the `Normals` baker into the `G` packed channel, the `G` channel of the exported normal map will be packed into the same channel of the new texture.
