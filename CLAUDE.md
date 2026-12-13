# esp32h2-matter-plug

A Tuya CB2S (BK7231N) energy-metering plug with its module replaced by an ESP32-H2 SuperMini: an On/Off Plug-in Unit with power and energy metering, Matter over Thread (FTD, always on; the H2 has no Wi-Fi). Reverse-engineering notes (pinout, BL0937, flash, Tuya schema) are in README.md and `doc/`.

```sh
source ~/.espressif/v6.1/esp-idf/export.sh && idf.py set-target esp32h2 && idf.py build
idf.py build -- -DCMAKE_JOB_POOLS="compile=4;link=1"   # if LTO gets OOM-killed
python3 tools/spake2p_verifier.py <passcode>           # per-device pairing code → main/chip_project_config.h
```
CI only proves it compiles. Its path filters list every build input, so a new root-level build input goes into **both** the `pull_request` and `push` lists. Bumping IDF also means updating `.vscode/settings.json` `idf.currentSetup`.

## Ported from two siblings, and what does NOT carry over
- `uascent-matter-plug` (nRF52840/Zephyr) gave the application: BL0937 driver, EPM/EEM wiring, relay, button, over-power trip. **Its pins are nearly inverted on this plug** (CF P7, CF1 P6, SEL P24, relay P26, LED P8; button RX1/P10 is the same). `main/board_pins.h` + `doc/h2-supermini-pinmap.md` are the truth.
- `esp-demo-matter` (ESP32-C6) gave the platform scaffolding. Its C6 GPIO and radio setup and its esp_matter **patch machinery don't apply**: don't port them.
- Avoided pins: GPIO23/24 (console UART), 26/27 (USB), and the strapping pins 2/3/25. GPIO8 (RGB) and 9 (BOOT) are used only as the module wires them. There's no RF switch, so don't add antenna init.

## Matter data model: `create()` calls ARE the model
- A cluster without its `cluster::*::create()` call is missing from the descriptor and nothing errors. (EPM once shipped with an `Instance` but no `create()` and reported no wattage.) When adding a cluster, add its id to `kRequiredServerClusters` in `power_measurement.cpp` so a miss fails at boot.
- **EPM**: pass `PlugPowerDelegate` (static storage) as `config_t::delegate`. esp_matter's init callback builds the CHIP `Instance`. Never construct one yourself (it double-registers). Declaring exactly `rms_voltage` + `rms_current` is what tells controllers "AC RMS only".
- **EEM**: esp_matter builds the cluster. Talk to it only through the integration header's free functions (`GetClusterInstance()`, `NotifyCumulativeEnergyMeasured()` …). `GetClusterInstance() == nullptr` is the first thing to check after an esp_matter bump.
- Reference for what endpoint 1 should advertise: the Zephyr sibling's `src/default_zap/smart_plug.matter`.

## Calibration: unverified, don't trust readings
`METER_MILLI_COUNTS_PER_SEC_PER_*` and `METER_SEL_HIGH_SELECTS_VOLTAGE` in `app_config.h` are placeholders from the Uascent unit. The Tuya coefficients in the README are multipliers, not our divisors, and the conversion is unknown. Wrong SEL polarity silently swaps V and I. Bench procedure: README "Verification checklist".

## Safety
The BL0937 ground is at mains potential. **Never connect USB while the plug is on mains.** Develop on USB with mains off: everything but real power readings works that way.

## LEDs
RGB (GPIO8) shows the Matter state, yellow (GPIO13) shows the relay (the only confirmation on USB power, since the coil won't click). Once paired, the plug's front LED follows the relay, and an error overrides it. `status_led.cpp` derives this from `RelayIsOn()` and doesn't keep its own copy.
