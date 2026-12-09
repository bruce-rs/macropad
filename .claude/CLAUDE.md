# macropad2: project notes for Claude

A ZMK config repo for a small wireless macropad: a nice!nano v2 (nRF52840, Pro Micro pinout), directly wired keys, and a 0.91" 128x32 SSD1306 OLED that shows a custom "rainy city" animation. Built on a breadboard first; it will be soldered later.

## Current state

- 9 keys in firmware, 3 rows of 3 (media, volume, navigation). Keys 1-2 are verified on hardware; keys 3-9 are in firmware but not yet tested on the breadboard. The README is written for n keys.
- OLED working, running `rain_screen.c` full screen (no battery or status widgets, by choice).
- Runs on USB power for now. A 3.7V LiPo will be soldered to `B+`/`B-` after the breadboard phase.
- The owner uses macOS. The keymap uses media keys (consumer codes) and plain navigation keys, which need no OS-specific modifiers; use `LG(...)` (Cmd) for any future shortcuts.

## Build

- ZMK **v0.3** (pinned in `config/west.yml`), Zephyr 3.5, LVGL 8.
- GitHub Actions builds on push: `build.yaml` targets board `nice_nano_v2`, shield `macropad2`.
- Flash: double-tap `RST` to `GND`, then drag the `.uf2` onto the `NICENANO` drive.
- There is no local toolchain. GitHub Actions is the only real compile check.

## Pins (nice!nano silkscreen labels → Pro Micro index)

| Use | Pin | Overlay |
| --- | --- | --- |
| Key 1 | `022` | `&pro_micro 4` |
| Key 2 | `024` | `&pro_micro 5` |
| Key 3 | `100` | `&pro_micro 6` |
| Key 4 | `011` | `&pro_micro 7` |
| Key 5 | `104` | `&pro_micro 8` |
| Key 6 | `106` | `&pro_micro 9` |
| Key 7 | `031` | `&pro_micro 21` |
| Key 8 | `029` | `&pro_micro 20` |
| Key 9 | `002` | `&pro_micro 19` |
| OLED SDA | `017` | I2C, fixed by the board's pinctrl |
| OLED SCK | `020` | I2C, fixed by the board's pinctrl |
| OLED VCC | `VCC` (3.3V, switched by ext-power, on by default) | |

- **`017` and `020` are reserved for I2C.** Never put keys on them.
- Keys 1-3 are the top row (next, play/pause, previous); keys 4-6 the middle row (volume up, mute, volume down); keys 7-9 the bottom row (page up, home, page down).
- Free pins for more keys: `115`, `113`, `111`, `010`, `009`. The mapping lives in ZMK's `app/boards/arm/nice_nano/arduino_pro_micro_pins.dtsi`. There is no local `.zmk/` checkout (it's gitignored and not present), so use the standard nice!nano Pro Micro pinout or fetch the ZMK v0.3 source to check.

## Files

- `boards/shields/macropad2/macropad2.overlay`: `zmk,kscan-gpio-direct` (each key goes from a pin to GND, `GPIO_ACTIVE_LOW | GPIO_PULL_UP`, no diodes), a 1-row matrix transform, and the SSD1306 at `0x3C` on `&pro_micro_i2c` with `clock-frequency = <400000>`.
- `macropad2-layouts.dtsi`: physical layout. `transform = <&default_transform>` is **required** in v0.3, and the build fails without it.
- `macropad2.keymap`: bindings, one per key. Lives in the shield dir (`boards/shields/macropad2/`), not in `config/`.
- `Kconfig.defconfig`: enables `ZMK_DISPLAY`, I2C and SSD1306, the 1-bit LVGL settings (copied from Corne), selects `ZMK_DISPLAY_STATUS_SCREEN_CUSTOM`, and defines `MACROPAD2_RAIN_SCREEN` (selects LV_USE_CANVAS) and `MACROPAD2_SCREEN_INVERT`.
- `rain_screen.c`: implements `zmk_display_status_screen()`. It draws on a 128x32 `LV_IMG_CF_TRUE_COLOR` canvas updated by an `lv_timer` every 40 ms. ZMK convention: black = lit pixel.
- `CMakeLists.txt` (in the shield dir): compiles `rain_screen.c`, following the pattern of ZMK's nice_view shield.
- `config/macropad2.conf`: user settings. Has `CONFIG_ZMK_DISPLAY_BLANK_ON_IDLE=n`. This is where real settings go.
- `boards/shields/macropad2/macropad2.conf`: untouched template boilerplate (all comments). Don't put settings here.

## Adding keys (direct wiring)

For each new key:
1. Add an `input-gpios` entry in the overlay.
2. Increase `columns` and add `RC(0, n)` to the transform map (direct kscan reports every key as row 0, column = index).
3. Add a `&key_physical_attrs` entry in the layouts file.
4. Add a binding in the keymap.

Every key count in these four places must match.

## Gotchas learned the hard way

- **Kconfig defaults in the shield's `Kconfig.defconfig` can lose** to ZMK's own defaults, because ZMK's app Kconfig sources `src/display/Kconfig` before the shield defconfigs. Example: `ZMK_DISPLAY_BLANK_ON_IDLE` has `default y if SSD1306` upstream, so it had to be set in `config/macropad2.conf` instead.
- ZMK initializes the OLED **only at boot**. A screen reconnected while powered stays dark until a reset (tap `RST` to `GND` once).
- A worn breadboard caused a dark screen that looked like a firmware bug. Check contacts and wiring (SDA/SCK swap, 3.3V on VCC) before changing code.
- `zmk keyboard new` generates a 2x2 diode-matrix template. It was converted to direct kscan.
