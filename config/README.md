# Klipper Configuration

Sanitized Klipper configuration files for this build.

> **Before committing any file here**, remove passwords, API keys, tokens, Wi-Fi credentials, private paths, and other sensitive information. Also review the `#*# <---------------------- SAVE_CONFIG ---------------------->` block at the bottom of `printer.cfg`; it contains calibration data you may or may not want to publish.

## Layout

| Folder | Contents |
|---|---|
| `macros/` | G-code macros |
| `hardware/` | MCU, stepper, driver, and CAN definitions |
| `fans/` | Fan and cooling definitions |
| `sensors/` | Temperature and other sensor definitions |

## To add

- [ ] `printer.cfg`
- [ ] Octopus Pro driver-slot to motor mapping
- [ ] EBB SB2209 CAN configuration (UUID removed or noted)
