# Cat Collar Trainer Project

## Overview

This project is a low-power ESP32-C3 based cat collar trainer device with vibration motor feedback, battery operation, deep sleep scheduler, and optional Home Assistant integration.

The device supports two main operating modes:

1. Meal Schedule Mode (low power, RTC based)
2. Training Mode (live control via WiFi / Web / Home Assistant)

Configuration is done when USB is connected.

The firmware is based on ESPHome with custom logic.

---

## Features

- ESP32-C3 custom PCB
- Vibration motor output
- Battery powered with protection
- USB-C charging (MCP73831)
- Battery voltage monitoring
- Deep sleep scheduler
- Web UI control
- Home Assistant support
- Config mode when charging
- Up to 6 daily schedules
- Ultra low power mode

---

## Operating Modes

### Meal Schedule Mode

- WiFi OFF
- Deep sleep enabled
- RTC wakeup
- Execute scheduled vibration
- Return to sleep

Used for deaf cat meal signaling.

### Training Mode

- WiFi ON
- Web server enabled
- ESPHome API enabled
- Home Assistant supported
- Instant motor control

Used for training.

### Config Mode

Activated when USB is connected.

Allows:

- Change mode
- Set schedules
- Connect WiFi
- Update firmware

---

## Scheduler

- Max 6 schedules per day
- Each schedule has:
  - hour
  - minute
  - enable flag
- Stored in flash
- Deep sleep between events

---

## Pin Mapping

| GPIO | Function |
|------|----------|
| GPIO7 | Motor control |
| GPIO6 | Battery ADC |
| GPIO10 | Divider enable |
| GPIO3 | USB detect |
| GPIO8 | LED |

---

## Firmware

See firmware.md

## Hardware

See hardware.md