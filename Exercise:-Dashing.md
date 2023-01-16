Let's implement dashing within the boilerplate framework. Here, we define the dash input as double-tapping and holding in the same direction while grounded.

## 1. Build an action timer framework to accommodate dashing

We need a new `ActionType` for dashing. Since `ActionType`s are scoped to the current frame only, this will be an instantaneous dash command that will make persistent changes to player properties. Open `Constants.gd` and add `DASH` to the `ActionType` enum, and to the `UNIT_TYPE_ACTIONS` dictionary under `PLAYER`.

Dashing involves a time window between the release of the key and the pressing of it again, so there needs to be a timeout configured. We need a way to define it and store it in a way that makes it handy to add timers for other actions, so let's make it a shared constant that can bind a duration to any `ActionType`. Add an `ACTION_TIMERS` dictionary to `Constants.gd` (the time window value is arbitrary):

    # in seconds
    const ACTION_TIMERS = {
        UnitType.PLAYER: {
            ActionType.DASH: 0.25
        }
    }

There are a few things to add to `Unit.gd` to accommodate this timer:
 - A map of `ActionType` to time remaining

       var timer_actions = {}

 - A way to initialize this map. In the `_ready()` function, add the following:

       for timer_action_num in Constants.ACTION_TIMERS[unit_type].keys():
           timer_actions[timer_action_num] = 0

 - A function to start the timer for an action

       func set_timer_action(action : int):
           assert(action in Constants.UNIT_TYPE_ACTIONS[unit_type])
           assert(action in Constants.ACTION_TIMERS[unit_type].keys())
           timer_actions[action] = Constants.ACTION_TIMERS[unit_type][action]

 - A function to reset the timer for an action

       func reset_timer_action(action : int):
           assert(action in Constants.UNIT_TYPE_ACTIONS[unit_type])
           assert(action in Constants.ACTION_TIMERS[unit_type].keys())
           timer_actions[action] = 0

 - (Optional) A function to attempt an action within context of its corresponding timer (Note: we won't be calling this for dashing, but this function is handy to have in case you make a new action that has a cool-down):

       func do_with_timeout(action : int):
           if timer_actions[action] == 0:
               set_action(action)
               set_timer_action(action)

 - A function that is called every frame to advance the timers:

       func advance_timers(delta):
           for timer_action_num in Constants.ACTION_TIMERS[unit_type].keys():
               timer_actions[timer_action_num] = move_toward(timer_actions[timer_action_num], 0, delta)

 - A call to the function in `process_unit()`:

       advance_timers(delta)

## 2. Change player input handling to accommodate dashing

Some more changes needed in `Constants.gd`:

 - Add `DASHING` to the `UnitMovingStatus` enum.
 - Add const `DASH_SPEED` near where `UNIT_TYPE_MOVE_SPEEDS` is defined. For simplicity's sake, it can be a standalone float instead of a dictionary. Make it a value that's greater than `PLAYER` move speed.

In `Player.gd`, make a function to handle dashing during the `process_unit()` phase. Set the moving status and target move speed accordingly:

    func dash():
        set_unit_condition(Constants.UnitCondition.MOVING_STATUS, Constants.UnitMovingStatus.DASHING)
        target_move_speed = Constants.DASH_SPEED

In the `match action_num:` block of `execute_actions()`, add the relevant matcher:

    Constants.ActionType.DASH:
        dash()

We also need another field in Player to keep track of the direction that we will check during the second press of a direction to see if they match:

    var dash_facing : int

Since `target_move_speed` now varies depending on whether the unit is dashing, it now also needs to be set in `Unit.gd`'s `move()` to the normal move speed as opposed to dash speed (Don't put this in the conditional block that checks for `IDLE` and `IS_ON_GROUND`.):

    target_move_speed = Constants.UNIT_TYPE_MOVE_SPEEDS[unit_type]

Moving on to the `handle_player_input()` function in `GameScene.gd`:

 - Find the `LEFT` / `RIGHT` player input check. The bulk of our edit will happen here:

       if input_table[Constants.PlayerInput.LEFT][I_T_PRESSED] or input_table[Constants.PlayerInput.RIGHT][I_T_PRESSED]:

The different code paths for handling the movement input are as follows:
 - If `IS_ON_GROUND`
   - If `MOVING_STATUS` is `IDLE`
     - The player is on the ground and not in the middle of moving or dashing.
     - Register a `DASH` action if the dash timer has been started and is still active and the input direction matches the player's `dash_facing` direction. Otherwise, register a `MOVE` action.
   - If `MOVING_STATUS` is `MOVING`
     - The player is on the ground and in the middle of moving.
     - Register a `MOVE` action.
   - If `MOVING_STATUS` is neither of the above
     - `MOVING_STATUS` can only be `DASHING`. The player is on the ground and in the middle of dashing.
     - Register a `DASH` action if the input direction matches the player's `facing` direction. Otherwise, register a `MOVE` action.
   - Update the player's `dash_facing` direction to be the input direction, and set the dash timer to its max duration.
 - If not `IS_ON_GROUND`
   - If `MOVING_STATUS` is `DASHING` and the input direction matches the player's `facing` direction and the player has lateral velocity
     - Register a `DASH` action.
   - If not
     - Register a `MOVE` action and void the dash timer by setting it to zero.
 - Update the player's `facing` direction to be the input direction.

Find the part of the code where the conditions for registering a move action are checked:

    # if action-idle or action-jumping
    if (player.get_current_action() == Constants.UnitCurrentAction.IDLE
    or player.get_current_action() == Constants.UnitCurrentAction.JUMPING):
        # set move
        player.set_action(Constants.ActionType.MOVE)
        # set facing
        player.facing = input_dir

Replace the above block with all of the below:

    if player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
        if player.unit_conditions[Constants.UnitCondition.MOVING_STATUS] == Constants.UnitMovingStatus.IDLE:
            if player.timer_actions[Constants.ActionType.DASH] > 0 and player.dash_facing == input_dir:
                player.set_action(Constants.ActionType.DASH)
            else:
                player.set_action(Constants.ActionType.MOVE)
        elif player.unit_conditions[Constants.UnitCondition.MOVING_STATUS] == Constants.UnitMovingStatus.MOVING:
            player.set_action(Constants.ActionType.MOVE)
        else:
            if player.facing == input_dir:
                player.set_action(Constants.ActionType.DASH)
            else:
                player.set_action(Constants.ActionType.MOVE)
        player.dash_facing = input_dir
        player.set_timer_action(Constants.ActionType.DASH)
    else:
        if (player.unit_conditions[Constants.UnitCondition.MOVING_STATUS] == Constants.UnitMovingStatus.DASHING
        and input_dir == player.facing
        and player.h_speed != 0):
            player.set_action(Constants.ActionType.DASH)
        else:
            player.set_action(Constants.ActionType.MOVE)
            player.reset_timer_action(Constants.ActionType.DASH)
    # set facing
    player.facing = input_dir

In `Unit.gd`, locate the check in `reset_current_action()` which determines whether`MOVING_STATUS` should be set to `IDLE`:

    if not actions[scene.Constants.ActionType.MOVE]:

Add an additional check for `DASH`:

    if not actions[scene.Constants.ActionType.MOVE] and not (Constants.UNIT_TYPE_ACTIONS[unit_type].find(Constants.ActionType.DASH) != -1 and actions[Constants.ActionType.DASH]):

Now, you should be able to dash when you run the game. We're still missing the dash animation, so let's tackle that in the next section.

## 3. Implementing the animation

Open the Player scene: `res://Units/Player.tscn` and add an AnimatedSprite child node. Rename it to _Dash_. Make the offset the same as the other child nodes: 0 for x and -15 for y. Toggle its visibility to false.

There's an animation resource for dashing already prepared: `res://Graphics/Animations/PlayerDash.tres`. Load it into the AnimatedSprite.

In `Player.gd`’s `dash()` function do the sprite swap if the unit is grounded:

    if unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
        set_sprite(Constants.SpriteClass.DASH)

Finally, back in `Constants.gd`, add `DASH` to the `SpriteClass` enum values. Locate the `UNIT_SPRITES` dictionary and the `UnitType.PLAYER` dictionary within, and add the following entry:

    SpriteClass.DASH: [true, ["Dash"]],

`true` means this is an animation (as opposed to a static image) and the `["Dash"]` list are the child nodes of Player bound to the `DASH` sprite class.