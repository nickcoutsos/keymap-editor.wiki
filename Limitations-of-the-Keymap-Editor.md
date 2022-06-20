## Overview

For starters, it should be said that this is a keymap editor and not a general editor of all things "keyboard configuration". By this I mean, you can use it to manage your key binds across keymap, combos, and macros, but the application doesn't go to the depth of editing the layout itself or changing lower level details like enabling RGB or changing the bluetooth device name. It is expected that these are configured once early on (possibly by your keyboard's vendor) and won't need to change frequently.

Aside from that, this is a work in progress and a solo project so expect some things are missing or perhaps not as flexible as editing raw code would allow.

## ZMK Features

### Rotary Encoders

The editor will not expose widgets to change the `&inc_dec_kp` bindings for encoders, _but_ it will not remove them from the `.keymap` file either so while you have to make those changes manually for now you are able to switch between manual edits and using the editor without undoing your work.

Also, there is work in ZMK right now to allow for binding arbitrary behaviors to encoders so hopefully by the time I'm ready to implement them in the editor I can work with the newer version instead.

### Beta ZMK Builds

ZMK's build system allows you to target [specific versions](https://zmk.dev/docs/features/beta-testing) of the core project including forks and branches for in-progress development. The keymap editor doesn't interfere with this but it also doesn't take it into consideration so it won't recognize behaviors like those relating to mouse movement until they land in the main branch (or possibly even a little later than that due to the manual work of importing behavior definitions).

### Pre-processor definitions

A very common practice in ZMK keymaps is to define identifiers to make it easier to reference things like layer indices (e.g. `#define NAV 3` and later in the keymap `&mo NAV`).

At the moment I have very basic support for this by parsing define statements in the `.keymap` file and referencing them when parsing individual bind values, but unfortunately this is currently a one-way transformation. That means when you save changes to your keymap the binds will reference the mapped value and not the identifier.

It gets even more complicated in situations where people may wish to replace multiple values like `#define GAME &mo 4` in their bindings list.

While I would like to better support this in the future, the effort isn't trivial and I'll just have to accept that if you want to build your keymap that way you're already more than comfortable enough with continuing to manually edit it yourself.


### Pre-processor includes

There are also a few cases where people will move parts of `.keymap` files into separate `.dtsi` files either for organization or reuse between keyboards. The devicetree parser that reads your keymap files does not currently process `#include` statements, so layers and combos in separate files cannot be edited and macros cannot be bound to keys.


## `zmk-config` Directory structure

### Expected structure

This editor cannot be used to edit keymaps directly inside a clone/fork of the ZMK repository (e.g., with the directory structure `apps/boards/shields/...`). Instead it is meant to be used with repositories like those created by the [User Config Setup Script](https://zmk.dev/docs/user-setup#user-config-setup-script).

### Keymap selection

It also, for the moment, only supports repositories with single keymaps. If your config repository includes keymaps for multiple keyboards the keyboard editor will only consider the keyboard for the first discovered `.keymap` file and ignore the rest.

### Keyboard metadata

As long as an appropriate layout definition is present under `config/info.json` you're good to go, but to help onboard new users the editor will try to automatically generate a layout based on the kscan or matrix transformation data defined in the keyboard's devicetree source. If you want to take advantage of this you should know that it will only look for keyboard data in the local repo (under `config/boards/shields/<keyboard>` or `config/boards/<arch>/<keyboard>`) or the core ZMK repo if your keyboard is present there. It will not look at other repositories even if your build configuration links to one for those details.