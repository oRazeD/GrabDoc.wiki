A majority of the UI elements in GrabDoc have tooltips (hover with mouse) explaining basic purpose and things to be aware of. The rest of this page will explain the high-level functionality stored within each UI panel.

![grabdoc_getting_started](https://github.com/user-attachments/assets/f9c0343a-7e49-4973-9b0a-192a1f931d7b)

## Scene
Scene and scene object configuration.

GrabDoc creates several scene objects on setup that may be edited globally from here.

&nbsp;

Continue reading [here](https://github.com/oRazeD/GrabDoc/wiki/Technical#scene).

## Output
Texture export configuration. Includes most of the options you expect when exporting a render from native Blender.

&nbsp;

Continue reading [here](https://github.com/oRazeD/GrabDoc/wiki/Technical#output).

## Bake Maps
Allows you to configure, preview, and directly export individual bake map types. All bakers have extensive customizability, as well as the ability to create duplicates.

Every available baker type in GrabDoc (except `Custom`) uses a snippet of Blender shader code to efficiently construct and deconstruct a desired render target.

The `Custom` baker type can be fed any material Node Group you create for handling rare baking cases.

### Map Preview
Map Preview utilizes the Baker system, allowing you to preview your scene real-time in the EEVEE, Cycles, or Workbench render engines! This avoids needing to constantly re-export and validate newly baked textures.

While Map Preview is quite stable functionality, it is technically a separate; temporary environment which comes with some intrinsic risk of instability. There are a few edge cases that may require you to force undo back to "safety", but these only tend to happen when doing excessive work inside the preview. Scene corruption is INCREDIBLY unlikely, but crashes can occur on very rare occasion while exiting preview in heavy scenes.

&nbsp;

Continue reading [here](https://github.com/oRazeD/GrabDoc/wiki/Technical#bake-maps).

## Pack Maps
Allows you to configure and manually pack textures you have previously exported from the Output panel. The `Pack on Export` setting is available in the Output panel if you'd like this functionality to run on every export.

&nbsp;

Continue reading [here](https://github.com/oRazeD/GrabDoc/wiki/Technical#pack-maps).
