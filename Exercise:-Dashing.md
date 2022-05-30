Let's implement dashing within the boilerplate framework. Here, we define the dash input as pressing on the same direction twice rapidly in succession while the player is on the ground, and holding it down on the second press.

## 1. Build an action timer framework

We need a new `ActionType` for dashing. Since `ActionType`s are scoped to the current frame only, this will be an instantaneous dash command that will make persistent changes to player properties. Open `Constants.gd` and add `DASH` to the `ActionType` enum.

We need a way to define the time window within which the player can press the second time for the game to register a dash action. And since we want to store this in a handy way to add timers for other actions, let's make it a shared constant that can bind a duration to any `ActionType`.