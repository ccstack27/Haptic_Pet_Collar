# AI INDEX — Cat Collar Trainer Project

This file provides full context for AI tools (Codex / JetBrains AI / LLM)
to understand the architecture of the Cat Collar Trainer project.

All AI tools should read this file first.

---

## Project Summary

See:
about.md

This project is a low-power ESP32-C3 based cat collar trainer device with:

- vibration motor
- LiPo battery
- MCP73831 charger
- deep sleep scheduler
- web UI control
- Home Assistant support
- dual operating modes

Main modes:

1. Meal Schedule Mode (low power)
2. Training Mode (WiFi control)
3. Config Mode (when USB connected)

---

## Documentation Files

### Project overview

about.md

Contains:

- feature list
- operating modes
- scheduler concept
- pin mapping

### Firmware architecture

firmware_architecture.md

Contains:

- boot logic
- scheduler logic
- globals storage
- deep sleep flow
- config mode
- training mode
- battery measurement logic

### Hardware architecture

hardware_power_architecture.md

Contains:

- ESP32-C3 hardware
- MCP73831 charger
- NMOS motor driver
- battery divider with NMOS switch
- GPIO mapping
- low power design

---

## Hardware Summary

MCU: ESP32-C3

GPIO map:

GPIO3  → USB detect (MCP73831 STAT)
GPIO6  → Battery ADC
GPIO7  → Motor NMOS gate
GPIO8  → LED
GPIO10 → Divider enable NMOS

Battery divider enabled only when measuring.

Motor controlled via NMOS + diode.

USB detect used to enter config mode.

---

## Firmware Summary

Firmware based on ESPHome.

Main components:

- globals for mode + schedule
- deep_sleep
- web_server
- api
- captive portal
- battery measurement script
- scheduler algorithm

Mode values:

0 = meal mode
1 = training mode

Boot logic:

if USB connected:
    config mode

else if mode == meal:
    scheduler

else:
    training mode

---

## Scheduler Summary

Max schedules: 6

Each schedule:

hour
minute
enabled

Stored in flash.

Meal mode flow:

wake
read time
find next schedule
sleep until next
wake
beep
sleep

WiFi disabled in meal mode.

---

## Config Mode

Triggered when USB connected.

WiFi ON
Web server ON
API ON

User can:

- set schedules
- change mode
- connect WiFi
- update firmware

---

## Training Mode

WiFi ON
Web server ON
API ON

Supports:

- browser control
- phone
- laptop
- Home Assistant

---

## Meal Mode

WiFi OFF
Deep sleep ON
RTC wakeup
Battery saving

---

## AI Notes

This project is designed for:

low power
battery device
ESPHome firmware
custom PCB
dual mode operation

AI should preserve:

- pin mapping
- mode logic
- scheduler structure
- divider enable logic
- USB detect logic

Do not remove deep sleep logic.
Do not remove NMOS divider.
Do not change GPIO mapping unless requested.