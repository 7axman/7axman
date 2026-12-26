# 7axman

Resurrecting forgotten hardware, putting live telemetry on tiny glass, and building local-first tooling & open field guides — mostly **MIT** and **CC-BY-4.0**.

> *Nothing here was meant to be e-waste. Every claim measured, every step repeatable.*

## What I Build

1. **Upcycled Hardware** — turning abandoned tablets, handhelds, phones, and e-readers into dedicated Linux instruments, kiosks, and control surfaces.
2. **Tiny Glass HUDs** — strict RAM/flash displays showing live quotas, system vitals, and fleet state at a glance. One pane of glass, zero dead lines.
3. **Local-First Agent Tooling** — on-device inference utilities, memory tuning, local STT, and minimal MCP glue for hardware you actually own.
4. **Open Research Field Guides** — evidence-tagged (`[M]` verified / `[E]` inference / `[U]` open) write-ups and hardware maps you can hand to a human or an LLM (`llms.txt`).

## Featured Repos

- **[QUOLED](https://github.com/7axman/QUOLED)** — Quota + OLED status ticker for ESP32 / SSD1306 (128×64). Runs in **18.0% static RAM / 37.7% flash** on a no-PSRAM ESP32-PICO-D4, with a Wokwi/host screenshot pipeline and offline stale-feed degradation. `C++ · PlatformIO · MIT`
- **[fm1-ble-m5stopwatch](https://github.com/7axman/fm1-ble-m5stopwatch)** — M-VAVE FM-1 × M5Stack StopWatch C152 (ESP32-S3) wireless & BLE-MIDI field guide: ranked USB-MIDI / BLE-MIDI / Wi-Fi UDP architectures, master BLE spec, and a live 2026-12-26 sweep of ≈31 shipping BLE-MIDI custom firmwares. `Markdown · llms.txt · CC-BY-4.0`

## Next on the Bench

- macOS Apple Silicon memory-tuning TUI for local LLM / ComfyUI workloads
- Lightweight ProtonVPN WireGuard CLI for macOS
- Allwinner A13 tablet resurrection (static pure-C LVGL HUD, custom touch driver, device-tree, NAND forensics)
- Handheld Linux cyberdeck cockpit & an open device-upcycling playbook

## Stack

`ESP32` · `PlatformIO` · `C / C++` · `Python` · `QML / Qt` · `ArduinoJson` · `Wokwi` · `Linux` · `MIT`

## Say Hi

GitHub doesn't have DMs — drop a note in **[Discussions](https://github.com/7axman/7axman/discussions)** (questions, corrections, collabs, or cool old hardware worth resurrecting).
