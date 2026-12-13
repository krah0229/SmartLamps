# SmartLamps

An open smart home lamp, designed and built end to end: 3D-printed enclosure, custom ESP32 PCB, and smart home integration with voice control.

> Status: **early design** (requirements draft, no hardware yet)

## Goals

- **Mechanical:** lamp designed in SolidWorks, 3D printed (FDM)
- **Electrical:** custom PCB around an ESP32 module with Wi-Fi, Bluetooth LE and an 802.15.4 radio (Thread/Zigbee)
- **Smart home:** controllable from a phone app and by voice, integrated via Matter (Thread/Wi-Fi) and/or Zigbee

## Repository layout

| Folder | Contents |
|---|---|
| `mechanical/` | SolidWorks source (`cad/`), STEP/STL exports (`exports/`), drawings |
| `electrical/` | KiCad project (`pcb/`), BOM, Gerbers (`fabrication/`) |
| `firmware/` | ESP32 firmware (ESP-IDF) |
| `communications/` | Matter / Thread / Zigbee design notes and test logs |
| `app/` | Companion app |
| `voice/` | Voice assistant integration (Alexa / Google / Apple Home) |
| `docs/` | Requirements, architecture decisions, test results |

## Getting started

```bash
git clone git@github.com:krah0229/SmartLamps.git
cd SmartLamps
git lfs install      # SolidWorks files, STL/STEP and PDFs are stored in Git LFS
git lfs pull
```

## Conventions

- Branches: `main` is stable; work on `mech/*`, `elec/*`, `fw/*`, `app/*`, `docs/*`.
- Releases are tagged `vMAJOR.MINOR-<stage>` (e.g. `v0.1-proto`). A tag bundles the STL, Gerbers and firmware build that were tested together.
- Commit small, with messages like `elec: add LED driver footprint`.
- Never commit credentials. Use `.env` files (git-ignored).

## Documentation

- [Requirements](docs/requirements.md)
- [Decisions](docs/decisions/)

## Licence

Not yet chosen. Until a licence is added, all rights are reserved by default even though the repo is public. See `docs/decisions/0002-licence.md`.
