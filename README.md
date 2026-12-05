# kbconf — Keyboard Configurations & Firmware

This repository contains the optimized keyboard configurations for:
- **Corne-Num-SF-01** (62-key wireless split keyboard running ZMK)
- **Corne 42-key** (`optimized_corne_omarchy.vil` for Vial / QMK)

## Contents
- `config/corne_num.keymap`: Converted and enhanced 4-layer ZMK keymap for Corne-Num-SF-01.
- `config/corne_num.conf`: Bluetooth and power management configuration.
- `boards/`: Shield devicetree definitions for `corne_num` and `corne_num_oled`.
- `build.yaml`: ZMK GitHub Actions build matrix for nice!nano v2.
- `optimized_corne_omarchy.vil`: Legacy optimized Vial/QMK layout.
- `agents.md`: Comprehensive agent specification, design decisions, ergonomic comparison, and ZMK update workflows.

## Flashing Instructions
1. Firmware is built automatically on every push via GitHub Actions. Download the build artifacts from the **Actions** tab.
2. Put the nice!nano into bootloader mode by double-tapping the hardware reset button.
3. Drag and drop the corresponding `.uf2` file onto the mounted `NICENANO` USB volume (flash left/central half first, then right half).
