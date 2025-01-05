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

### Map Preview
While Map Preview is quite stable, it is technically a separate; temporary environment, which comes with some intrinsic risk of instability. There are a few edge cases that may require you to undo once back to "safety", but these cases only tend to happen when doing excessive work inside the preview. Scene corruption is INCREDIBLY unlikely, but crashes can occur on rare occasion while exiting preview in very heavy scenes.

## Pack Maps
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#pack-maps).

When packing with RGB bakers (as opposed to grayscale), the channel packer will pick the respective channel of the selected slot it is being packed into. For example, if you plug in the `Normals` baker into the `G` packed channel, the `G` channel of the exported normal map will be packed into the same channel of the new texture.
