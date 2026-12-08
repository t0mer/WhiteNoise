# ESP32-Quad-nRF24L01-Plus-Jammer-Multi-Band-2-4GHz-RF-Controller

> ### ⚠️ Disclaimer
> This project may be illegal to use and is provided for educational and research purposes only. Building or using it is entirely at your own risk. Nothing in this project is a recommendation to deploy it.

This project allows an ESP32 board to control **four nRF24L01+ modules** for RF jamming (Bluetooth jammer, BLE jammer, WiFi jammer, RC jammer, ...) or channel sweeping across multiple 2.4GHz bands. Each module can be independently controlled and jam on its own channel. Modes are selectable via serial commands.

A **1.3" SH1106 OLED (I²C)** mirrors the serial console: all status, help, mode-change, and module-init messages are shown as a scrolling on-device log, so the unit can be operated without a computer attached.

Two **momentary push buttons** — one to toggle the jammers on and off, one to cycle through the operating modes — plus an **RGB status LED** that shows the running state at a glance, mean the unit can be fully operated from the front panel once flashed and wired.

---

## Current State (Overview)

| Area            | Current behaviour                                                                                   |
|-----------------|-----------------------------------------------------------------------------------------------------|
| Boot            | Starts in **standby**, green LED solid, default mode `r` (random Bluetooth hopping). Jammers are not running. |
| Start / stop    | Serial `start` / `stop`, or a press of the physical button (each press toggles).                    |
| Active          | Radios are configured on the selected channels, the ESP32 Bluetooth and Wi-Fi stacks are shut down, and the red LED blinks (300 ms). |
| Mode change     | Serial single-letter command (`r`, `w`, `b`, `u`, `v`, `c`, `f`), or a press of the mode button (cycles `r→w→b→u→v→c→f→r`). Applies immediately if already active. |
| Feedback        | Every message is printed to the serial console and mirrored on the OLED log (8 lines × 21 chars).   |
| Radios          | 4× nRF24L01+ on two SPI buses (HSPI, VSPI); a module that fails to initialise is logged and skipped. |

---

## Connection Overview

Every peripheral and the ESP32 pin it uses. Detailed tables for each block follow below.

| Peripheral             | Interface   | ESP32 Pins                            | Notes                              |
|------------------------|-------------|----------------------------------------|------------------------------------|
| nRF24L01+ #1 / #2      | HSPI        | SCK 14, MOSI 13, MISO 12; CE 26/27, CSN 15/25 | 3.3V only                |
| nRF24L01+ #3 / #4      | VSPI        | SCK 18, MOSI 23, MISO 19; CE 4/16, CSN 2/17   | 3.3V only                |
| OLED SH1106 (1.3")     | I²C         | SDA 21, SCL 22                         | Address `0x3C` (or `0x3D`)         |
| Start/stop button      | Digital in  | GPIO 32 ↔ GND                          | Internal pull-up                   |
| Mode button            | Digital in  | GPIO 36 (VP) ↔ GND                     | Input-only: external 10kΩ pull-up to 3.3V |
| RGB status LED         | Digital out | Red GPIO 33, Green GPIO 5              | Resistor per leg, blue unused      |
| Power                  | —           | 3.3V and GND for all modules           | Never 5V on nRF24L01+              |

---

## Parts Required

Everything needed to build one unit. Quantities are per unit.

| Qty | Part | Notes |
|-----|------|-------|
| 1   | ESP32 dev board (e.g. ESP32 DevKit v1, 30-pin) | Any ESP32 with the GPIOs used below exposed, incl. the VP (GPIO 36) header pin. |
| 4   | nRF24L01+ module | 2.4 GHz radios. **PA+LNA version** (external SMA antenna) for maximum range; plain PCB-antenna version works at shorter range. 3.3V only. |
| 1   | 1.3" OLED display, SH1106, I²C | 128×64, 4-pin (VCC/GND/SCL/SDA), address `0x3C` (some `0x3D`). |
| 2   | Tactile push button (6×6 mm THT) | Start/stop and mode-select buttons. |
| 1   | RGB LED, 5 mm, common cathode | Status LED. Common-anode works too — set `RGB_COMMON_ANODE` in firmware. |
| 2   | Resistor, 220–330 Ω | Current limit for the red and green LED legs. |
| 1   | Resistor, ~10 kΩ | Pull-up for the mode button on GPIO 36 (input-only, no internal pull-up). |
| 4   | Capacitor, 10 µF electrolytic (16 V+) | One across VCC/GND per nRF24L01+ module, for power stability. |
| 4   | Capacitor, 100 nF ceramic *(recommended)* | One in parallel with each 10 µF cap to filter RF current spikes. Optional. |
| 1   | 3.3V power source | The ESP32's onboard 3.3V LDO may be marginal for 4 radios at max power — a dedicated 3.3V regulator is recommended, especially for PA+LNA modules. |
| —   | Jumper wires / PCB, headers | A PCB design lives in [`hardware/`](hardware/); see [`hardware/BOM.csv`](hardware/BOM.csv) for the board-level bill of materials. |

> ⚠️ All nRF24L01+ modules are **3.3V only** — never connect them to 5V.

---

## Wiring

### nRF24L01+ Modules

This guide shows how to connect **four nRF24L01+ modules** to an **ESP32**, using both **HSPI** and **VSPI** SPI buses.

#### 🔌 Pin Connections

| ESP32 Pin | Function       | Module 1 (HSPI) | Module 2 (HSPI) | Module 3 (VSPI) | Module 4 (VSPI) |
|----------|----------------|------------------|------------------|------------------|------------------|
| GPIO14   | HSPI SCK       | SCK              | SCK              | -                | -                |
| GPIO13   | HSPI MOSI      | MOSI             | MOSI             | -                | -                |
| GPIO12   | HSPI MISO      | MISO             | MISO             | -                | -                |
| GPIO26   | CE             | ✅ (Module 1)     | -                | -                | -                |
| GPIO15   | CSN            | ✅ (Module 1)     | -                | -                | -                |
| GPIO27   | CE             | -                | ✅ (Module 2)     | -                | -                |
| GPIO25   | CSN            | -                | ✅ (Module 2)     | -                | -                |
| GPIO18   | VSPI SCK       | -                | -                | SCK              | SCK              |
| GPIO23   | VSPI MOSI      | -                | -                | MOSI             | MOSI             |
| GPIO19   | VSPI MISO      | -                | -                | MISO             | MISO             |
| GPIO4    | CE             | -                | -                | ✅ (Module 3)     | -                |
| GPIO2    | CSN            | -                | -                | ✅ (Module 3)     | -                |
| GPIO16   | CE             | -                | -                | -                | ✅ (Module 4)     |
| GPIO17   | CSN            | -                | -                | -                | ✅ (Module 4)     |

## 📟 OLED Display (1.3" SH1106, I²C)

The display connects over I²C using two pins that are free in the wiring above.
1.3" OLED modules use the **SH1106** controller (132×64 RAM, 128×64 visible);
the `Adafruit_SH110X` library handles the 2-column offset automatically.

| OLED Pin | ESP32 Pin | Function   |
|----------|-----------|------------|
| VCC      | 3.3V      | Power      |
| GND      | GND       | Ground     |
| SDA      | GPIO21    | I²C data   |
| SCL      | GPIO22    | I²C clock  |

Defaults (editable at the top of `WhiteNoise/WhiteNoise.ino`):

- I²C address: `0x3C` (some modules use `0x3D`)
- SDA: `GPIO21`, SCL: `GPIO22`

## 🔘 Start/Stop Button

A single momentary push button toggles the jammers on and off (equivalent to the
`start` / `stop` serial commands). It uses the ESP32's internal pull-up, so no
external resistor is needed — just wire the button between the pin and GND.

| Button Pin | ESP32 Pin | Notes                                   |
|------------|-----------|-----------------------------------------|
| Terminal 1 | GPIO32    | Input, internal pull-up enabled         |
| Terminal 2 | GND       | —                                       |

The press is software-debounced (50 ms) and edge-triggered: each press flips the
state — press once to start, press again to stop. The button pin is editable at
the top of `WhiteNoise/WhiteNoise.ino` (`BUTTON_PIN`).

## 🔁 Mode Button

A second momentary push button cycles through the operating modes in order
(`r → w → b → u → v → c → f → r`). It works whether the jammers are idle or
active; while active the new mode takes effect on the next loop pass, exactly
like changing the mode over serial.

It is wired to the **VP header pin (GPIO 36)**, which is an **input-only** pin
with **no internal pull-up**, so — unlike the start/stop button — it **requires
an external ~10 kΩ pull-up resistor** from the pin to 3.3V. The button then
connects the pin to GND (idle HIGH, pressed LOW).

| Component  | From         | To     | Notes                              |
|------------|--------------|--------|------------------------------------|
| Pull-up    | GPIO 36 (VP) | 3.3V   | ~10 kΩ (4.7k–47k all fine)         |
| Button     | GPIO 36 (VP) | GND    | momentary, software-debounced 50 ms |

```
   3.3V ──[ 10kΩ ]──┬── VP / GPIO 36
                    │
                [ button ]
                    │
                   GND
```

The press is software-debounced (50 ms) and edge-triggered. The button pin is
editable at the top of `WhiteNoise/WhiteNoise.ino` (`MODE_BUTTON_PIN`); VN /
GPIO 39 is an equivalent input-only alternative.

## 🚦 RGB Status LED

An RGB LED shows the running state at a glance:

- **Green (solid)** – jammers idle (standby)
- **Red (blinking)** – jammers active

Only the red and green legs are used; the blue leg can be left unconnected. Each
colour leg should go through a **~220–330 Ω** resistor. Defaults assume a
**common-cathode** LED (shared leg to GND) — set `RGB_COMMON_ANODE true` at the
top of `WhiteNoise/WhiteNoise.ino` for a common-anode LED (shared leg to 3.3V).

| LED Leg       | ESP32 Pin | Notes                                  |
|---------------|-----------|----------------------------------------|
| Red           | GPIO33    | via ~220–330 Ω resistor                |
| Green         | GPIO5     | via ~220–330 Ω resistor                |
| Blue          | —         | unused                                 |
| Common cathode| GND       | (or to 3.3V for a common-anode LED)    |

## ⚠️ Power and Misc

| nRF24L01+ Pin | Connection |
|---------------|------------|
| VCC           | 3.3V *(DO NOT USE 5V!)* |
| GND           | GND        |
| IRQ           | *(Optional, can be left unconnected)* |

> 💡 Tip: Use a **10µF capacitor** between VCC and GND on each module for better power stability.

---

## Hardware Schematic (Full System)

Signal flow between the ESP32 and every peripheral. Pin numbers are GPIO numbers.

```
                          ┌──────────────────────────┐
                          │       ESP32 Dev Board     │
                          └──────────────────────────┘
  HSPI bus  SCK 14 / MOSI 13 / MISO 12
     ├── nRF24L01+ #1   CE 26   CSN 15
     └── nRF24L01+ #2   CE 27   CSN 25

  VSPI bus  SCK 18 / MOSI 23 / MISO 19
     ├── nRF24L01+ #3   CE  4   CSN  2
     └── nRF24L01+ #4   CE 16   CSN 17

  I²C bus   SDA 21 / SCL 22
     └── OLED SH1106    address 0x3C (or 0x3D)

  GPIO 32  ──●── Start/stop button ──── GND      (internal pull-up)

  GPIO 36  ──┬── Mode button ────────── GND      (VP, input-only)
   (VP)      └──[ 10kΩ ]──────────────── 3.3V     (external pull-up required)

  GPIO 33  ──[ 220–330 Ω ]── LED red   ┐
  GPIO 5   ──[ 220–330 Ω ]── LED green ├── common cathode → GND
                                       │   (or → 3.3V if RGB_COMMON_ANODE)
                                       ┘

  Power:  all nRF24L01+ VCC and OLED VCC → 3.3V   (each nRF24 with 10µF to GND)
          all GND pins → ESP32 GND
          Never connect nRF24L01+ to 5V.
```

---

## Serial Commands

- `start` – Initialize and activate all 4 jammers (also available via the physical button)
- `stop` – Deactivate all jammers (also available via the physical button)
- `r` – Random Bluetooth hopping mode (odd/even channels)
- `w` – WiFi channels mode
- `b` – BLE advertising channels mode
- `u` – USB wireless channels mode
- `v` – Video streaming channels mode
- `c` – RC toys/drones channels mode
- `f` – Full spectrum mode (all channels)
- `help` or `?` – Show help

Modes can also be cycled with the physical **mode button** (GPIO 36 / VP).

---

## Required Libraries

Install via the Arduino Library Manager:

- **RF24** (nRF24L01+ radios)
- **Adafruit SH110X** (1.3" SH1106 OLED driver)
- **Adafruit GFX Library** (graphics primitives used by the OLED driver)

---

## Usage

1. Wire up the ESP32, 4x nRF24L01+ modules, and the OLED as shown above.
2. Flash the provided firmware to your ESP32.
3. Open a serial terminal at 115200 baud.
4. Use the commands above, or the physical button, to control the jammers — output appears both in the serial terminal and on the OLED.
5. Check the LED: **green** means standby, **red blinking** means the jammers are active.

---

## Warnings

- **FOR EDUCATIONAL AND TESTING PURPOSES ONLY.** Jamming radio frequencies may be illegal in your country. Always comply with local laws.
- Always power nRF24L01+ modules with **3.3V** (never 5V).
- For best stability, use capacitor filtering for each nRF24L01+ module’s VCC/GND.

---

## License

See [LICENSE.md](LICENSE.md) for license information.
