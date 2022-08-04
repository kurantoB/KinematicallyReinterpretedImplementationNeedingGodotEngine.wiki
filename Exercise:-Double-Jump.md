[![Click for video](https://img.youtube.com/vi/5bOVoYlSjT0/0.jpg)](https://youtu.be/5bOVoYlSjT0)

_Click for video_

Let's implement double-jumping within the boilerplate framework. Simply put, double-jumping allows for one extra jump while in midair, after your initial jump. It's just like a normal jump, except you don't need to be standing on the ground to do it.

## 1. The "double-jump available" flag

We need a boolean flag to determine whether or not the player actually jumps again when the jump button is pressed while they're midair. Set this flag as a field in the Player class and default it to `true`. From here on, we'll assume you called this variable `double_jump_available`.

## 2. Update jump button handling

In GameScene's `handle_player_input()` find where the jump input is handled:

    if input_table[Constants.PlayerInput.GBA_A][I_T_PRESSED]:

Since our conditions for registering a jump now extends beyond whether or not the player is on the ground, we should replace that condition. Instead of discarding the jump input when the player is midair, we discard it when the player is midair and does not have double jump available. In the `elif` clause, replace

    player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]

with

    not (not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND] and not player.double_jump_available)

Now we want to disable the "can double-jump" flag once the player double-jumps. In the code block handled by the `elif`, add the following lines. Make sure to add it before the call to set `IS_ON_GROUND` to false:

    if not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
        player.double_jump_available = false

## 3. Re-enabling double-jump

When the player is on the ground and idle, the `double_jump_available` flag should be enabled. We can do this within the `unit.react(delta)` call.

In `Player.gd`, add the following overriding function:

    func react(delta):
        if unit_conditions[Constants.UnitCondition.IS_ON_GROUND] and unit_conditions[Constants.UnitCondition.CURRENT_ACTION] == Constants.UnitCurrentAction.IDLE:
            double_jump_available = true
        .react(delta)