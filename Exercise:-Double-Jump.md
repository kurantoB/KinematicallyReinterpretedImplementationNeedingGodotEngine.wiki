Let's implement double-jumping within the boilerplate.

## 1. The "double-jump available" flag

We need a boolean flag to determine whether or not the player actually jumps when the jump button is pressed while they're midair. Set this flag as a field in the Player class. Call it `double_jump_available` or similar.

## 2. Update jump button handling

In GameScene's `handle_player_input()` find where the jump input is handled:

`if input_table[Constants.PlayerInput.GBA_A]:`
