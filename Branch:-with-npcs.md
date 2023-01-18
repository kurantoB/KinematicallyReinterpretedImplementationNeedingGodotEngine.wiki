## Branch Overview

The [with-npcs](https://github.com/kurantoB/KinematicallyReinterpretedImplementationNeedingGodotEngine/tree/with-npcs) branch allows for NPC spawning and behavior configuration.

## Understanding the Branch

Here in our boilerplate, you will see an orange-colored NPC unit on the stage that walks in a random direction for 1 second, stops for 2 seconds, then repeats. 

## Configuring NPCs

See [_Defining a Custom Unit_](https://github.com/kurantoB/KinematicallyReinterpretedImplementationNeedingGodotEngine/wiki#defining-a-custom-unit) from the wiki homepage.

In our boilerplate, you can find this particular NPC's configurations in `res://Scripts/Constants.gd` where `UnitType.NPC` occurs. Here is the list of config elements that contain `NPC` configurations:
* `enum UnitType`
* `UNIT_TYPE_ACTIONS`
* `UNIT_TYPE_CURRENT_ACTIONS`
* `UNIT_TYPE_CONDITIONS`
* `ENV_COLLIDERS`
* `UNIT_SPRITES`
* `UNIT_TYPE_MOVE_SPEEDS`

The scene corresponding to the NPC is `res://Units/NPC.tscn`. Like the Player scene, it consists of a base node with Sprites and AnimatedSprites as child nodes. Attached to the base node is `res://Scripts/Units/NPCExample.gd`, which inherits from `res://Scripts/Units/NPCUnit.gd`. The only thing to note at this point is that custom NPC unit scripts should inherit from `res://Scripts/Units/NPCUnit.gd`.

### `NPCUnit` Fields

Looking at the inspector for _NPC_, you'll see the Unit Type is set to `1`, which corresponds to `UnitType.NPC`.

Tick Duration, Action Sequence Map, and Action Duration Map are where things get interesting.

A timeline of NPC behavior can be broken into segments where an NPC is performing an action (which can also be instantaneous) and where they are idle. Tick Duration is the duration of idleness between actions. Since it is set to `2` here, the NPC waits for 2 seconds each time before they start moving again.

When the "tick" duration is up, the NPC decides among a set of "action sequences" according to a given weight associated with each action sequence. In our boilerplate, there is only one action sequence, with a given weight of `1`.

> To demonstrate how action sequence weights work, let's say you have another action sequence with a weight of `3`. The likelihood of an action sequence is equal to its weight divided by the sum of all weights. So in this case, the first action sequence has a 25% chance of being selected after each tick duration, and the second one a 75% chance.