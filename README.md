# SmartLamps

A simple smart lamp that joins your existing smart home. It speaks **Matter over Thread**, so it works with Apple Home, Google Home, Amazon Alexa and other Matter controllers without a custom app, cloud service or voice integration. Voice control comes for free from whichever ecosystem you already use.

The project covers the whole product: a 3D-printed enclosure, a custom ESP32-based PCB, and the firmware that makes it a Matter light.

**Status:** Concept / requirements phase. Nothing is built yet.

## What it does

- Turns on and off, dims, and adjusts colour temperature from your smart home app.
- Joins your home over Thread and is set up by scanning a Matter QR code.
- Works with any Matter controller and Thread border router (for example HomePod mini, Apple TV 4K or Nest Hub).
- Has a physical button for manual on/off and for pairing or factory reset.

## What it deliberately does not do

- No custom phone app and no cloud account.
- No built-in microphone or voice processing.
- No separate Zigbee support. Matter over Thread is the target.

## Subsystems

| Folder | What lives there |
|---|---|
| [`mechanical/`](mechanical) | SolidWorks source, STEP/STL exports, drawings |
| [`electrical/`](electrical) | KiCad PCB project, BOM, fabrication outputs |
| [`firmware/`](firmware) | ESP32 firmware (ESP-IDF + ESP-Matter) |
| [`communications/`](communications) | Thread/Matter design notes, commissioning and interoperability test logs |
| [`docs/`](docs) | Requirements, architecture decisions, test plans |

## Repo layout

```
SmartLamps/
├── mechanical/
│   ├── cad/          # SolidWorks source (tracked with Git LFS)
│   ├── exports/      # STEP + STL, one set per tagged release
│   └── drawings/
├── electrical/
│   ├── pcb/          # KiCad project
│   ├── bom/
│   └── fabrication/  # Gerbers/drill files per release
├── firmware/
├── communications/
└── docs/
    ├── requirements.md
    └── decisions/    # short architecture decision records
```

## Technology

- **Chip:** ESP32-C6 (Thread, Wi-Fi 6 and BLE in one chip; BLE is used for Matter commissioning). See [decision 0001](docs/decisions/0001-soc-selection.md).
- **Protocol:** Matter over Thread, exposed as a dimmable light with colour temperature control.
- **Power:** low-voltage DC from a certified external adapter. See [decision 0002](docs/decisions/0002-power-supply.md).

## Working conventions

- **Branches:** `main` is always in a known-good state. Work on `feature/<short-name>` branches and merge when it works.
- **Commits:** short imperative subject, e.g. `Add lamp base v1 CAD`.
- **Releases:** tag coordinated milestones (`v0.1-proto`) so the STL, Gerbers and firmware that were tested together stay together.
- **Binary CAD:** `.sldprt`, `.sldasm` and `.slddrw` files are stored with Git LFS. They cannot be merged, so only edit a given CAD file on one branch at a time.
- **Secrets:** this repo is public. Never commit Wi-Fi credentials, Thread network keys or Matter setup codes. See `.gitignore`.

## Development environment

Everything is developed on a single Windows laptop:

- SolidWorks (mechanical)
- KiCad (electrical)
- ESP-IDF for Windows with ESP-Matter (firmware)
- Git + Git LFS

## Licence

Not yet chosen. Until a licence file is added, all rights are reserved by the author.
