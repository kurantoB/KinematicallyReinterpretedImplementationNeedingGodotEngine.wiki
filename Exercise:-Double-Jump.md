Let's implement double-jumping within the boilerplate.

## 1. The "double-jump available" flag

We need a boolean flag to determine whether or not the player actually jumps again when the jump button is pressed while they're midair. Set this flag as a field in the Player class. From here on, we'll assume you called this variable `double_jump_available`.

## 2. Update jump button handling

In GameScene's `handle_player_input()` find where the jump input is handled:

    if input_table[Constants.PlayerInput.GBA_A]:

Since our conditions for registering a jump now extends beyond whether or not the player is on the ground, we should replace that condition. Instead of discarding the jump input when the player is midair, we discard it when the player is midair and does not have double jump available. In the `elif` clause, replace

    player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]

with

    not (not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND] and not player.double_jump_available)

Now we want to disable the "can double-jump" flag once the player double-jumps. In the code block handled by the `elif`, add the following lines:

    if not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
        player.double_jump_available = false`

And because we want to do the check before disabling the `IS_ON_GROUND` condition (part of the jump handling), move the following line to the end of the block:

    player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND] = false