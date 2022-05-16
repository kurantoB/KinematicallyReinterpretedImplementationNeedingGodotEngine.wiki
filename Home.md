## Welcome to the KinematicallyReinterpretedImplementationNeedingGodotEngine wiki!

Kinematically Reinterpreted Implementation Needing Godot Engine (KRINGE for short) is a platformer boilerplate that supports slopes and one-way platforms (known as "ledges" in the build).

KRINGE is a bare-bones implementation of a platformer with just a single scene and a single unit type which is the player. It leaves room for you to build custom stages with your own assets, as well as customizing different unit types along with their associated behaviors and sprites.

## Boilerplate Features

If you run the project straight out of the box, you can control the player through left/right arrow keys, while being able to jump with Z. If you fall off the stage, you just fall indefinitely.

## Understanding the Assets

`res://Scenes/SandboxScene.tscn` contains a TileMap `Stage` where the building blocks of a level are assembled. You can find the TileMap used here in `res://Tilesets/TestTileSet.tres`.

SandboxScene's `Player` node is an instance of `res://Units/Player.tscn`. Player has a script that inherits from `res://Scripts/Unit.gd`.

The base node in SandboxScene has a script `res://Scripts/GameScene.gd` and takes a string parameter `tile_set_name`. Here, it is set to "TestTileSet", but you can call it whatever you want as long as it is configured under the same name in `res://Scripts/Constants.gd`.

### Mapping Stage Element Types to TileSet Elements

`Constants.gd` contains a dictionary `TileSetMapElems` that maps each tile set name a to sub-dictionary that maps `MAP_ELEM_TYPES` to a list of tile indices (the value type returned by TileMap's `get_cellv`) of the tile set you're using. This dictionary is used to determine which stage element each specific tile in your tile map corresponds to. Here's a rundown of the different elements:
* SQUARE
* SLOPE_LEFT
* SLOPE_RIGHT
* SMALL_SLOPE_LEFT_1
* SMALL_SLOPE_LEFT_2
* SMALL_SLOPE_RIGHT_1
* SMALL_SLOPE_RIGHT_2
* LEDGE