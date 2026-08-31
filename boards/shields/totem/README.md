# TOTEM keymap

[Repository overview](../../../README.md) · [Keymap source](totem.keymap)

This configuration adapts a 42-key Corne layout to the 38-key TOTEM for development on macOS and Linux. It keeps Command/Super, Shift, Helix's Space leader, and the two main layers directly available while recovering Tab, Control, Alt, Quote, and Grave through dual-role or layered keys.

Key diagrams are written from the left edge of the keyboard to the right edge. `▽` falls through to a lower layer, and `—` is disabled.

## Base

```text
          Q       W       E       R       T               Y       U       I       O       P
          A       S       D       F       G               H       J       K       L       ;
Shift     Z       X       C       V       B               N       M       ,       .       /     Ctrl/Esc
                          GUI   NAV/Tab   Space           Enter    SYM   Backspace
```

- `GUI` is a sticky modifier: Command on macOS and Super on Linux.
- `Shift` is sticky and can be chained with the other sticky modifiers.
- Tap `NAV/Tab` for Tab; hold it for NAV.
- Tap `Ctrl/Esc` for Escape; hold it for Control. Pressing another key while it is held resolves Control immediately, keeping Linux shortcuts such as Control+C and Control+V easy.
- `Backspace` is dedicated and can be held to repeat.
- `Space` remains a dedicated inner-thumb key for Helix's Space leader.

The dual-role keys use independent 175 ms decisions:

- `Ctrl/Esc` is hold-preferred so pressing another key resolves a Control chord immediately.
- `NAV/Tab` is tap-preferred to protect frequent Tab taps. Hold it past the tapping term before pressing a NAV binding.
- Repeating Tab within 175 ms remains a tap.

Sticky modifiers wait up to five seconds for the next key. This supports Command shortcuts on macOS and Super-led Niri bindings without an OS-specific layer.

Copy and paste stay directly accessible on both operating systems: tap sticky GUI before C or V on macOS, or hold `Ctrl/Esc` while pressing C or V on Linux. For terminals which use Control+Shift+C and Control+Shift+V, tap sticky Shift before the Linux chord.

## NAV

Hold `NAV/Tab` to activate NAV.

```text
          1       2       3       4       5               6       7       8       9       0
       Ctrl     Alt     GUI   Shift    Caps Word        Left    Down      Up    Right      —
  ▽       —   Alt+F   Alt+V   Alt+N Shift+Alt+V         Home  PageDn  PageUp      End      —       Del
                           ▽       —       ▽               ▽       ▽       ▽
```

The home-row modifier group provides sticky Control, Alt, GUI, and Shift. Its order puts the most-used Shift and GUI modifiers on the index and middle fingers. Alt remains available here for occasional Option/Alt chords, while the dedicated tmux bindings keep frequent tmux operations on the same layer. The right home row follows Helix/Vim `H J K L` direction ordering. The right outer thumb falls through to dedicated Backspace.

Digits intentionally exist on both NAV and SYM. This lets either layer hand expose workspace, terminal, or application numbers while the other hand operates Command, Super, or Alt.

## SYM

Hold `SYM` to activate SYM.

```text
          1       2       3       4       5               6       7       8       9       0
          <       >       : Shift/=       `               -       (       [       \       '
  ▽       &       $       !       *       @               _       )       ]       .       /         ~
                           ▽       ▽       ▽               ▽       —       ▽
```

The transparent outer-left bottom key exposes sticky Shift. It derives the paired symbols without dedicating more positions:

| Key | With sticky Shift |
| --- | --- |
| Grave | Tilde |
| Quote | Double quote |
| Backslash | Pipe |
| Equal | Plus |
| Left/right bracket | Left/right brace |

The Equal key also acts as Shift while held, preserving the original Corne behavior.

## FN

FN is a conditional system layer. Hold NAV and SYM together to activate it; there is no independent FN key.

```text
          F1      F2      F3      F4      F5              F6      F7      F8      F9     F10
         F11     F12    BT 0    BT 1    BT 2            Prev    Vol-    Play    Vol+    Next
 Boot  BT Clear    —      BLE     USB       —            Mute Bright- Bright+   Print Mac Shot     Reset
                          GUI       ▽   Space           Enter      ▽   Backspace
```

- `BT 0`, `BT 1`, and `BT 2` select that profile and explicitly switch output to Bluetooth. The intended pairing is profile 0 for macOS, profile 1 for Linux, and profile 2 as a spare, but the profile identity is determined by pairing order.
- `BLE` and `USB` select an output directly instead of toggling unknown state.
- `Print` sends Print Screen for Linux/Niri.
- `Mac Shot` sends Command+Shift+4 for macOS region capture.
- Media and brightness keys use standard HID consumer controls.
- `BT Clear` clears the currently selected Bluetooth profile.
- Bootloader and reset are placed at guarded outer positions because they interrupt normal keyboard operation.

## Pairing hosts

1. Hold NAV and SYM, then press `BT 0`.
2. Pair the keyboard with the macOS host.
3. Select `BT 1` and pair the Linux host.
4. Use the corresponding profile key to switch hosts later.

Use `BT Clear` on the selected profile before re-pairing it. The USB key always selects the wired connection without changing the active Bluetooth profile.
