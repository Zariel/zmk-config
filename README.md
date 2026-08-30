# ZMK keyboard configuration

This repository contains ZMK firmware configuration, custom shield definitions, keymaps, and build targets. Firmware is built through the reusable ZMK workflow in [`.github/workflows/build.yml`](.github/workflows/build.yml), with the target matrix defined in [`build.yaml`](build.yaml).

## Boards

| Keyboard | Controller | Documentation |
| --- | --- | --- |
| TOTEM | Seeed Studio XIAO BLE | [Layout, layers, and host controls](boards/shields/totem/README.md) |

Board-specific documentation lives beside each board or shield definition under [`boards/`](boards/).
