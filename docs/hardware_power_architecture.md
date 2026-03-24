# Hardware Design

Custom ESP32-C3 PCB for cat collar trainer.

Low power battery device with motor output.

---

## MCU

ESP32-C3

Requirements:

- low power sleep
- WiFi
- ADC
- RTC

---

## Power

Battery powered.

Includes:

- LiPo battery
- Protection IC
- MCP73831 charger

USB-C charging.

---

## Charger

MCP73831

STAT pin connected to GPIO3.

Used to detect USB / charging.

---

## Motor Driver

Motor controlled by NMOS.

GPIO7 -> gate

Motor -> NMOS -> GND

Diode across motor.

Motor only active when commanded.

---

## Battery Measurement

Divider:

R1 = 100k
R2 = 100k

Midpoint -> GPIO6

Bottom resistor connected to NMOS.

NMOS gate -> GPIO10

Divider only enabled during measurement.

Low power design.

---

## LED

GPIO8

Optional status indicator.

Not required for operation.

---

## Pin Map

GPIO3  USB detect
GPIO6  ADC battery
GPIO7  motor
GPIO8  LED
GPIO10 divider enable

---

## Low Power Design

Divider disabled when not measuring.

WiFi off in sleep.

Deep sleep used in meal mode.

Motor off by default.

---

## Recommended Extras

- external RTC optional
- watchdog optional
- TVS optional
- fuse optional