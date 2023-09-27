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


### Parameterized Macros (work in progress)

ZMK Added support for Parameterized Macros some time ago and I had a few
roadblocks to work out in order to add support for the functionality in the
editor. For a little detail on that see [Wiki: Limitations of the Keymap Editor - Parameterized Macros](https://github.com/nickcoutsos/keymap-editor/wiki/Limitations-of-the-Keymap-Editor#parameterized-macros).

I've been working on a few different approaches to find a way to deal with the
above problem without ending up with a solution that's too specific to those
edge cases (and setting myself up for more manual work as soon as new behaviors
with the same problems get introduced) and I've finally started to make some
progress.

Things are a little fluid right now because experimentation required making
changes in a number of places and I want to be able to test and deploy things
in smaller chunks, but the current state of the feature is:

- Parameterized macros already defined in your keymap (raw devicetree code) can
  be parsed and resolve the appropriate parameter types\*
- The macro editor will allow you to include control bindings to reference macro
  parameters (eg `&macro_param_1to1`, etc) and your selections here will affect
  the resulting `compatible` and `#binding-cells` properties automatically.
- There isn't a way to set `MACRO_PLACEHOLDER` currently. You'll have to set
  _some_ value in the macro bindings and during execution your parameter will
  replace that value just as it would with `MACRO_PLACEHOLDER`.
  - The app is already able to analyze the macro's bindings to determine which
    part of which binding is affected by which parameter (that's how parameter
    resolution works), eventually this will allow the UI to provide visual cues
    and point out issues such as control bindings that would have no effect.

More details to come.


<sup><em>
*If you've read the above I hope you can appreciate that this is quite hard.
For many behavior types this is fairly trivial but with those that accept a
"command" parameter that optionally requires an additional parameter to be added
there's an undefined behavior for trying to target the first parameter. In this
case and any other where I just can't figure it out the result will be treating
it as a "raw" parameter where you enter whatever you want.
</em></sup>

## Support for custom behaviour definitions

Custom behaviors in your keymap (like homerow mods!) can be bound to keys in the
keymap (and combos, and macros!). At this time these behaviors are read-only,
but edits can stil be made to the source code directly without problems.

[Wiki: Defining keyboard layouts]: (https://github.com/nickcoutsos/keymap-editor/wiki/Defining-keyboard-layouts#how-are-layouts-defined)