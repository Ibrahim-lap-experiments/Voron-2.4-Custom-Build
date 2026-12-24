<div align="center">

# Voron 2.4 R2 350 — Custom Build

**A CAN-bus Voron 2.4 R2 with 48 V TMC5160 A/B drivers, a Stealthburner / Clockwork 2 toolhead, and a Klipper + Mainsail stack.**

![Voron](https://img.shields.io/badge/Voron-2.4%20R2%20350-red)
![Firmware](https://img.shields.io/badge/Firmware-Klipper-blue)
![UI](https://img.shields.io/badge/UI-Mainsail-orange)
![Toolhead](https://img.shields.io/badge/Toolhead-CAN%20bus-green)
![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow)

<img src="images/printer/hero.png" width="860" alt="Voron 2.4 R2 350 Custom Build">

[Overview](#overview) · [Specifications](#specifications) · [Differences From Stock](#differences-from-stock) · [Electronics](#electronics) · [Power](#power-system) · [Roadmap](#roadmap) · [Safety](#safety)

</div>

---

## Overview

This repository documents my customized **Voron 2.4 R2 350**: the confirmed hardware, electronics, power distribution, Klipper setup, and planned upgrades. It is based on the open-source [Voron Design](https://vorondesign.com/) project and is intended as both a personal build log and a reference for anyone building something similar.

> [!NOTE]
> Only hardware that is physically installed is listed as installed. Anything *planned*, *under investigation*, or *to be added* is labelled as such.

---

## Specifications

| | |
|---|---|
| **Printer** | Voron 2.4 R2, 350 mm class, CoreXY |
| **Controller** | BIGTREETECH Octopus Pro V1.1 |
| **Toolhead** | Stealthburner, Clockwork 2, Trianglelab CHC X-L, 0.4 mm nozzle |
| **Toolhead board** | BIGTREETECH EBB SB2209 CAN (Octopus onboard CAN, no U2C) |
| **A/B drivers** | 2 × BIGTREETECH TMC5160T Plus on 48 V |
| **Bed** | MIC-6 cast aluminum, 350 mm class, 220 V AC / 750 W silicone heater |
| **Firmware** | Klipper |
| **Host** | Laptop running Ubuntu |
| **Interface** | Mainsail |
| **Enclosure** | Temporary plywood panels (insulated upgrade planned) |

---

## Differences From Stock

| Area | Stock Voron 2.4 R2 | This build |
|---|---|---|
| Y-axis rails | 2 × MGN12 | **2 × MGN9** |
| A/B drivers | Onboard-class drivers | **External TMC5160T Plus on a dedicated 48 V supply** |
| Toolhead board | Per chosen toolhead | **EBB SB2209 CAN via Octopus onboard CAN** |
| Hotend | Per chosen toolhead | **Trianglelab CHC X-L** |
| Host | Single-board computer | **Ubuntu laptop** |
| A/B driver cooling | Not specified | Heatsinks and additional 30 mm fans |
| Enclosure | Panels per BOM | Temporary plywood |

The frame, X and Z rails, and belt/pulley arrangement follow the stock design.

---

## Motion System

### Linear rails

| Axis | Configuration |
|---|---|
| X | 1 × MGN12 |
| Y | 2 × MGN9 |
| Z | 4 × MGN9 |

MGN9 on Y is lighter but less rigid than the stock MGN12, which is relevant to the planned lightweight toolhead and future acceleration targets.

### Motors

| Function | Model | Qty |
|---|---|---:|
| A/B | LDO-42STH48-2504AC-1.8 | 2 |
| Z | LDO-42STH48-2004AC (VRN), Rev D | 4 |
| Extruder | LDO-36STH20-1004AHG (VRN), Rev B | 1 |

### Belts and pulleys

Standard Voron arrangement with 6 mm belts. Manufacturer and part numbers are not yet documented.

### A/B motor settings

| Setting | Value |
|---|---|
| Klipper `run_current` | ~0.9–1.0 A |
| Cooling | Heatsinks and additional 30 mm fans (~9000 RPM, estimated) |

`run_current` is the configured Klipper value, not a measured phase current or a statement of the motor's maximum rating.

---

## Toolhead

<div align="center">
  <img src="images/toolhead/1.jpeg" width="500" alt="Stealthburner toolhead">
</div>

| Component | Configuration |
|---|---|
| Toolhead | Voron Stealthburner |
| Extruder | Clockwork 2 (CW2) |
| Hotend | Trianglelab CHC X-L |
| Nozzle | 0.4 mm , 0.6 mm |
| Part-cooling fan | 5015 radial |
| Heatsink fan | Generic 4010 axial |
| Extruder motor | LDO-36STH20-1004AHG (VRN), Rev B |

---

## Electronics

### Stepper drivers

| Driver | Qty | Function | Motor supply |
|---|---:|---|---|
| BIGTREETECH TMC5160T Plus V1.0 (external) | 2 | A/B | 48 V (PSU 2) |
| TMC2209, Octopus Pro onboard | 4 | Z | 24 V (PSU 1) |
| TMC2209, EBB SB2209 onboard | 1 | Extruder | 24 V (PSU 1) |

### CAN toolhead

| | |
|---|---|
| Board | BIGTREETECH EBB SB2209 CAN |
| Interface | Octopus Pro onboard CAN; no separate U2C adapter |
| Power | 24 V from PSU 1 |

### 48 V driver wiring

- The 48 V supply powers **only** the two TMC5160T Plus modules.
- 48 V is **not** connected to the Octopus Pro motor power input; the onboard TMC2209 drivers are not rated for it.
- The 24 V and 48 V negatives share a **common ground** so step/dir/SPI signals have a common reference.
- The 48 V line is fused and labelled separately from the 24 V wiring.

---

## Power System

```mermaid
flowchart LR
    AC[AC mains] --> PSU1[Mean Well 24 V / 350 W]
    AC --> PSU2[Mean Well 48 V / 100 W]
    AC --> SSR[SSR]
    SSR --> BED[Bed heater<br/>220 V AC, 750 W]
    OCT -->|control signal, PA0| SSR
    PSU1 --> OCT[Octopus Pro V1.1]
    PSU1 --> EBB[EBB SB2209 CAN]
    OCT -->|CAN| EBB
    PSU1 --> Z[Z and extruder<br/>TMC2209 drivers]
    PSU2 --> AB[2 × TMC5160T Plus<br/>A/B drivers]
    PSU1 -. common ground .- PSU2
```

| Supply | Output | Rating | Loads |
|---|---:|---:|---|
| DC PSU 1 | 24 V | 350 W | Octopus Pro, EBB SB2209 CAN, other 24 V loads |
| DC PSU 2 | 48 V | 100 W | TMC5160T Plus A/B drivers only |

The 100 W rating is adequate at the current 0.9–1.0 A A/B `run_current`; re-check the load if current is raised. The AC bed heater is separate from the DC supplies.

---

## Enclosure

| | Current | Planned |
|---|---|---|
| Panels | Plywood, uninsulated (temporary) | Purpose-built insulated panels |
| Window | None | Clear viewing window |
| Lighting | None | Interior LED lighting |
| Heating | None | 24 V DC PTC air heater with Klipper chamber control |
| Sensing | None | Dedicated chamber temperature sensor |
| Airflow | None | Circulation fan |
| Protection | None | Independent over-temperature protection |

> [!CAUTION]
> **Fire hazard: the plywood panels are combustible.** Wood is flammable and is not a fire-rated or heat-rated enclosure material. Keep heat sources (hotend, heated bed, any future chamber heater), mains wiring, and electronics clear of the panels. Never leave the printer running unattended, keep a suitable fire extinguisher and a working smoke detector nearby, and consider a thermal runaway protection check before every long print. Replace the plywood with a fire-resistant, temperature-rated enclosure before adding a chamber heater.

> [!WARNING]
> The temporary plywood enclosure must not be assumed suitable for heated-chamber use. Any chamber heater requires verified material temperature limits, clearances, electrical protection, safe mounting, airflow, and an independent thermal shutdown.

---

## Roadmap

### Installed

- [x] Voron 2.4 R2 350 frame with MGN12 (X) / MGN9 (Y, Z) rails
- [x] LDO A/B, Z, and extruder motors
- [x] Stealthburner, Clockwork 2, Trianglelab CHC X-L
- [x] Octopus Pro V1.1 and EBB SB2209 CAN
- [x] External TMC5160T Plus A/B drivers on 48 V
- [x] Dual Mean Well DC supply system
- [x] MIC-6 bed with 750 W AC heater
- [x] Temporary plywood enclosure

### Planned

- [ ] **Lightweight toolhead conversion:** reduce moving mass for higher speed and acceleration (replacement toolhead to be selected)
- [ ] **Insulated enclosure** with viewing window and lighting
- [ ] **Chamber heater** with dedicated sensor and independent over-temperature protection

### Under investigation

- [ ] **A/B motor liquid cooling:** VzBoT / Mellow NEMA17 water-cooling plate. Needs verification of LDO motor dimensions, mount compatibility, pulley and belt alignment, and pump/radiator/tubing/leak protection. Baseline motor temperatures with current air cooling should be recorded first. Liquid cooling does not raise motor, driver, wiring, or PSU limits.

### Documentation to add

- [ ] Bill of materials
- [ ] Wiring diagrams and connector pinouts
- [ ] Mean Well PSU model numbers and fuse ratings
- [ ] CAN bitrate, termination, and cable details
- [ ] Octopus driver-slot to motor mapping
- [ ] Printer, electronics, and toolhead photos
- [ ] Sanitized Klipper configuration files
- [ ] Input Shaper and Pressure Advance results
- [ ] Tested speeds, accelerations, and temperatures
- [ ] Print-quality examples

---

## Firmware and Software

| Component | Configuration |
|---|---|
| Firmware | Klipper |
| Host OS | Ubuntu on a laptop |
| Web interface | Mainsail |
| Controller | BIGTREETECH Octopus Pro V1.1 (USB to host) |
| Toolhead link | CAN bus |

Configuration files will be published only after removing passwords, API keys, tokens, Wi-Fi credentials, private paths, and other sensitive information.

---

## Repository Structure

```text
Voron-2.4-Custom-Build/
├── README.md
├── config/
│   ├── printer.cfg
│   ├── macros/
│   ├── hardware/
│   ├── fans/
│   └── sensors/
├── hardware/
│   ├── BOM.md
│   ├── modifications.md
│   └── wiring/
├── tuning/
│   ├── input-shaper/
│   ├── pressure-advance/
│   └── extrusion/
├── documentation/
│   ├── installation.md
│   ├── configuration-guide.md
│   └── troubleshooting.md
└── images/
    ├── printer/
    ├── toolhead/
    ├── electronics/
    └── prints/
```

---

## Safety

> [!CAUTION]
> This build includes 220 V AC mains wiring. Follow the manufacturer's wiring instructions, electrical ratings, and your local safety requirements. This repository is documentation, not a substitute for those.

- Provide proper protective earthing for the frame and all AC-powered components.
- Use suitable fuses, circuit protection, strain relief, and insulated terminals.
- Keep AC mains wiring enclosed and separated from low-voltage signal wiring.
- Make sure the heated bed's AC wiring and switching components are correctly rated and protected.
- Fuse and label the 48 V line separately from the 24 V wiring.
- The plywood enclosure panels are combustible. Do not leave the printer unattended, and keep a fire extinguisher and smoke detector nearby.
- Use independent over-temperature protection on any chamber heater.
- Keep wiring clear of belts, pulleys, rails, and other moving parts.
- Inspect any liquid-cooling installation for leaks and protect nearby electronics from coolant.

---

## Credits

Built on the open-source Voron Design project.

- [Voron Design](https://vorondesign.com/)
- [Voron documentation](https://docs.vorondesign.com/)
- [VoronDesign on GitHub](https://github.com/VoronDesign)

---

<div align="center">

**Last updated:** _YYYY-MM-DD_ · **License:** [GPL-3.0](LICENSE)

</div>
