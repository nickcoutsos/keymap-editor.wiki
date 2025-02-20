If you write in a language other than English, or even use a non US English layout you may be asking how to find accented letters and other symbols. These characters aren't directly represented in [ZMK's keycodes](https://zmk.dev/docs/keymaps/list-of-keycodes#keyboard) because it isn't something described by the USB HID keyboard spec.

**ZMK Locale Generator**

Joel Spadin has created [`zmk-locale-generator`](https://github.com/joelspadin/zmk-locale-generator) which parses a variety of keyboard layouts and generates headers with new keycodes to add to your keymap.

> [!Note]
> Your keyboard will still send QWERTY keys, you need to configure your OS to _interpret_ keyboard input according to the desired layout. The purpose of the headers and alternate keycodes is to make it easier for you to think in terms of your layout and not how it maps to QWERTY.

**Using with Keymap Editor**

In the Keymap Editor app you can load keymaps containing keycodes from zmk-locale-generator.


1. Go to the [latest release](https://github.com/joelspadin/zmk-locale-generator/releases) of zmk-locale-generator
2. Find your desired language, such as `keys_de.h` (if you don't do this ZMK won't compile)
3. Add the file to your repository under the `config/` folder
4. Include the file in your keymap by adding the line `#include "keys_de.h"` (somewhere near the top, with the other `#include ...` lines)

Now keycodes from the included header will become selectable in key binds and their unicode character symbols will be rendered as well.