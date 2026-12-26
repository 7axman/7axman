<!-- Profile README for the 7axman GitHub account. Handle-only: no real
     name, no location, no employer. Facts below tie to measured artifacts or
     published primary-source research notes. -->

# 7axman

Maker-engineer building small always-on observability hardware and the local-first
tooling around it: quota gauges on glass, LAN telemetry feeds, and simulator-proven
firmware workflows.

**Focus areas**

1. Tiny always-on displays — ESP32 + monochrome OLED, strict RAM/flash budgets.
2. Local-first telemetry — compact JSON feeds, quota/spend observability, graceful
   offline degradation.
3. BLE-MIDI device research — catalogue work on shipping custom-firmware options
   and emulator-based testing.

**Pinned projects**

- **[QUOLED](https://github.com/7axman/QUOLED)** — quota + OLED status ticker for
  ESP32/SSD1306 128×64. Measured: 18.0% static RAM and 37.7% flash on a no-PSRAM
  ESP32-PICO-D4 (PlatformIO size report); sim-proven screenshot pipeline
  included. `C++ · PlatformIO · MIT`
- **[fm1-ble-m5stopwatch](https://github.com/7axman/fm1-ble-m5stopwatch)** —
  M-VAVE FM-1 × M5Stack StopWatch C152 wireless research bundle (`llms.txt` +
  `humans.txt`): ranked integration architectures, BLE master spec, and a live
  2026-12-26 sweep of ≈31 shipping BLE-MIDI custom firmwares (~5% of 615 hub
  entries) with the ~500 ms radio-start flash-corruption note.
  `Markdown · llms.txt · CC-BY-4.0`
- *(third slot reserved — next public build gets pinned here.)*

**Stack**

`ESP32` · `PlatformIO` · `C++` · `ArduinoJson` · `Wokwi` · `Python` · `MIT`

**Now / next (Q1 2027)**

- Now: QUOLED v4.2.2 live on hardware (public MIT repo) and FM-1 × StopWatch
  research bundle published (CC-BY-4.0).
- Next: bench heap/SD/RSSI telemetry for QUOLED; LVGL spike measurement if an
  interactive UI ever earns its RAM.