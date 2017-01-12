Once Twine is [imported into Unity](https://github.com/mjavaly/Prairie/wiki/Importing-Twine-Data-into-Unity-with-Prairie), a twine graph is stored as an asset called "Story" in the Ignored folder (**THIS SHOULD CHANGE MAYBE**). The story object is comprised of several objects known as `TwineNodes`, which each correspond to a node, or event, in your Twine story.

![TwineNode Import Location](http://i.imgur.com/948wRSY.png)

> Note: Each node holds important data relevant to the Twine story, and shouldn't be edited by hand.

We'll use the story object and its nodes to connect the story we made in Twine to the Unity game.