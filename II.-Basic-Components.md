As Unet (the old networking solution provided by Unity) we provide some components in order to make it easy for you to create your game.

Here is the list
* TransformSyncComponent to synchronize position and/or rotation
* SpawnPositionComponent to specify the spawn points

As you can see the list is not very large for now. We are waiting for DOTS animation to add an **AnimationSyncComponent**.

## TransformSyncComponent
This component allows you to synchronize the position and the rotation of a DOTS object over network. It is very easy to use as you just need to put it in the object you want.