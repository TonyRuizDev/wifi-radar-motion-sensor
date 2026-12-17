# WiFi radar motion sensor (version 4)

A small board that detects motion in a room by measuring disturbances in your WiFi signal. No camera, no microphone.

- **No motion:** a green radar scanner sweeps back and forth
- **Motion:** the screen turns red and says MOTION
- **Calibrating or no WiFi:** orange screen

Built with ESPHome, works with Home Assistant. Detection uses [ESPectre](https://esphome.io/components/espectre/).

## What you need

- LILYGO T-Display (the ESP32 version with the 1.14 inch screen)
- A USB cable with data lines (not a charge-only cable)
- ESPHome (Home Assistant add-on, or on your PC: `pip install esphome`)
- 2.4 GHz WiFi (5 GHz does not work with this board)

## How to install

1. Next to the YAML file, create a `secrets.yaml` containing:
   ```yaml
   wifi_ssid: "your WiFi name"
   wifi_password: "your password"
   ```
2. Connect the board with USB.
3. Flash it:
   ```
   esphome run wifi-radar-motion-sensor-v4.yaml
   ```
   The first build takes a few minutes. After that you can flash wirelessly.
4. Leave the board completely still for 30 seconds while it calibrates (orange screen). Then the radar starts.

## Tips

- Put it in a fixed spot, roughly between you and the router. Moving it means calibrating again (unplug and replug the power).
- Stay still while it calibrates, otherwise it will be less sensitive.
- Flash error or no connection? Hold the BOOT button (IO0) while pressing reset, then try again.
- Does your board have only 4 MB of flash? Set `flash_size` in the file to `4MB`.
- Different board or display? The pins and display type will not match.

## Please note

It reports **motion, not true presence**. Someone sitting still on the couch may be seen as "empty". In Home Assistant, add an off-delay.

Use at your own risk. This is a hobby project, tested on a LILYGO T-Display ESP32. There is also a [Dutch version](https://github.com/TonyRuizDev/wifi-radar-bewegingsmelder).
