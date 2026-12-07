<h1 align="center">ESP32 2-Channel Relay Board</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> · <b>English</b>
</p>

<p align="center">
  <b>Two-channel relay board powered by an ESP32</b><br>
  Wi-Fi + Bluetooth · USB-C auto-programming · opto-isolated relays · NO/COM/NC terminals
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32--WROOM--32-E7352C?logo=espressif&logoColor=white" alt="ESP32-WROOM-32">
  <img src="https://img.shields.io/badge/Supply-5%20V%20USB--C-F9A825" alt="5 V USB-C">
  <img src="https://img.shields.io/badge/Relays-2%20channels-2E7D32" alt="2 relays">
  <img src="https://img.shields.io/badge/Design-KiCad%2010-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/License-CERN--OHL--P--2.0-green" alt="CERN-OHL-P-2.0">
</p>

<p align="center">
  <img src="docs/pcb-3d-front.png" width="85%" alt="ESP32 2-Channel Relay Board">
</p>

---

## Overview

A board that controls **two relays** with an **ESP32-WROOM-32**, for smart-home projects that switch appliances over Wi-Fi or Bluetooth. The built-in USB-C programmer means a single cable powers the board, uploads firmware and shows the serial log — no external programmer and no need to hold BOOT.

## Features

- 📶 **ESP32-WROOM-32** — 2.4 GHz Wi-Fi + Bluetooth, programmable with Arduino IDE, PlatformIO or ESP-IDF.
- 🔌 **USB-C with CP2102N** — automatic reset/boot during upload, ESD protection on the USB port.
- 🔀 **Two SPDT relays** — each channel exposes **NO / COM / NC** on a screw terminal.
- 🛡️ **PC817 optocouplers** — isolate the ESP32 control side from the relay coils.
- 💡 **Indicators** — power LED plus a status LED for each relay.
- 🔘 **BOOT / RESET buttons** on board.

## Specifications

| Parameter | Value |
|---|---|
| Microcontroller | ESP32-WROOM-32 (Wi-Fi + Bluetooth) |
| Supply | 5 V via USB-C or a 2-pin XH header |
| Regulator | AMS1117-3.3 |
| USB | USB-C, CP2102N bridge, USBLC6-2SC6 ESD protection |
| Relays | 2 × SRD-05VDC-SL-C (SPDT, 5 V coil) |
| Contact rating | 10 A 250 VAC / 10 A 30 VDC (per relay datasheet) |
| Outputs | 2 × 3-pin 5.08 mm terminals: NO – COM – NC |
| Control pins | IO32 (relay 1), IO33 (relay 2), active low |
| PCB | 52.5 × 88.5 mm, 2 layers |

## How it works

```
USB-C ──┬── USBLC6 (ESD) ── CP2102N ── TX/RX ──────────────┐
        │                     │ DTR/RTS                    │
        │                     └─ 2×BC847W (auto reset/boot)─┤
        │                                                   ▼
        ├── 5V ── AMS1117-3.3 ── 3V3 ───────────────► ESP32-WROOM-32
        │                                              IO32 │ IO33
        │                                                   ▼
        └── 5V ── PC817 (opto) ── BC847 ── Relay K1 / K2 ── J1 / J2
```

Each relay channel works like this:

1. The ESP32 pulls its control pin (IO32 / IO33) **LOW**.
2. Current flows through the **PC817** LED and the red status LED.
3. The optocoupler turns on the **BC847** transistor, which switches the relay coil to GND → **relay energises**, COM connects to NO.
4. A **1N4007** diode clamps the coil's back-EMF when it releases.

## Wiring

### Power

Plug in a **USB-C** cable from a computer or a 5 V charger (≥ 1 A). For permanent installs, 5 V can be fed through header **J4** (XH 2.54 mm). The yellow LED shows power.

### Connecting a load

Each relay has a 3-pin **NO – COM – NC** terminal:

| Terminal | Meaning | Use when |
|---|---|---|
| **COM** | Common | Always connect one wire of the load / supply here |
| **NO** | Normally open | Load is **on** while the relay is energised (most common) |
| **NC** | Normally closed | Load is **off** while the relay is energised |

Example — switching a mains lamp: **L** from the outlet → **COM**, **NO** → lamp, **N** goes straight to the lamp.

> [!WARNING]
> The relay outputs can switch 220 VAC mains. Disconnect power before wiring, never touch the board while mains is connected, and install it in an insulated enclosure.

## Programming

| Function | ESP32 pin | Notes |
|---|---|---|
| Relay 1 (J1) | **IO32** | LOW = relay on |
| Relay 2 (J2) | **IO33** | LOW = relay on |
| BOOT | IO0 | BOOT button, automatic during upload |
| RESET | EN | RESET button, automatic during upload |
| UART | TX0 / RX0 | Serial over USB-C |

Arduino example — toggle relay 1 every second:

```cpp
#define RELAY1 32
#define RELAY2 33

void setup() {
  pinMode(RELAY1, OUTPUT); digitalWrite(RELAY1, HIGH);  // HIGH = off
  pinMode(RELAY2, OUTPUT); digitalWrite(RELAY2, HIGH);
}

void loop() {
  digitalWrite(RELAY1, LOW);  delay(1000);  // relay 1 on
  digitalWrite(RELAY1, HIGH); delay(1000);  // relay 1 off
}
```

In Arduino IDE select **ESP32 Dev Module**, plug in USB-C and click Upload.

## Images

| Top | Bottom |
|:---:|:---:|
| <img src="docs/pcb-top.png" width="380" alt="Top"> | <img src="docs/pcb-bottom.png" width="380" alt="Bottom"> |

## Bill of materials

| Ref | Part | Package |
|---|---|---|
| U4 | ESP32-WROOM-32 | Module |
| U8 | CP2102N | QFN-28 |
| U1 | AMS1117-3.3 | SOT-223 |
| U7 | USBLC6-2SC6 | SOT-23-6 |
| U5, U6 | PC817 | SMD DIP-4 |
| K1, K2 | SRD-05VDC-SL-C relay | THT |
| Q1, Q2 | BC847 (NPN) | SOT-23 |
| Q3, Q4 | BC847W (NPN) | SOT-323 |
| D3, D5 | 1N4007 | SMA |
| D8 | 1N4148 | SOD-123 |
| D1 | Yellow LED (power) | 0603 |
| D2, D4 | Red LED (relay status) | 0603 |
| J3 | USB-C 16-pin receptacle | SMD |
| J1, J2 | 3-pin 5.08 mm terminal | THT |
| J4 | 2-pin XH 2.54 mm header | THT |
| SW3, SW4 | SMD push button | — |
| C1, C2 | 22 µF | 0603 |
| C3, C14 | 10 µF | 0603 |
| C4, C10, C13 | 100 nF | 0603 |
| R2–R5, R13, R20, R21 | 10 kΩ | 0603 |
| R6, R7 | 5.6 kΩ | 0805 |
| R8, R10 | 2.2 kΩ | 0805 |
| R9, R11 | 1 kΩ | 0603 |
| R1 | 2 kΩ | 0603 |

## Opening the project

Requires **KiCad 10** or newer.

```bash
git clone https://github.com/Shuzukochan/ESP32-2-Relay.git
```

Open `ESP32-2-Relay.kicad_pro`. Symbols, footprints and 3D models are included in `Shuzuko_lib/` — nothing else to install.

```text
ESP32-2-Relay/
├── ESP32-2-Relay.kicad_pro / _sch / _pcb   # KiCad project
├── Shuzuko_lib/                            # Symbols, footprints, 3D models
├── docs/                                   # Renders
└── ESP32-2-Relay.rar                       # Project archive
```

## License

Released under the [CERN Open Hardware Licence v2 – Permissive](LICENSE) · © 2024 Shuzukochan
