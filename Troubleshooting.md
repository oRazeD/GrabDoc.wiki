Below is a list (in no particular order) of common road bumps you may run into while using GrabDoc or Blender in general.

### Objects missing from preview and or exports
The most common cause of this is the render visibility on the affected objects or parent collection is disabled.

### Supported Alpha input not working
Some bake maps lack internal node group links to the `Alpha` input, this is something that should be rectified in the future.

### Presets not saving all options
Presets, Marmoset Toolbag, and Channel Packing functionality only support the first / default generated bake maps. Multi-baker support may be added to these components of GrabDoc in the future.

### Scene using large scan data rendering incorrectly
This is an issue we would love to learn more about, please report an [issue](https://github.com/oRazeD/GrabDoc/issues/new/choose) if you run into something like this!

### Updating GrabDoc broke an existing project
When updating due to a new version of GrabDoc, you can sometimes run into traceback errors in older project files. This is most commonly due to stale node group data.

The simplest solve is clicking the `X` button to the right of the `Rebuild Scene` button in the `Scene` panel, and then running the `Setup Scene` button again. If this doesn't work for whatever reason, copying your modeled objects to a new scene is also an option.

### Add-on isn't installing correctly
The most likely cause of this is improper packaging of the add-on, due to GrabDoc being available from many sources that may modify the files you end up receiving. If you are experiencing a package name related error, try renaming the add-ons `.zip` file to ONLY `GrabDoc.zip` before installing. There should also NOT be a folder contained within.

### I found a bug or issue not described here
Great! Please create an [issue](https://github.com/oRazeD/GrabDoc/issues/new/choose) for this and it will be addressed.
