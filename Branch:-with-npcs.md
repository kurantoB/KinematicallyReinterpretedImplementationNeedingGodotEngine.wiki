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

Action Sequence Map is a map of "action sequences" to their corresponding "weights". When the tick duration is up, the NPC decides among a set of "action sequences" according to a given weight associated with each action sequence. In our boilerplate, there is only one action sequence, with a given weight of `1`.

> To demonstrate how action sequence weights work, let's say you have another action sequence with a weight of `3`. The likelihood of an action sequence is equal to its weight divided by the sum of all weights. So in this case, the first action sequence has a 25% chance of being selected after each tick duration, and the second one a 75% chance.

So how are action sequences defined? It's basically a size-2 array, the first element being an array of strings representing the `ActionType`s the NPC will do (in that order), the second element being an array of floats representing the timestamps of the defined actions (relative to the start time of the action sequence). So, using the example of our boilerplate, an action sequence where the NPC simply starts moving from the get-go is defined like this:
`[["MOVE"], [0.0]]`

Let's try another example: the NPC starts moving 0.5 seconds in, then jumps at the 1-second mark.
`[["MOVE", "JUMP"], [0.5, 1.0]]`

To specify an action sequence where the NPC does nothing, simply use an empty array: `[]`.

Next, let's take a look Action Duration Map. The field itself is pretty self-explanatory - it stores information on how long the NPC is supposed to hold a particular action (if applicable). Here, we see a single-entry dictionary where the `"MOVE"` action is mapped to `1`, meaning every time the NPC is configured to `MOVE`, it will do so for 1 second.

So with everything configurable through `NPCUnit.gd` fields, what is the use of `NPCExample.gd`? Some behaviors that are specific to your unit type are just better off being coded. Here in `NPCExample.gd` you can see we are overriding `before_tick()`, in which we make the NPC face a random direction before doing its action sequence. `before_tick()` is called when the tick duration is up, and is designed to be overridden by unit-specific scripts.

### Spawning

Open `res://Scenes/SandboxScene.tscn`. _Scene_ has a dictionary property Spawning (defined in `res://Scripts/GameScene.gd`) that allows you to configure map locations (in grid space) where specified unit types are spawned. The unit type must first be registered in the `UNIT_DIRECTORY` field of `GameScene.gd`. In the example entry `{ Vector2( 12,3 ): "NPC" }`, this means that a unit of type `NPC` is to spawn at position (12, 3) in grid space.

There is logic in this branch for respawning units after they have been deleted from the stage, but that isn't relevant to this scope. Simply put, the player can travel a distance of `Constants.SPAWN_DISTANCE` away, laterally, from the spawn location and the NPC (if deleted) will respawn.