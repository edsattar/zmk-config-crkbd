# Corne 42 · OLED

[Edit this layout in CustomKeymap](https://customkeymap.com/?load=https%3A%2F%2Fraw.githubusercontent.com%2Fedsattar%2Fzmk-config-crkbd%2Fmaster%2Fconfig%2Fcorne.keymap&view=single&layer=0) · [Download a build](https://github.com/edsattar/zmk-config-crkbd/actions/workflows/build.yml?query=branch%3Amaster) · [Get KeyPeek](https://github.com/srwi/keypeek/releases/latest)

The saved layout lives in [config/corne.keymap](config/corne.keymap) on `master`. Each half uses a SuperMini nRF52840 controller and an OLED. The left half connects to the computer over Bluetooth or USB and sends key and layer events to the KeyPeek overlay.

## Using the five layers

| Layer | How to get there | What to try |
| --- | --- | --- |
| 0 · Base | Default | Tap the middle left thumb for Tab or the middle right thumb for Backspace. |
| 1 · Lower | Hold the middle left thumb | W E R, S D F and X C V form a phone keypad. The far-left thumb types 0. H J K L are arrows. |
| 2 · Raise | Hold the middle right thumb | S gives `$` and D gives `%` on a US layout. |
| 3 · Function | Hold the middle left thumb first, then hold the middle right thumb | The number pad becomes F1–F9. T, G and B give F12, F11 and F10. Q, A and Z give F13–F15. |
| 4 · Gaming | Hold Lower and tap the far-right thumb, then release both | Dedicated Ctrl and Space. Tap the far-right thumb again to return to Base. |

Release the held thumb keys to leave Lower, Raise or Function. **Lower + A clears the current Bluetooth pairing.** Use only when intentionally removing that pairing.

## Save and install a change

1. Open a fresh copy of the layout in CustomKeymap. Make the change and choose **Commit to GitHub**. Check the target is `edsattar/zmk-config-crkbd`, branch `master`, path `config/corne.keymap`. If you use the file download instead, replace that file in GitHub and commit it.
2. In **Actions**, open the successful run for that commit. Download the **firmware** artifact and extract the ZIP.
3. For a layout change, connect the **left** half with a USB data cable. Double-tap its reset button. Copy only `Corne-LEFT-KeyPeek.uf2` to the bootloader drive and let it restart.
4. For a new pair or a change to the firmware on both halves, flash `Corne-RIGHT.uf2` to the right half first, then flash the left. Never swap the two files.

The keycode spellings are chosen for the editor. For example, ZMK defines `DLLR` as an alias of `DOLLAR`. Both send Shift+4.

## KeyPeek

Connect the left half by USB for the first test. Open KeyPeek Desktop and select **Corne**. If locked, enter Function and press **J + K** together at their normal physical positions. Release all keys and retry the connection. The unlock shortcut only works on Function. Choose **Bottom** to centre the overlay. Hold Lower or Raise and watch the layer change.

Try Bluetooth after USB works. If typing works but KeyPeek cannot find the wireless keyboard, Windows may need a new pairing to discover the additional HID interface. Keep USB available. There is no need to reset both halves for a layout edit.

Use KeyPeek for the overlay and CustomKeymap for saved edits. [ZMK Studio](https://zmk.studio/) and the KeyPeek editor can also write directly to the keyboard. Those changes can override the compiled layout and do not sync back to GitHub. Save any changes you want to keep before using **Restore Stock Settings** in Studio to return to the flashed keymap.

## Build details

[ZMK v0.3.0](https://github.com/zmkfirmware/zmk/releases/tag/v0.3.0) and the [KeyPeek modules](config/west.yml) are pinned for repeatable builds. [build.yaml](build.yaml) enables Studio with locking and Raw HID on the left only. [corne.conf](config/corne.conf) holds display, radio and debounce settings. [corne.json](config/corne.json) describes key positions for visual editors.
