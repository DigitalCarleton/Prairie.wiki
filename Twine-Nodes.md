Once Twine is [imported into Unity](https://github.com/mjavaly/Prairie/wiki/Importing-Twine-Data-into-Unity-with-Prairie), a Twine graph is stored as an asset named after your Twine story (so if your story was named "Life at the Workhouse", the asset will be named "Life at the Workhouse - Twine" in Unity). This asset will go into the `Assets` folder by default (for more information on where this asset could go, read about [importing Twine data into Unity](https://github.com/mjavaly/Prairie/wiki/Importing-Twine-Data-into-Unity-with-Prairie). 

The story object is made up of several objects known as `TwineNodes`, which each correspond to a node, or event, in your Twine story.

![TwineNode Import Location](http://i.imgur.com/QamwELl.png)

> Note: Each node holds important data relevant to the Twine story, and shouldn't be edited by hand!

We'll use the story object and its nodes to connect the story we made in Twine to the Unity game.