Let's implement double-jumping within the boilerplate framework. Simply put, double-jumping allows for one extra jump while in midair, after your initial jump. It's just like a normal jump, except you don't need to be standing on the ground to do it.

## 1. The "double-jump available" flag

We need a boolean flag to determine whether or not the player actually jumps again when the jump button is pressed while they're midair. Set this flag as a field in the Player class and default it to `true`. From here on, we'll assume you called this variable `double_jump_available`.

## 2. Update jump button handling

In GameScene's `handle_player_input()` find where the jump input is handled:

    if input_table[Constants.PlayerInput.GBA_A]:

Since our conditions for registering a jump now extends beyond whether or not the player is on the ground, we should replace that condition. Instead of discarding the jump input when the player is midair, we discard it when the player is midair and does not have double jump available. In the `elif` clause, replace

    player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]

with

    not (not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND] and not player.double_jump_available)

Now we want to disable the "can double-jump" flag once the player double-jumps. In the code block handled by the `elif`, add the following lines:

    if not player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
        player.double_jump_available = false

And because we want to do the check before disabling the `IS_ON_GROUND` condition (part of the jump handling), move the following line to the end of the block:

    player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND] = false

## 3. Handling the case of no jump input

When the player is on the ground, both `jump_available` and `double_jump_available` flags should be enabled. When the player is not on the ground, `jump_available` should be enabled only if double-jumping is available. `double_jump_available` should be changed only by the pressing of jump while midair, or by the player being on the ground and there being no jump input.

Find the code snippet that handles the condition of no jump input:

    if not input_table[Constants.PlayerInput.GBA_A] and player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:

Replace the entire conditional block with the following:

    if not input_table[Constants.PlayerInput.GBA_A]:
        if player.unit_conditions[Constants.UnitCondition.IS_ON_GROUND]:
            player.jump_available = true
            player.double_jump_available = true
        elif player.double_jump_available:
            player.jump_available = true