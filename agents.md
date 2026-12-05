# agents.md — Corne Num SF ZMK Layout Conversion Specification & Agent Directives

## 1. Executive Directive

This document directs the agent to convert the optimized Corne Vial/QMK layout (`optimized_corne_omarchy.vil`) into a production-ready ZMK keymap for the 62-key wireless split keyboard located at `/home/nrd/Corne-Num-SF-01/`.

The agent must:
1. Parse the hardware definitions, matrix transforms, and layer structures from `/home/nrd/Corne-Num-SF-01/firmware/zmk-config/`.
2. Omit the QMK mouse layer (mouse movement, scroll, mouse buttons).
3. Implement the new 4-layer ZMK structure (`BASE`, `NUM`, `NAV`, `ADJUST`) adhering to all physical and logical constraints.
4. Update `firmware/zmk-config/config/corne_num.keymap` and mirror it in the `kbconf` repository.
5. Provide a comparative analysis with the legacy QMK layout, online ergonomic research for Neovim/Tmux, and ZMK update methodologies.
6. Publish the final keymaps and configuration to the GitHub repository `kbconf`.

---

## 2. Hardware Architecture & Layout Specifications

### Hardware Platform (`Corne-Num-SF-01`)
- **Total Keys**: 62 physical keys (31 per half: 5 rows × 6–8 columns).
- **MCU**: nice!nano v2 / SuperMini nRF52840 (Wireless BLE split, Central Left, Peripheral Right).
- **Matrix**: COL2ROW matrix transform (`corne_num.dtsi`):
  - Row 0 (Number row): 12 keys (6 left, 6 right)
  - Row 1 (QWERTY top row + outer/inner extras): 16 keys (8 left, 8 right)
  - Row 2 (Home row + outer/inner extras): 16 keys (8 left, 8 right)
  - Row 3 (Bottom row): 12 keys (6 left, 6 right)
  - Row 4 (Thumb cluster): 6 keys (3 left, 3 right)

### Required Keybindings & Pinpoint Placements

#### Base Layer (Layer 0)
- **Top Row (Row 0)**:
  - Left of `1`: `&kp ESC`
  - Number keys: `&kp N1` through `&kp N0`
  - Far right: `&kp DEL` (Backspace moved to default DEL position)
- **Second Row (Row 1)**:
  - Far-left top extra: `&kp LG(SPACE)` (Alfred / Raycast / Spotlight launcher)
  - Beneath ESC / left of Q: `&kp GRAVE` (Back-tick / tilde)
  - Alpha block: `Q`, `W`, `E`, `R`, `T`
  - Left inner column top: `&kp LBKT` (Left bracket `[`)
  - Right inner column top: `&kp MINUS`
  - Alpha block: `Y`, `U`, `I`, `O`, `P`
  - Where DEL was in default ZMK: `&kp BSPC` (Backspace)
  - Far-right top extra: `&kp RG(RET)` (Cmd+Enter / secondary submit)
- **Third Row (Row 2)**:
  - Far-left bottom extra: `&kp LG(S)` (Save hotkey)
  - CapsLock position: Replaced with `&mt LCTRL TAB` (Tap for Tab, hold for Left Control; CapsLock removed)
  - Home row: `A`, `S`, `D`, `F`, `G`
  - Left inner column bottom: `&kp RBKT` (Right bracket `]`)
  - Right inner column bottom: `&kp EQUAL`
  - Home row: `H`, `J`, `K`, `L`, `&kp SEMI`, `&kp SQT`
  - Far-right bottom extra: `&kp RG(K)` (Cmd+K / Command palette)
- **Fourth Row (Row 3)**:
  - Bottom row: `&kp LSHFT`, `Z`, `X`, `C`, `V`, `B` | `N`, `M`, `COMMA`, `DOT`, `FSLH`, `&kp RSHFT`
- **Thumb Clusters (Row 4)**:
  - **Left Thumb** (from right to left starting with larger key):
    - Larger key (inner, RC(4,7)): `&kp SPACE`
    - Middle key (RC(4,6)): `&mo NAV`
    - Outer key (RC(4,5)): `&kp LGUI`
  - **Right Thumb** (starting with larger key):
    - Larger key (inner, RC(4,15)): `&kp RET` (Enter)
    - Middle key (RC(4,14)): `&mo NUM`
    - Outer key (RC(4,13)): `&kp LALT`
- **Universal Key Guarantee**:
  - `ESC`, `SPACE`, `SHIFT`, `CONTROL`, `ALT`, `GUI`, `ENTER` are directly accessible on this layer.

#### Num Layer (Layer 1 — Coding Symbols & Numpad)
- **Left Side**:
  - Coding symbols and arithmetic operators: `!`, `@`, `#`, `$`, `%`, `^`, `&`, `*`, `+`, `-`, `=`, `/`, `{`, `}`, `[`, `]`, `(`, `)`, `<`, `>`, `_`, `|`, `\`, `~`, `` ` ``, `'`, `"`
- **Right Side**:
  - Top row: Function keys `F6`–`F11` (alongside `F1`–`F5` or symbols)
  - Tenkey Numpad block: `7`, `8`, `9`, `4`, `5`, `6`, `1`, `2`, `3`, `0`, `.`
  - Plus `F12`, `KP_MULTIPLY`, `KP_PLUS`, `KP_DIVIDE`, `BSPC`, `DEL`
- **Explicit Exclusions**:
  - `&studio_unlock` is **completely removed** from this layer.
- **Universal Key Guarantee**:
  - Contains `&kp ESC`, `&kp SPACE`, `&kp LSHFT`, `&kp LCTRL`, `&kp LALT`, `&kp LGUI`, `&kp RET`.

#### Nav Layer (Layer 2 — Window Management, Clipboard & Navigation)
- **Left Side**:
  - Two rows up (Row 0): `&kp LG(LS(N1))` through `&kp LG(LS(N5))` on keys 1–5
  - One row up (Row 1): `&kp LG(N1)` through `&kp LG(N5)` beneath them
  - Row above media keys (Row 2, Home row): WASD arrows eliminated. Replaced with clipboard & editing tools:
    - `&kp LC(A)` (Select All)
    - `&kp LC(X)` (Cut)
    - `&kp LC(C)` (Copy)
    - `&kp LC(V)` (Paste)
    - `&kp LC(Z)` (Undo)
  - Bottom row (Row 3): Media keys (`C_MUTE`, `C_VOL_DN`, `C_VOL_UP`, `C_PP`, `C_NEXT`)
- **Right Side**:
  - Dedicated navigation block on `HJKL`: Left, Down, Up, Right
  - Document navigation: `HOME`, `PG_DN`, `PG_UP`, `END`, `INS`, `PSCRN`
- **Universal Key Guarantee**:
  - Contains `&kp ESC`, `&kp SPACE`, `&kp LSHFT`, `&kp LCTRL`, `&kp LALT`, `&kp LGUI`, `&kp RET`.

#### Adjust Layer (Layer 3 — System, BLE & Hardware Management)
- **Activation**: Tri-layer condition when both `NUM` and `NAV` thumbs are held simultaneously.
- **Hardware Controls**:
  - Bluetooth profiles: `&bt BT_SEL 0` through `&bt BT_SEL 4`, plus `&bt BT_CLR`
  - MCU reset & flashing: `&bootloader` and `&sys_reset` on both halves
- **ZMK Studio Control**:
  - Holds `&studio_unlock` — **the only layer on the keyboard permitted to have this key**.
  - Positioned physically under the **`U`** key (`Row 1, Key 10` on the right half, matching the default Corne Num convention; alternatively under `J` at `Row 2, Key 10`), ensuring quick mnemonic access without accidental activation.
- **Universal Key Guarantee**:
  - Contains `&kp ESC`, `&kp SPACE`, `&kp LSHFT`, `&kp LCTRL`, `&kp LALT`, `&kp LGUI`, `&kp RET`.

---

## 3. Comparative Analysis: Legacy QMK vs. New ZMK Layout

| Attribute | Legacy QMK / Vial (`optimized_corne_omarchy.vil`) | New ZMK Layout (`corne_num.keymap`) | Architectural Benefit |
|---|---|---|---|
| **Form Factor / Key Count** | 42 keys (3×6 + 3, no number row) | 62 keys (5 rows, dedicated num row + outer macro columns) | Eliminates layer gymnastics for raw numbers and window shortcuts. |
| **Mouse Integration** | Dedicated mouse layer (`KC_MS_U`, `KC_BTN1`, etc.) | **Skipped entirely** | Cleaner layout, reduced firmware bloat, zero accidental mouse lockups. |
| **Modifiers / Mod-Tap** | Layer-tap `LT(3, KC_TAB)` on Tab key | Tap-hold `&mt LCTRL TAB` on CapsLock position | Ergonomic home-row adjacent Ctrl for terminal/Neovim without finger strain. |
| **Outer Macro Columns** | Unused / `KC_NO` | Top: `LG(SPACE)` & `RG(RET)`; Bottom: `LG(S)` & `RG(K)` | High-frequency application switching and command palettes in easy reach. |
| **Inner Column Brackets** | Distributed across symbol layers | `[` and `]` physically placed on left inner column | Rapid single-stroke indexing and array brackets in code without switching layers. |
| **Layer Switch Mechanism** | Thumb tap-dance & momentary switches | Dual momentary thumb layers + Zephyr Tri-Layer | Simple, predictable state transitions with instant access to Adjust layer. |
| **Studio / Live Remap** | Vial EEPROM protocol | ZMK Studio GATT/USB endpoint with strict unlock | Secure runtime keymap editing without reflashing firmware. |

---

## 4. Split Keyboard Ergonomics for Programming, Neovim & Tmux

### Neovim Ergonomics
- **HJKL on Dedicated Layer**: Having arrow keys mapped to HJKL on the Nav layer mirrors Vim motions across system applications, web browsers, and file pickers.
- **Control on Hold (CapsLock position)**: Placing Left Control at the CapsLock position (`&mt LCTRL TAB`) is essential for Vim users (`<C-w>`, `<C-d>`, `<C-u>`, `<C-r>`, `<C-o>`, `<C-i>`).
- **Escape Accessibility**: Direct Escape at Row 0 Col 0 ensures instant mode exit back to Normal mode without chord delays.
- **Bracket Navigation**: Direct brackets `[` and `]` on the inner index column accelerate Vim paragraph and block navigation (`[[`, `]]`, `[]`, `][`).

### Tmux & Terminal Shell Ergonomics
- **Prefix Comfort**: Tmux users utilizing `<C-b>` or `<C-a>` benefit from the tap-hold Control key adjacent to `A`.
- **Window & Session Switching**:
  - The Nav layer's top row (`Cmd+1..5` and `Cmd+Shift+1..5`) allows 1-touch switching between terminal tabs, tmux windows, and desktop workspaces.
- **Clipboard Block**:
  - The dedicated Undo/Cut/Copy/Paste row above the media keys provides system-level clipboard actions without interfering with Vim registers.

### Potential Layout Enhancements
1. **Home Row Mods (HRM)**:
   - For users seeking minimal hand travel, implementing bilateral `&mt` on `A, S, D, F` (GUI, Alt, Shift, Ctrl) can further reduce thumb extension.
2. **Combo Sequences**:
   - Adding ZMK combos for `J + K -> ESC` or `F + D -> TAB` provides zero-latency navigation without leaving the home row.

---

## 5. ZMK Layout Update & Flashing Methodologies

### Method A: ZMK Studio (Desktop / Web GUI)
- **Mechanism**: Dynamic runtime updates over USB or Web Bluetooth via ZMK Studio (`https://zmk.studio/` or native desktop client).
- **Procedure**:
  1. Flash firmware built with `CONFIG_ZMK_STUDIO=y`.
  2. Press the tri-layer thumb combination (Hold Left Thumb `NAV` + Right Thumb `NUM`) to enter the `ADJUST` layer.
  3. Press the `&studio_unlock` key (mapped to row 1, col 10).
  4. Connect via ZMK Studio, adjust keybindings in the visual matrix, and save immediately to device storage.
- **Pros/Cons**: Instant feedback without compiling; however, devicetree macros and custom tap-hold timings cannot be created dynamically.

### Method B: GitHub Actions & Continuous Deployment (Recommended)
- **Mechanism**: Declarative Git-driven compilation utilizing the official ZMK building workflow.
- **Procedure**:
  1. Maintain the repository with `config/corne_num.keymap`, `config/corne_num.conf`, and `build.yaml`.
  2. Include `.github/workflows/build.yml` running `zmkfirmware/zmk/.github/workflows/build-user-config.yml@main`.
  3. Push commits to `main`; GitHub Actions triggers Zephyr `west build` to generate `corne_num_left-nice_nano_v2-zmk.uf2` and `corne_num_right-nice_nano_v2-zmk.uf2`.
  4. Double-tap the reset button on each half to mount `NICENANO`, then drag-and-drop the UF2 file.

---

## 6. GitHub Repository Setup (`kbconf`)

The target repository structure for `kbconf`:
```text
kbconf/
├── .github/
│   └── workflows/
│       └── build.yml
├── config/
│   ├── corne_num.conf
│   └── corne_num.keymap
├── boards/
│   └── shields/
│       ├── corne_num/
│       └── corne_num_oled/
├── build.yaml
├── agents.md
├── optimized_corne_omarchy.vil
└── README.md
```
