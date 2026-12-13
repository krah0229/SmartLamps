# SmartLamps Requirements (Draft v0.1)

Status: **draft**. IDs are stable; edit text freely. Priority: **M** = must, **S** = should, **C** = could.

## 1. Overview

A Wi-Fi/BLE and Thread/Zigbee capable table lamp with app and voice control, designed and built as an engineering project.

## 2. Functional requirements

| ID | Requirement | Pri |
|---|---|---|
| F-01 | Lamp switches on/off locally (physical control) and remotely | M |
| F-02 | Brightness adjustable (dimming) | M |
| F-03 | Colour temperature and/or RGB colour adjustable | S |
| F-04 | Controllable from a companion app over the local network | M |
| F-05 | Voice control via at least one assistant (Alexa, Google Home or Apple Home) | M |
| F-06 | Integrates with a smart home ecosystem through Matter | M |
| F-07 | Zigbee and/or Thread connectivity | M |
| F-08 | Lamp keeps working locally if the internet is down | S |
| F-09 | Over-the-air firmware updates | S |
| F-10 | Schedules, scenes and automations | C |
| F-11 | State is restored sensibly after power loss | S |

## 3. Mechanical requirements

| ID | Requirement | Pri |
|---|---|---|
| M-01 | Enclosure fully 3D printable on a typical FDM printer (build volume TBD) | M |
| M-02 | Design modelled in SolidWorks; STEP and STL exported per release | M |
| M-03 | Diffuser/light path gives even illumination without visible LED hotspots | S |
| M-04 | PCB and wiring accessible for service (screws or snap-fit, no glue) | S |
| M-05 | Thermal design keeps printed parts below the material's heat deflection temperature | M |
| M-06 | Material chosen for heat resistance (PETG or better near LEDs) | S |

## 4. Electrical requirements

| ID | Requirement | Pri |
|---|---|---|
| E-01 | Custom PCB designed in KiCad | M |
| E-02 | SoC/module with Wi-Fi, BLE and 802.15.4 (candidate: ESP32-C6) | M |
| E-03 | Mains-isolated or low-voltage supply approach decided early (see Section 6) | M |
| E-04 | LED driver supports PWM dimming without visible flicker | M |
| E-05 | Programming/debug header (USB or tag-connect) | M |
| E-06 | Physical button for on/off and commissioning/reset | M |
| E-07 | Design follows relevant safety guidance for the chosen supply | M |

## 5. Software and connectivity requirements

| ID | Requirement | Pri |
|---|---|---|
| S-01 | Firmware in C/C++ on ESP-IDF | M |
| S-02 | Matter device type: dimmable light or extended colour light | M |
| S-03 | Commissioning via QR code / manual pairing code | M |
| S-04 | Secure by default: no hard-coded credentials, signed OTA if feasible | S |
| S-05 | Companion app platform TBD (see open questions) | S |

## 6. Open questions

1. **Power:** mains-powered (needs isolation and certification awareness) or low-voltage DC (e.g. USB-C 5 V or 12-24 V adapter)? A low-voltage design is much safer and simpler for a first prototype.
2. **Radio strategy:** Thread via Matter only, or also native Zigbee? ESP32-C6 supports both but running them together has constraints; check Espressif docs.
3. **Voice:** rely on Matter controllers (smart speaker/hub does the voice), or add an on-device microphone? On-device voice greatly increases scope.
4. **App:** native/cross-platform app, or rely on the ecosystem's own app via Matter?
5. **Light source:** LED type (single colour, tunable white, RGB, addressable) and target lumen output.
6. **Printer and filament:** build volume and materials available.
7. **Budget and timeline.**
8. **Licence** for hardware and software (see `docs/decisions/0002-licence.md`).

## 7. Out of scope (v1)

- Mains certification (CE/RCM/UL)
- Battery operation
- Custom cloud backend
