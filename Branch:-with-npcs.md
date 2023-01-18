## Branch Overview

The [with-npcs](https://github.com/kurantoB/KinematicallyReinterpretedImplementationNeedingGodotEngine/tree/with-npcs) branch allows for NPC spawning and behavior configuration.

## Understanding the Branch

Here you will see an orange-colored NPC unit on the stage that walks in a random direction for 1 second, stops for 2 seconds, then repeats. 

## Configuring NPCs

See [_Defining a Custom Unit_](https://github.com/kurantoB/KinematicallyReinterpretedImplementationNeedingGodotEngine/wiki#defining-a-custom-unit) for details on how to define custom units. In this boilerplate, you can find this particular NPC's configurations in `Constants.gd` attached to `UnitType.NPC`. Here is the list of configurations:
* `enum UnitType`
* `UNIT_TYPE_ACTIONS`
* `UNIT_TYPE_CURRENT_ACTIONS`
* `UNIT_TYPE_CONDITIONS`
* `ENV_COLLIDERS`
* `UNIT_SPRITES`
* `UNIT_TYPE_MOVE_SPEEDS`

The scene corresponding to the NPC is `res://Units/NPC.tscn`. Like the Player scene, it consists of a base node with Sprites and AnimatedSprites as child nodes.