[![Click for video](https://img.youtube.com/vi/9Ff3kxZoK7k/0.jpg)](https://youtu.be/9Ff3kxZoK7k)

_Click for video_

Let's implement dashing within the boilerplate framework. Here, we define the dash input as pressing on the same direction twice rapidly in succession while the player is on the ground, and holding it down on the second press.

## 1. Build an action timer framework to accommodate dashing

We need a new `ActionType` for dashing. Since `ActionType`s are scoped to the current frame only, this will be an instantaneous dash command that will make persistent changes to player properties. Open `Constants.gd` and add `DASH` to the `ActionType` enum, and to the `UNIT_TYPE_ACTIONS` dictionary under `PLAYER`.

Dashing involves pressing the same button twice in rapid succession, so there needs to be a timeout configured. We need a way to define the time window within which the game will register a dash action upon the second press, and also want to store this in a way that makes it handy to add timers for other actions, so let's make it a shared constant that can bind a duration to any `ActionType`. Add an `ACTION_TIMERS` dictionary to `Constants.gd` (the time window value is arbitrary):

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

 - A function to attempt an action within context of its corresponding timer:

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

In `Player.gd`, make a function to handle dash inputs that have registered, similar to handle_input_move() in `Unit.gd`:

    func handle_input_dash():
        set_action(Constants.ActionType.DASH)
        set_unit_condition(Constants.UnitCondition.MOVING_STATUS, Constants.UnitMovingStatus.DASHING)
        target_move_speed = Constants.DASH_SPEED

We also need another field in Player to keep track of the direction that we will check during the second press of a direction to see if they match:

    var dash_facing : int

Since `target_move_speed` now varies depending on whether the unit is dashing, it now also needs to be set in `Unit.gd`'s `handle_input_move()` to the normal move speed as opposed to dash speed:

    target_move_speed = Constants.UNIT_TYPE_MOVE_SPEEDS[unit_type]

Moving on to the `handle_player_input()` function in `GameScene.gd`:

 - Find the `LEFT` / `RIGHT` player input check. The bulk of our edit will happen here:

       if input_table[Constants.PlayerInput.LEFT] or input_table[Constants.PlayerInput.RIGHT]:

The different code paths for handling dashing are as follows:
 - If `CURRENT_ACTION` is `IDLE` and `MOVING_STATUS` is `IDLE` and `IS_ON_GROUND` is `true`
   - In this scenario, the player is on the ground and not in the middle of moving or dashing.
   - Register a dash action if the dash timer has been started and is still active and the directional input matches the player's `dash_facing` direction.
   - Restart the dash timer.
   - Assign the player's `dash_facing` as the directional input.
 - If `CURRENT_ACTION` is `IDLE` and `MOVING_STATUS` is `IDLE` and `IS_ON_GROUND` is `false`
   - Here, the player is midair and not in the middle of moving or dashing.
   - Register a normal move action.
   - Reset the dash timer.
 - If `CURRENT_ACTION` is `IDLE` and `MOVING_STATUS` is `MOVING` and `IS_ON_GROUND` is `true`
   - Here, the player is on the ground and in the middle of moving.
   - Register a normal move action.
   - Restart the dash timer if the directional input does not match the player's `facing` direction.
   - Assign the player's `dash_facing` as the directional input.
 - If `CURRENT_ACTION` is `IDLE` and `MOVING_STATUS` is `MOVING` and `IS_ON_GROUND` is `false`
   - Here, the player is midair and in the middle of moving.
   - Register a normal move action.
   - Reset the dash timer.
 - If `CURRENT_ACTION` is `IDLE` and `MOVING_STATUS` is `DASHING`
   - Here, the player is on the ground and in the middle of dashing.
   - Register a normal move action if the directional input does not match the player's `dash_facing` direction. Otherwise, register a dash action.
   - Restart the dash timer.
   - Assign the player's `dash_facing` as the directional input.
 - If `CURRENT_ACTION` is `JUMPING`
   - Here, the player is midair and in the middle of jumping.
   - Register a normal move action.
   - Reset the dash timer.

Find the part of the code where the conditions for registering a move action are checked:

    if (player.unit_conditions[Constants.UnitCondition.CURRENT_ACTION] == Constants.UnitCurrentAction.IDLE
    or player.unit_conditions[Constants.UnitCondition.CURRENT_ACTION] == Constants.UnitCurrentAction.JUMPING):
        # set move
        player.handle_input_move()

Replace the above block with all of the below:

    if player.unit_conditions[Constants.UnitCondition.CURRENT_ACTION] == Constants.UnitCurrentAction.IDLE:
        if player.unit_conditions[Constants.UnitCondition.MOVING_STATUS] == Constants.UnitMovingStatus.IDLE:
            if player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
                if (player.timer_actions[Constants.ActionType.DASH] > 0 and (
                    player.dash_facing == Constants.DIRECTION.LEFT and dir_input == Constants.PlayerInput.LEFT
                    or player.dash_facing == Constants.DIRECTION.RIGHT and dir_input == Constants.PlayerInput.RIGHT)):
                    player.handle_input_dash()
                else:
                    player.handle_input_move()
                player.set_timer_action(Constants.ActionType.DASH)
                if dir_input == Constants.PlayerInput.LEFT:
                    player.dash_facing = Constants.DIRECTION.LEFT
                elif dir_input == Constants.PlayerInput.RIGHT:
                    player.dash_facing = Constants.DIRECTION.RIGHT
            else:
                player.handle_input_move()
                player.reset_timer_action(Constants.ActionType.DASH)
        elif player.unit_conditions[Constants.UnitCondition.MOVING_STATUS] == Constants.UnitMovingStatus.MOVING:
            player.handle_input_move()
            if player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
                if (player.facing == Constants.DIRECTION.LEFT and dir_input == Constants.PlayerInput.RIGHT
                    or player.facing == Constants.DIRECTION.RIGHT and dir_input == Constants.PlayerInput.LEFT):
                    player.set_timer_action(Constants.ActionType.DASH)
                if dir_input == Constants.PlayerInput.LEFT:
                    player.dash_facing = Constants.DIRECTION.LEFT
                elif dir_input == Constants.PlayerInput.RIGHT:
                    player.dash_facing = Constants.DIRECTION.RIGHT
            else:
                player.reset_timer_action(Constants.ActionType.DASH)
        else:
            if (player.facing == Constants.DIRECTION.LEFT and dir_input == Constants.PlayerInput.RIGHT
                or player.facing == Constants.DIRECTION.RIGHT and dir_input == Constants.PlayerInput.LEFT):
                player.handle_input_move()
            else:
                player.handle_input_dash()
            player.set_timer_action(Constants.ActionType.DASH)
            if dir_input == Constants.PlayerInput.LEFT:
                player.dash_facing = Constants.DIRECTION.LEFT
            elif dir_input == Constants.PlayerInput.RIGHT:
                player.dash_facing = Constants.DIRECTION.RIGHT
    elif player.unit_conditions[Constants.UnitCondition.CURRENT_ACTION] == Constants.UnitCurrentAction.JUMPING:
        player.handle_input_move()
        player.reset_timer_action(Constants.ActionType.DASH)

Locate the conditional check which detects if moving status is set to `IDLE`:

    if not player.actions[Constants.ActionType.MOVE]:

Add an additional check for `DASH`:

    if not player.actions[Constants.ActionType.MOVE] and not player.actions[Constants.ActionType.DASH]:

Now, you should be able to dash when you run the game. We're still missing the dash animation, so let's tackle that in the next section.

## 3. Implementing the animation

Open the Player scene: `res://Units/Player.tscn` and add an AnimatedSprite child node. Rename it to _Dash_. Make the offset the same as the other child nodes: 0 for x and -15 for y. Toggle its visibility to false.

There's an animation resource for dashing already prepared: `res://Graphics/Animations/PlayerDash.tres`. Load it into the AnimatedSprite.

In `Player.gd`, make a function to handle dashing during the `process_unit()` phase. Simply do the sprite swap here:

    func dash():
        set_sprite("Dash")

In the `match action_num:` block of `execute_actions()`, add the relevant matcher:

    Constants.ActionType.DASH:
        dash()

Finally, back in `Constants.gd`, add locate the `UnitSprites` dictionary and the `UnitType.PLAYER` dictionary within, and add the following entry:

    "Dash": [true, ["Dash"]],

`true` means this is an animation (as opposed to a static image) and the `["Dash"]` list are the child nodes of Player bound to the `"Dash"` sprite class.