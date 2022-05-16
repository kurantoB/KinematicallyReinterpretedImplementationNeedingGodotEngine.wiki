## Welcome to the KinematicallyReinterpretedImplementationNeedingGodotEngine wiki!

Kinematically Reinterpreted Implementation Needing Godot Engine (KRINGE for short) is a platformer boilerplate that supports ramps and one-way platforms (known as "ledges" in the build).

KRINGE is a bare-bones implementation of a platformer with just a single scene and a single unit type which is the player. It leaves room for you to build custom stages with your own assets, as well as customizing different unit types along with their associated behaviors and sprites.

## Boilerplate Features

If you run the project straight out of the box, you can control the player through left/right arrow keys, while being able to jump with Z. If you fall off the stage, you just fall indefinitely.

## Understanding the Assets

`res://Scenes/SandboxScene.tscn` contains a TileMap `Stage` where the building blocks of a level are assembled. You can find the TileMap used here in `res://Tilesets/TestTileSet.tres`.

SandboxScene's `Player` node is an instance of `res://Units/Player.tscn`. Player has a script that inherits from `res://Scripts/Unit.gd`.

The base node in SandboxScene has a script `res://Scripts/GameScene.gd` and takes a string parameter `tile_set_name`. Here, it is set to "TestTileSet", but you can call it whatever you want as long as it is configured under the same name in `res://Scripts/Constants.gd`.

### Mapping Stage Element Types to TileSet Elements

`Constants.gd` contains a dictionary `TileSetMapElems` that maps each tile set name a to sub-dictionary that maps `MAP_ELEM_TYPES` to a list of tile indices (the value type returned by TileMap's `get_cellv`) of the tile set you're using. This dictionary is used to determine which stage element each specific tile in your tile map corresponds to. Here's a rundown of the different elements:
* `SQUARE` - collision box that takes up the full tile
* `SLOPE_LEFT` - 1x1 ramp that spans one tile corner to corner, left-right incline
* `SLOPE_RIGHT` - 1x1 ramp that spans one tile corner to corner, right-left incline
* `SMALL_SLOPE_LEFT_1` - lower portion of a 2x1 ramp that spans 2 tiles side by side, left-right incline
* `SMALL_SLOPE_LEFT_2` - upper portion of a 2x1 ramp that spans 2 tiles side by side, left-right incline
* `SMALL_SLOPE_RIGHT_1` - lower portion of a 2x1 ramp that spans 2 tiles side by side, right-left incline
* `SMALL_SLOPE_RIGHT_2` - upper portion of a 2x1 ramp that spans 2 tiles side by side, right-left incline
* `LEDGE` - one-way platform, its only collidable surface is the top edge of the tile

### Tweaking Gameplay Parameters

Towards the end of `Constants.gd`, you'll see several constants that affect gameplay mechanics.
* `UNIT_TYPE_MOVE_SPEEDS`, `UNIT_TYPE_JUMP_SPEEDS`, `GRAVITY`, and `MAX_FALL_SPEED` are pretty self-explanatory
* `SCALE_FACTOR` refers just to the stage elements and player sprites now, but this constant comes in handy if there's anything else you want to scale visually
* `GRID_SIZE` is the length of one map unit in pixels, i.e. the length/width of your stage tiles (pre-scaling)
* `ACCELERATION` refers to how quickly units pick up speed or slow down as they move
* `QUANTUM_DIST` is not really specific to game mechanics and you can choose to ignore it. Basically, there's always a small distance between a player's collision checking points (its hitbox, if you will) and any given collidable surface in the stage. For example, there shouldn't be a situation where the player's feet occupy the same point in world space as the floor they are touching, to avoid complicating things. `QUANTUM_DIST` needs to be small enough to not be noticeable during gameplay.