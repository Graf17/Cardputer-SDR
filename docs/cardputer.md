# M5Stack Cardputer (original)

The `cardputer` profile supports the original Cardputer, which uses the same
ESP32-S3FN8 receiver as the ADV but has different keyboard and speaker
hardware. The spectrum/waterfall UI is shared with the ADV.

## Build and install

```sh
git submodule update --init --recursive
python tools/build_firmware.py --profile cardputer --version local --output artifacts
```

Install `esp-sdr-cardputer.bin` from the generated artifacts with M5Launcher,
or flash that merged image over USB at offset `0x0`. It includes the
bootloader and partition table; the app-only image cannot be installed by
itself.

## Hardware differences

- The original Cardputer's 74HC138 keyboard is scanned through GPIO. During
  listen mode the receiver uses short capture runs so key presses are checked
  between runs; a key may take up to about 250 ms to respond.
- The NS4168 speaker amplifier receives I2S directly. Unlike the ADV, the
  original Cardputer has no ES8311 codec to initialize.
- The LCD uses the same ST7789V2 dimensions and pin assignment as the ADV.

See [cardputer-adv.md](cardputer-adv.md) for the shared controls and
spectrum/listen/scanner behavior. The original Cardputer profile does not
change the ADV firmware profile.
