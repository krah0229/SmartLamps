# 0001: SoC selection

**Status:** Proposed

## Context

The lamp must join a smart home as a Matter device over Thread, commissioned over BLE. Thread needs an IEEE 802.15.4 radio. The classic ESP32 and ESP32-S3 have none, so they cannot do Thread natively.

## Options

| Option | Wi-Fi | BLE | 802.15.4 (Thread/Zigbee) |
|---|---|---|---|
| ESP32 / ESP32-S3 | Yes | Yes | No |
| ESP32-C6 | Yes (Wi-Fi 6) | Yes | Yes |
| ESP32-H2 | No | Yes | Yes |

## Proposed decision

Use the **ESP32-C6**: one chip covers Thread, BLE and Wi-Fi, and Espressif supports Matter on it. The ESP32-H2 (Thread and BLE only) would also work for a Thread-only lamp, so the C6 is chosen mainly for the Wi-Fi fallback and wider development-board availability. Confirm against current datasheets and the ESP-Matter documentation before ordering hardware.

## Consequences

- A pre-certified module is preferred over a bare chip (see ELEC-05).
- Testing Thread needs a Thread border router.
- Zigbee is out of scope; Matter over Thread covers the smart home integration.
