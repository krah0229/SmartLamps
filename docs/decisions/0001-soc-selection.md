# 0001: SoC selection

Status: **proposed**

## Context
The lamp needs Wi-Fi/BLE and Thread or Zigbee. The classic ESP32 and ESP32-S3 have no 802.15.4 radio.

## Options
- **ESP32-C6**: Wi-Fi 6, BLE 5, 802.15.4 (Thread/Zigbee). Single chip covers the whole spec.
- **ESP32-H2**: BLE and 802.15.4 only, no Wi-Fi. Thread-only device.
- **ESP32-S3 + separate 802.15.4 chip**: more complexity and cost.

## Decision
Proposed: ESP32-C6 module. Confirm against Espressif's Matter and Zigbee support docs and module availability before PCB layout.
