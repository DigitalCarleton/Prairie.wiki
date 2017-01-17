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
* A node for when the player is on the green platform
* A node for when the player is on the red platform
* A node for when the player has clicked the cylinder on the green platform
* A node for when the player is on the red platform after clicking the cylinder
* A final node for when the player has clicked the sphere after clicking the cylinder (this is the "victory state")

Here is what the story looks like in Twine.
