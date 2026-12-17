# SmartLamps Requirements

**Status:** Draft v0.2. Items marked **TBD** need a decision or a number.

Priority: **M** = must have, **S** = should have, **C** = could have.

## 1. Goal

A simple smart lamp with a 3D-printed body and a custom ESP32-family PCB that connects to a user's existing smart home through Matter over Thread. Control and voice come from the user's ecosystem (Apple Home, Google Home, Alexa), so the product has no app, cloud or voice features of its own.

## 2. Scope

**In scope:** enclosure, PCB, firmware, Matter/Thread commissioning and interoperability testing.

**Out of scope:** custom mobile app, cloud backend, on-device voice recognition, Zigbee, Matter certification for commercial sale (a personal build can use Matter test credentials).

## 3. System requirements

| ID | Requirement | Priority |
|---|---|---|
| SYS-01 | The lamp shall join a user's smart home as a Matter device over Thread. | M |
| SYS-02 | The lamp shall be controllable from Apple Home, Google Home and Amazon Alexa via Matter. **TBD:** which ecosystems are available for testing. | M |
| SYS-03 | Voice control shall come from the ecosystem's assistant; the lamp has no voice hardware or software. | M |
| SYS-04 | The lamp shall be commissioned by scanning a Matter QR code or entering the setup code. | M |
| SYS-05 | The lamp shall work for manual on/off without any network connection. | S |

## 4. Mechanical

| ID | Requirement | Priority |
|---|---|---|
| MECH-01 | The enclosure shall be modelled in SolidWorks and delivered as STL for 3D printing. | M |
| MECH-02 | The enclosure shall be printable on the available FDM printer without supports where practical. **TBD:** printer and build volume. | S |
| MECH-03 | The enclosure shall house the PCB, power input and light source with adequate heat dissipation. **TBD:** thermal limit. | M |
| MECH-04 | The enclosure shall contain no exposed mains voltage; power comes from an external low-voltage adapter (decision 0002). | M |
| MECH-05 | The design shall allow the PCB to be removed for debugging. | C |
| MECH-06 | The design shall allow the Matter QR code label to be fitted to the lamp. | S |

## 5. Electrical

| ID | Requirement | Priority |
|---|---|---|
| ELEC-01 | The PCB shall be built around an ESP32 SoC with an IEEE 802.15.4 radio (Thread) and BLE for commissioning. Baseline: ESP32-C6 (decision 0001). | M |
| ELEC-02 | The PCB shall drive a dimmable, colour-temperature-adjustable light source. **TBD:** LED type (tunable white vs single colour). | M |
| ELEC-03 | The PCB shall provide a physical button for on/off and for pairing/factory reset. | S |
| ELEC-04 | The PCB shall expose programming/debug access (USB or header). | M |
| ELEC-05 | The design shall use a pre-certified RF module rather than a bare chip antenna design. | S |
| ELEC-06 | The PCB shall accept a low-voltage DC input from a certified external adapter, with reverse-polarity and over-current protection. | M |

## 6. Firmware

| ID | Requirement | Priority |
|---|---|---|
| FW-01 | The firmware shall be written with ESP-IDF and ESP-Matter. | M |
| FW-02 | The firmware shall expose the lamp as a Matter dimmable light with colour temperature control (on/off, level, colour temperature clusters). | M |
| FW-03 | The firmware shall restore its last state after power loss. | S |
| FW-04 | The firmware shall support over-the-air updates. | C |
| FW-05 | A factory reset (button hold) shall remove the device from its Thread network and fabric and return it to commissioning mode. | M |

## 7. Communications and interoperability

| ID | Requirement | Priority |
|---|---|---|
| COMM-01 | The lamp shall join a Thread network formed by a standard border router (for example HomePod mini, Apple TV 4K or Nest Hub). | M |
| COMM-02 | The lamp shall commission and operate with at least one major ecosystem, with the others tested where hardware allows. | M |
| COMM-03 | The lamp shall recover automatically after a power cycle or border router reboot. | S |
| COMM-04 | Interoperability test results shall be recorded in `communications/`. | S |

## 8. Safety and compliance

| ID | Requirement | Priority |
|---|---|---|
| SAFE-01 | The design shall use a certified external low-voltage adapter. | M |
| SAFE-02 | The lamp shall be tested for temperature rise and electrical safety before any use unattended. | M |

## 9. Open questions

1. Confirm ESP32-C6 versus ESP32-H2 (Thread-only, no Wi-Fi). See decision 0001.
2. Light source: single-channel white, tunable white, or RGB?
3. Which ecosystems and Thread border routers are available for testing?
4. Is the lamp for personal use only, or intended for wider distribution? Distribution needs Matter certification and electrical compliance.
