## WYSIWYG keymap editing

Existing `.keymap` files are parsed and laid out in a visual editor
(see [Wiki: Defining keyboard layouts]). The generated list of keybinds are then
formatted to match the layout of the keyboard in order to maintain readability.

The original keymap code is a first class citizen, so any time you need to you
can go ahead and edit your source directly without breaking compatibility.

## Combo editing

This allows you to assign a key bind and select input keys visually using a
scaled down mapping of the keymap layout. Supports further configuration of the
`timeout`, `slow-release`, and `layers` properties.

The same behaviours and key codes are available here so your combo can even
trigger custom behaviours or macros you defined within the app!


## Macro editing

This feature enables editing macros defined in your `.keymap` file (as well as
creating new ones of course) and assigning them as custom behaviours in your
keymap. Eventually this will support reading macros that you may have your
keymap include from separate `.dtsi` files.


## Support for custom behaviour definitions

Custom behaviors in your keymap (like homerow mods!) can be bound to keys in the
keymap (and combos, and macros!). At this time these behaviors are read-only,
but edits can stil be made to the source code directly without problems.

[Wiki: Defining keyboard layouts]: (https://github.com/nickcoutsos/keymap-editor/wiki/Defining-keyboard-layouts#how-are-layouts-defined)