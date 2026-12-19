# Waveshare ESP32-P4-WIFI6-Touch-LCD-5, experimental

This is the **ESP32-P4-WIFI6-Touch-LCD-5**: a 5-inch 1280 x 720 IPS panel with an HX8394 MIPI-DSI driver, GT911
capacitive touch, an ESP32-P4 with 32 MB flash and 32 MB PSRAM, and an ESP32-C6 beside it for Wi-Fi. The panel is
portrait, so it lies down as 1280 x 720 after a quarter turn, the same pixels as the 7-inch board of the
series ([WAVESHAREP47.md](WAVESHAREP47.md)) but on denser glass.

The display sequence and timings come from Waveshare's audited BSP and example, the touch configuration from the
board's own BSP (which passes no reset or interrupt pin), and the audio wiring from Waveshare's schematic and examples.
It has been tried on one unit of the project's: the picture and its rotation, touch and swipes, the backlight's range
(0 % is off), Wi-Fi and the Voice assistant's microphone and speaker work. The board stays **experimental** until more
screens report.

## Which silicon

The board file assumes **rev3 silicon** ("chip revision: v3.x" in the first lines of the USB log), which is what
Waveshare ships now and what one unit reports ("chip revision v3.2", 32 MB flash). Tessera reads the chip when it
installs a screen and builds for the revision it finds, so a board with earlier silicon gets a firmware for that
([CHIP_REVISIONS.md](CHIP_REVISIONS.md)). Nobody has tried this file on earlier silicon.

## Install

Update Tessera Screen Manager and choose **Waveshare · ESP32-P4-WIFI6-Touch-LCD-5** (marked Experimental) in **New
screen**. Follow [Easy setup](EASY_SETUP.md) to create a profile with its own name, Wi-Fi references and unique
API/OTA keys. Keep an existing working profile if the board is already installed.

The board has two USB-C ports, "USB TO UART" (a bridge chip, the port Waveshare's Arduino examples upload over) and
"USB OTG". The board file keeps the shared logger on UART0, so logs come from the UART port; a screen flashed and
watched over the chip's own USB wants `hardware_uart: USB_SERIAL_JTAG` under `logger:` in its Override YAML. The
browser installer works over either port.

The remote package is `packages/wavesharep45.yaml` and the checkout entry `checkout/wavesharep45.yaml`. Both combine
`packages/core.yaml` with the board file `packages/boards/wavesharep45.yaml`. The board needs ESPHome 2026.9.1 or
newer: the display driver before it does not start rev3 silicon.

## Layout and capabilities

- 1280 x 720 at 294 dpi, the standard look: three columns of two cells lying down and one column of five
  standing up. If the picture is upside down for the way the board hangs, the Rotation setting (180°) turns the
  picture and the touch together.
- The panel is driven by ESPHome's `mipi_dsi` with `model: CUSTOM`: Waveshare's HX8394 sequence, a 58 MHz DPI clock,
  two lanes at 700 Mbit/s, 55 Hz, and a 1280 x 720 picture. ESPHome has no named model for this panel; its driver resets
  the panel and then sends the sequence as it stands, which holds the sleep-out, the orientation and pixel format, the
  panel's 2 lane setting, its power and gamma tables and the display-on. The panel's reset is active high, the opposite
  of ESPHome's own reset pulse, so the reset pin is inverted (`reset_pin: {number: GPIO27, inverted: true}`).
- The backlight is a PWM pin (GPIO26) at 5 kHz: brightness is a percentage, and standby, night mode, Sleep, Wake and
  the alert's flashes are enabled. This panel stays dark below 15 % of the range, so that is its lowest lit level
  (`min_power: 0.15`); 0 % is off.
- The GT911 reports pixel coordinates, with no calibration. Waveshare's BSP names neither a reset nor an interrupt
  GPIO for it on this board (the schematic exposes the nets, the BSP passes none), so it is polled, as on the 10.1-inch
  board of the series.
- Camera tiles, full-screen snapshots and the live camera of the P4 boards, camera alerts and media artwork use the
  shared PSRAM implementation. The board has no camera of its own configured.
- The speaker and the two microphones are the screen's audio, experimental: a media player in Home Assistant,
  Volume, Microphone, Microphone gain, Automatic gain and Echo cancellation under Screen settings. Waveshare wires
  them as on the [Waveshare ESP32-P4 86 panel](WAVESHAREP4.md), so the board takes the 86 panel's audio
  (`packages/hardware/wavesharep4-audio.yaml`). [P4_AUDIO.md](P4_AUDIO.md) says how to choose the plain transport:

  ```yaml
  substitutions:
    AUDIO_TRANSPORT: "i2s"
  ```

- The microSD slot and the MIPI-CSI camera connector stay unused.

## Hardware references

- [Waveshare documentation](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-5) and its
  [schematic](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-5/blob/main/hardware/schematic/ESP32-P4-WIFI6-Touch-LCD-5-Schematic.pdf).
- Waveshare's [board repository](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-5): its HARDWARE.md page
  and its `examples/arduino/libraries/displays/` folder hold the audited pins and the HX8394 sequence.
- Waveshare's BSP components `waveshare/esp32_p4_wifi6_touch_lcd_5` and `waveshare/esp_lcd_hx8394`.
- The pins:
  - Wi-Fi: ESP32-C6 over four-bit SDIO, reset GPIO54, clock GPIO18, command GPIO19, data GPIO14 to GPIO17.
  - The chip's internal regulator on channel 3 at 2.5 V for the MIPI-DSI PHY.
  - I2C: SDA GPIO7, SCL GPIO8, 400 kHz, for the GT911 and the audio codecs (ES8311 at 0x18, ES7210 at 0x40).
  - Touch: GT911, no reset or interrupt GPIO, polled.
  - Backlight: GPIO26, PWM, not inverted, 5 kHz.
  - Display reset: GPIO27.
  - Audio: I2S MCLK GPIO13, BCLK GPIO12, LRCLK GPIO10, speaker data GPIO9, microphone data GPIO11; amplifier enable
    GPIO53, high for on.
  - microSD: data GPIO39 to GPIO42, command GPIO44, clock GPIO43 (not configured).
  - Camera: two MIPI-CSI data lanes with a differential clock (not configured).

## What has been tried

On one unit of the project's: a successful boot and Wi-Fi (the ESP32-C6 joins the network), the picture and its
rotation, taps at the corners and swipes, the backlight's range with 0 % switching the panel off, and the Voice
assistant plugin's microphone and speaker. Not tried yet: standby and wake by touch, an update over the air and a
cold start, echo cancellation, `sensor.<screen>_heap_free` with a full layout and a long run. The microSD slot and the
MIPI-CSI camera port stay unused (the board has no camera of its own).

## What to report while testing

1. The silicon revision from the first lines of the USB log, a successful boot and appearance in Tessera.
2. The picture: colours, the orientation lying down, and whether the HX8394 sequence starts the panel at all. If it
   stays dark, the log's first display lines say whether the DSI bus or the panel failed.
3. The backlight across its range, standby after the timeout and the wake by touch.
4. Taps near each corner, slider drags and edge swipes, lying down and standing up.
5. An update over the air and a cold start.
6. A text-to-speech announcement and the microphones with a voice assistant plugin, and the **Echo cancellation
   status** entity (Enabled, Bypass, Starting or Error).
7. `sensor.<screen>_heap_free` with a full layout, and whether the screen stays up over a long run.

Do not publish Wi-Fi passwords or API/OTA keys with logs.
