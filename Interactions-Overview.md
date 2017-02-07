## Adding Interactivity to your Game

In Prairie, an _Interaction_ is a any action your player can take by selecting an object in the environment. Prairie provides a rich set of interactive components for lots of uses, such as creating doors, rotatable objects, books, light switches, and more.

An interaction occurs when an "Interactor" meets an object with one or more "Interactions" attached to it. Interactors are typically your game's player (e.g. a Unity FirstPersonController) with the "Interactor" component attached. When the player is facing and near an interactive object, clicking the object will trigger all the interactions on the object. In addition to click-based interactions, you can also set an objects interactions to trigger when the player enters an area designated by you (e.g. when you walk into a room, you could have the lights automatically turn on).

[All built-in Interactions](https://github.com/mjavaly/Prairie/wiki/Interactions-Catalog)

## Setting up Interactions

Prairie provides a player prefab that you can drag-and-drop into your scene, which is already set up to move about the world and interact with the objects in your scene.

> Note: If you choose to use your own player setup, you'll need to add the `Interactor` component to the player. This component is required in order to let the player object recognize interactions.

All you need to do to give an object an interaction is [snap on an interactive component](https://github.com/mjavaly/Prairie/wiki/Adding-interactions).