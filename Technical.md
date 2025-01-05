## Start / Header
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#scene).

&nbsp;

TODO

## Scene
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#scene).

&nbsp;

TODO

## Output
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#output).

&nbsp;

TODO

## Bake Maps
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#bake-maps).

&nbsp;

Creating a new baker is as simple as clicking the plus (+) button to the far right 

### Map Preview
While Map Preview is quite stable functionality, it is technically a separate; temporary environment which comes with some intrinsic risk of instability. There are a few edge cases that may require you to force undo back to "safety", but these only tend to happen when doing excessive work inside the preview. Scene corruption is INCREDIBLY unlikely, but crashes can occur on very rare occasion while exiting preview in heavy scenes.

## Pack Maps
Read basic information [here](https://github.com/oRazeD/GrabDoc/wiki/Getting-Started#pack-maps).

&nbsp;

When packing with RGB bakers (as opposed to grayscale), the channel packer will pick the respective channel of the selected slot it is being packed into. For example, if you plug in the `Normals` baker into the `G` packed channel, the `G` channel of the exported normal map will be packed into the same channel of the new texture.
