

A common feature of user keymaps is to replicate QMK's `autoshift` feature with
a combination of _hold-tap_ and a custom preprocessor macro to reduce code
repetition.

See: the _Autoshift_ tab from [Hold-Tap Behavior Example Use-Cases](https://zmk.dev/docs/behaviors/hold-tap#example-use-cases).

## Alternative to preprocessor macros

### I don't have time, just give me the answer

You can replicate an easy-to-use autoshift by composing various ZMK behaviors to
combine functionality with simplicity. Copy the behaviors from the following
example keymap into your own and use the `&as` binding in place of `AS()`.

<details>
<summary>A full example keymap</summary>

```dts
#include <behaviors.dtsi>
#include <dt-bindings/zmk/keys.h>

/ {
  behaviors {
    as_ht: autoshift_hold_tap {
      compatible = "zmk,behavior-hold-tap";
      label = "AUTOSHIFT_HOLD_TAP";
      #binding-cells = <2>;
      tapping-term-ms = <200>;
      bindings = <&shifted>, <&kp>;
    };
  };

  macros {
    shifted: macro_shifted_kp {
      #binding-cells = <1>;
      label = "MACRO_SHIFTED_KP";
      compatible = "zmk,behavior-macro-one-param";
      bindings =
        <&macro_press &kp LSHFT>,
        <&macro_param_1to1 &macro_tap &kp MACRO_PLACEHOLDER>,
        <&macro_release &kp LSHFT>;
    };

    as: autoshift {
      compatible = "zmk,behavior-macro-one-param";
      #binding-cells = <1>;
      label = "AUTOSHIFT_KP";
      bindings =
        <&macro_press>,
        <&macro_param_1to1>,
        <&macro_param_1to2>,
        <&as_ht MACRO_PLACEHOLDER MACRO_PLACEHOLDER>,
        <&macro_pause_for_release>,
        <&macro_release>,
        <&macro_param_1to1>,
        <&macro_param_1to2>,
        <&as_ht MACRO_PLACEHOLDER MACRO_PLACEHOLDER>;
    };
  };

  keymap {
    compatible = "zmk,keymap";

    default_layer {
      bindings = <
        &as Q  &as W  &as E  &as R  &as T    &as Y  &as U  &as I  &as O  &as P
        &as A  &as S  &as D  &as F  &as G    &as H  &as J  &as K  &as L  &as SEMI
        &as Z  &as X  &as C  &as V  &as B    &as N  &as M  &as COMMA  &as DOT  &as FSLH
    };
  };
};
```
</details>

### Explanation

The approach described in the ZMK documentation boils down to using the hold-tap
behavior to trigger a shifted or regular keypress. With the recent addition of
parameterized macro behaviors in ZMK it is now possible to effectively create an
"autoshift" behavior that a) is only slightly longer to type out, and b) looks
more like normal ZMK bindings.

#### Firstly a parameterized macro:

```dts
  shifted: macro_shifted_kp {
    #binding-cells = <1>;
    label = "MACRO_SHIFTED_KP";
    compatible = "zmk,behavior-macro-one-param";
    bindings =
      <&macro_press &kp LSHFT>,
      <&macro_param_1to1 &macro_tap &kp MACRO_PLACEHOLDER>,
      <&macro_release &kp LSHFT>;
  };
```

This gives us a behavior version of the `LS()` modifier function. Now instead of
writing `&kp LS(A)` we can write `&shifted A`.

#### Next, we define a hold-tap behavior

```dts
  as_ht: autoshift_hold_tap {
    compatible = "zmk,behavior-hold-tap";
    label = "AUTOSHIFT_HOLD_TAP";
    #binding-cells = <2>;
    tapping-term-ms = <135>;
    flavor = "tap-preferred";
    bindings = <&shifted>, <&kp>;
  };
```

This follows the example autoshift behavior from ZMK's documentation, except it
replaces the `&kp` binding for the "hold" action with our `&shifted` macro
behavior. What's the difference? This version wraps our keypress in a sequence
of pressing and releasing the `LSHFT` key. If we were to use this behavior as it
is it would look like `&as_ht A A`.

#### Again, parameterized macros can simplify this, so we'll create one more.

```dts
  as: autoshift {
    compatible = "zmk,behavior-macro-one-param";
    #binding-cells = <1>;
    label = "AUTOSHIFT_KP";
    bindings =
      <&macro_press>,
      <&macro_param_1to1>,
      <&macro_param_1to2>,
      <&as_ht MACRO_PLACEHOLDER MACRO_PLACEHOLDER>,
      <&macro_pause_for_release>,
      <&macro_release>,
      <&macro_param_1to1>,
      <&macro_param_1to2>,
      <&as_ht MACRO_PLACEHOLDER MACRO_PLACEHOLDER>;
  };
```

This macro accepts a single parameter and triggers a single behavior, `&as_ht`
using that parameter for both binding cells. We use `&macro_pause_for_release`
so that holding a key bound to this macro also holds the `&as_ht` binding in the
ZMK behavior queue.

The end result is the simplifed syntax `&as A`


## Why won't I parse custom macros?

These custom preprocessor macros can cut down on boilerplate code and syntactic
sugar but it complicates parsing and serializing significantly. Firstly, to
reliably parse any such macros it more or less requires introducing a
preprocessor to expand the macros to the expected devicetree syntax -- and this
would need to be applied selectively as we want to preserve "standard" macros
like ZMK's modifier functions.

Worse still is the idea of saving keymap changes and restoring expanded syntax
to a macro version. It would require either preserving metadata that indicates a
parsed binding was originally written as a macro (except, what if you want to
create a new auto shift binding in the app?) or the app would need to understand
the intent of the macro and infer how and when to work back to it from the way
ZMK behaviors are being used.

These are some of the problems with the specific concept of autoshift. There is
no limit to how preprocessor macros _may_ be used and it's unrealistic to think
software will catch all such cases to handle them correctly.

### But I don't need the app doesn't "work backward" and reproduce the macro syntax?

The very first design goal for the keymap editor was to produce readable keymap
code. Anything less than that is against the philosophy of the tool. For better
or for worse, the current state of ZMK means that you are not using firmware to
update a keymap, you are building new firmware. This is necessarily a software
development activity and introducing shortcuts like these preprocessor macros
makes that more complex, not less. Devicetree code is therefore a first-class
entity in this system and it's representation and intention must be preserved.

In my humble opinion, if you want to use this tool to edit keymaps then you
don't need preprocessor macros. If you want to use preprocessor macros, then you
don't need this tool.

I know that many users are loading their keymaps into this editor without ever
making or saving changes, and while that used to confuse me I understand that
people like to have graphical representations of their keymaps for reference or
printing. This, too, was a design goal, but if that's all you need you may be
better off with another tool like [caksoylar/keymap-drawer](https://github.com/caksoylar/keymap-drawer).