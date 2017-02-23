Swivel interactions allows cubes and imported 3D models to behave like doors.

## Adding Swivel Interactions To Basic Cubes

There are two use cases for this interaction, the first of which is Unity's basic Cube object. This case is fairly simple, because the Box Collider used by the interaction already comes attached to Unity's basic Cube:

![](https://fat.gfycat.com/LavishUnawareCony.gif)

Now that we've got our Cube and Box Collider, we can resize the Cube to look like a door, and attach our Swivel interaction:

![](https://fat.gfycat.com/CapitalImpassionedDuiker.gif)

Our cube now functions as a door! The "Open From Left" flag has not been checked, so this one opens from the right:

![](https://fat.gfycat.com/FlamboyantUncomfortableIndianglassfish.gif)

## Adding Swivel Interactions to Imported Prefabs

As you develop your game, it may make more sense to include a more detailed door object instead of Unity's standard Cube. Luckily, Unity's [Asset Store](https://docs.unity3d.com/Manual/AssetStore.html) is a great resource for a variety of 3D models. Using Swivel with these door models is similar to the cube example above, with a few extra steps. First, the model may not come with a box collider, and if it does, the collider may not match the actual dimensions of the object like it did with our cube. To fix this, we must attach a box collider and size it to match our door model.