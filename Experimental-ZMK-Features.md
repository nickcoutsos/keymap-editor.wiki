## Introduction

Many ZMK users are building firmware from branches that provide additional features but haven't yet been merged into the main ZMK branch. The Keymap Editor expects that you'll be building from the latest official ZMK code and while it won't allow for adding unrecognized behaviors it will leave them alone when loading a keymap that already references them.

In anticipation of these features eventually landing in ZMK officially, I'm going to try to stay ahead and add support for those who want to use it. For you this means you are already able to build (either with GitHub actions or locally) a keymap with the desired features, and can enable the use of new behaviors in the app. Right now this is just at the per-behavior level of granularity, so something like additional properties of an existing behavior won't be supported any time soon.

### ⚠️ Disclaimer

This is my attempt at supporting unsupported features. If things go bad it isn't the end of the world, but you should understand that at the end of the day all this app is doing reading and writing code. Syntax errors aside, you're responsible for building the ZMK firmware either locally or through GitHub actions in a repo that's configured to build from a ZMK repo containing the desired features.

## Available Features

### Mouse Emulation

There are a few forks that include this and I'm hoping that the main difference is just how up to date they are with the core ZMK branch. I'm basing this off of https://github.com/zmkfirmware/zmk/pull/778 which adds

- `zmk,behavior-mouse-move`
- `zmk,behavior-mouse-keys`
- `zmk,behavior-mouse-scroll`