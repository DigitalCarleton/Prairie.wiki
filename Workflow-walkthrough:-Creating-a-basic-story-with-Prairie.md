## Introduction
In this tutorial, we will follow the basic Prairie workflow for creating a story, from start to finish. We will begin by creating a simple story in Twine. In Unity, we will create a 3D environment in which our story will take place (we'll just use basic shapes -- no complex 3D modeling required!). Then we will tie everything together using Prairie interactions.

### Story overview
The space we will create has three platforms joined by paths. The platforms each have a different color: white, green, and red. The white platform is empty, the green platform has a cylinder on it, and the red platform has a sphere on it. Our story has a linear progression that will lead to victory. Here it is:

1. Go to the green platform.
2. Click the cylinder.
3. Move to the red platform.
4. Click the sphere!

Creating this basic story will help give you a good sense of how to piece together a story with Prairie. Let's begin!

## Creating our story in Twine
Go to [Twine](http://twinery.org/2/) and create a new story. Our story will have 6 nodes:
* A node for when the player is on the white platform
  * From the white platform, you can go to the green platform or the red platform
* A node for when the player is on the green platform
  * From the green platform, you can click the cylinder or go back to the white platform
* A node for when the player is on the red platform
  * From the red platform, you can go back to the white platform
* A node for when the player has clicked the cylinder on the green platform
  * After clicking the cylinder, you can go to the red-platform-after-clicking-cylinder state
* A node for when the player is on the red platform after clicking the cylinder
  * After clicking the cylinder and going to the red platform, you can click the sphere
* A final node for when the player has clicked the sphere after clicking the cylinder (this is the "victory state")

Here is what the story looks like in Twine.

![The story, laid out in Twine](http://i.imgur.com/kMsAEoU.png)

And here are the individual nodes. Create these nodes in your own Twine story to match the story we're using in this tutorial. **Note:** each node is separated by `---`. The first line in each node is the title of the node, and the indented portions are the node bodies.

```
White platform

     Legend has it that clicking the cylinder will allow you to click the magical sphere and win!

     [[Green platform]]
     [[Red platform]]

---

Green platform

     Maybe you should click the cylinder...

     [[Click the cylinder]]
     [[White platform]] 

---

Red platform

     Welcome to the red platform. Not much to do here yet...

     [[White platform]] 

---

Click the cylinder

     You've touched the cylinder. The sphere has been unlocked!

     [[Red platform after clicking cylinder]]

---

Red platform after clicking cylinder

     The sphere beckons...

     [[Click the sphere]]

---

Click the sphere

     You win!

```

## Exporting the story from Twine to JSON
Follow our tutorial for [exporting your Twine story to JSON](https://github.com/mjavaly/Prairie/wiki/Exporting-Data-from-Twine-to-JSON). We'll need this file later when we import the story into Prairie!

Now, let's create our environment in Unity.