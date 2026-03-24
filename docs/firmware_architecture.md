# Firmware Architecture

Firmware is based on ESPHome with custom logic.

Main components:

- Mode storage
- Scheduler
- Deep sleep control
- Battery monitor
- USB detect
- Web server
- Home Assistant API

---

## Modes

Stored in global variable.

0 = meal
1 = training

Globals:

- mode
- schedule1..6
- hour
- minute
- enabled

---

## Boot Logic

on_boot:

if USB connected:
    config mode

else:
    if mode == meal:
        run scheduler

    if mode == training:
        start wifi

---

## USB Detect

GPIO3 connected to MCP73831 STAT.

Used to detect charging.

Charging = config mode

---

## Battery Measurement

Divider enabled only during measurement.

Flow:

enable divider
wait
read ADC
disable divider

Low power design.

---

## Scheduler

6 fixed slots.

Each slot:

hour
minute
enabled

Algorithm:

get current time
find next enabled schedule
compute delay
sleep until next

Wakeup:

RTC timer

---

## Deep Sleep

Used in Meal Mode.

WiFi disabled.

Wake only when needed.

---

## Training Mode

WiFi ON

Enabled:

- web_server
- api
- ota

Supports:

- browser
- phone
- laptop
- Home Assistant

---

## Config Mode

Triggered when USB connected.

WiFi ON

User can:

- set schedules
- change mode
- update firmware

---

## Safety

Motor always OFF at boot.

Divider OFF at boot.

WiFi OFF in sleep.

Watchdog recommended.