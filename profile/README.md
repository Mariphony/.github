![Mariphony — Open-Source Full-Stack Marine Bioacoustics & Ocean Sound Research Platform](./assets/hero-banner.svg)

<p align="center">
  <img src="https://img.shields.io/badge/release-v0.2.0-0F0F12?style=flat-square&labelColor=09090B&color=38BDF8" alt="v0.2.0" />
  <img src="https://img.shields.io/badge/standard-ISO%2018405%20%2F%20HMD-0F0F12?style=flat-square&labelColor=09090B&color=38BDF8" alt="ISO 18405 / HMD" />
  <img src="https://img.shields.io/badge/weighting-NMFS%202024%20v3.0-0F0F12?style=flat-square&labelColor=09090B&color=F59E0B" alt="NMFS 2024 v3.0" />
  <img src="https://img.shields.io/badge/license-Apache--2.0%20%2F%20CERN--OHL--S-0F0F12?style=flat-square&labelColor=09090B&color=A1A1AA" alt="Apache-2.0 / CERN-OHL-S" />
  <img src="https://img.shields.io/badge/ecosystem-8%20Repositories-0F0F12?style=flat-square&labelColor=09090B&color=10B981" alt="8 Repositories" />
</p>

> **Read the Full Scientific Whitepaper, Mathematical Derivations & Architecture Decision Records (ADRs):** [**`https://mariphony.github.io`**](https://mariphony.github.io)

**Mariphony** is an open-source, research-grade marine bioacoustics and ocean sound engineering ecosystem spanning `< $250` 4-channel vector-sensor hardware, ISO 18405 / Hybrid Millidecade Spectra (HMD) standards, 2D Gaussian-beam & Pekeris propagation solvers, calibrated uncertainty AI, Sobol-analyzed PCoD digital twins, and NOAA/NMFS (2024) v3.0 regulatory policy tools. Every equation, schema, firmware packet, and UI readout is unit-tested in CI with zero placeholder stubs.

---

![Mariphony v0.2.0 8-Repository Ecosystem Architecture](./assets/ecosystem-architecture.svg)

---

## Live Cockpit Showcase (`mariphony-studio` + 5 Live FastAPI Services)

| Physics Engine (`:8000`) | Sound Vault (`:8001`) & AI Workbench (`:8002`) |
| :---: | :---: |
| [![3D Tank Calibrator and 2D Gaussian Beam Ray Tracer](./assets/demo-tank-and-raytrace.gif)](https://github.com/Mariphony/mariphony-physics) | [![Sound Vault HMD and AI Workbench Calibrated OOD](./assets/demo-vault-and-ai.gif)](https://github.com/Mariphony/mariphony-ai) |
| 3D laboratory tank standing-wave calibrator, near-field `kr < 1` particle motion, pH-aware Francois–Garrison absorption, and 2D Gaussian-beam ray tracing (*Jensen et al., 2011*). | Cloud-native Zarr/HMD spectra, 5 public ocean archive connectors, Temperature-Scaled + MC-Dropout `is_ood_mystery` inference, and 3-stem SI-SDR separation. |

| Ocean Twin (`:8003`) & Policy (`:8004`) | Open Hardware (`mariphony-hw`) |
| :---: | :---: |
| [![Ocean Twin MapLibre, Sobol Sensitivity, and NMFS 2024 Policy](./assets/demo-twin-and-policy.gif)](https://github.com/Mariphony/mariphony-twin) | [![Mariphony 50-Byte Binary Telemetry Packet and Open Hardware](./assets/telemetry-packet-50b.svg)](https://github.com/Mariphony/mariphony-hw) |
| Non-AIS dark-fleet mapping, ray-traced noise footprints, PCoD Sobol sensitivity (`S_i` / `S_Ti`), NMFS (2024) v3.0 & Southall (2019) weighted `SEL_24h`, and whale-safe slowdowns. | KiCad 8 schematic & PCB (`<$250` 4-ch hydrophone + 3-axis MEMS vector sensor), OpenSCAD pressure vessels, C11 DMA HAL + 50-byte CRC-16 packet, and JCGM 100:2008 GUM calibration. |

---

## The 8-Repository Ecosystem (`v0.2.0`)

| Repository | Marine Bioacoustics Gap Solved | Interface / Port | Core v0.2.0 Capabilities | Zenodo Concept DOI |
| :--- | :--- | :--- | :--- | :--- |
| [**`mariphony-spec`**](https://github.com/Mariphony/mariphony-spec) | Fragmented schemas & inconsistent units | Python / CLI | ISO 18405:2017 units, HMD SoundCoop schema, Ocean Sound EOV, 100% branch coverage | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317141.svg)](https://doi.org/10.5281/zenodo.25317141) |
| [**`mariphony-physics`**](https://github.com/Mariphony/mariphony-physics) | Tank artifacts, particle motion, 2D rays & 3D localization | FastAPI `:8000` | 2D Gaussian Beam Ray Tracer, Pekeris modes, Vector-Sensor 3D DOA, GCC-PHAT & 3D TDOA (GDOP) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317145.svg)](https://doi.org/10.5281/zenodo.25317145) |
| [**`mariphony-vault`**](https://github.com/Mariphony/mariphony-vault) | Offline WAV silos & defense data sanitization | FastAPI `:8001` / CLI | HMD converter (Zarr/CSV), 5 public connectors (NOAA/MBARI/ReefSet/Watkins/ShipsEar), `DEFENSE_SANITIZED` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317149.svg)](https://doi.org/10.5281/zenodo.25317149) |
| [**`mariphony-ai`**](https://github.com/Mariphony/mariphony-ai) | Overconfident logits & domain-shifted ML | FastAPI `:8002` / CLI | Temperature Scaling + MC-Dropout `is_ood_mystery`, SI-SDR / ECE benchmarks, `safetensors`, INT8 ONNX | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317151.svg)](https://doi.org/10.5281/zenodo.25317151) |
| [**`mariphony-twin`**](https://github.com/Mariphony/mariphony-twin) | AIS-only noise maps & unquantified PCoD risk | FastAPI `:8003` | AIS CSV/GeoJSON ingest, ray-traced footprints, PCoD Sobol `S_i`/`S_Ti`, 4-tier food-web cascade | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317157.svg)](https://doi.org/10.5281/zenodo.25317157) |
| [**`mariphony-policy`**](https://github.com/Mariphony/mariphony-policy) | Pressure-only legacy marine noise regulation | FastAPI `:8004` | NMFS (2024) v3.0 & Southall (2019) `W_aud(f)`, localization-to-corridor slowdowns (`2σ` padded), EIA, BACI reefs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317159.svg)](https://doi.org/10.5281/zenodo.25317159) |
| [**`mariphony-hw`**](https://github.com/Mariphony/mariphony-hw) | High-cost recorders lacking vector sensing | KiCad 8 / C11 / CAD | `< $250` 4-ch KiCad PCB, C11 active-intensity bearing + DMA HAL, 50B LoRa/Iridium packet, GUM `k=2` uncertainty | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317161.svg)](https://doi.org/10.5281/zenodo.25317161) |
| [**`mariphony-studio`**](https://github.com/Mariphony/mariphony-studio) | Disconnected scripts & ad-hoc plotting | React `:5173` / Docker | Unified `#09090B` instrument cockpit (Three.js, MapLibre, ECharts, DOA/TDOA view) orchestrating all 5 APIs | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25317163.svg)](https://doi.org/10.5281/zenodo.25317163) |

---

## 3-Command Quickstart

```bash
# Clone the ecosystem into a common parent directory
git clone https://github.com/Mariphony/mariphony-studio.git && cd mariphony-studio

# Launch all 5 FastAPI backends (:8000-:8004) + unified React cockpit (:5173)
docker compose up --build

# Open the scientific cockpit at http://127.0.0.1:5173
```

---

## Core Scientific Foundation

- **ISO 18405:2017.** *Underwater acoustics — Terminology*. International Organization for Standardization.
- **Tyack, P., et al. (2023).** *Ocean Sound Essential Ocean Variable Implementation Plan*. IQOE / SCOR / POGO, Zenodo. https://doi.org/10.5281/zenodo.10067187
- **Duarte, C. M., et al. (2021).** The soundscape of the Anthropocene ocean. *Science*, 371(6529), eaba4658. https://doi.org/10.1126/science.aba4658
- **Jensen, F. B., Kuperman, W. A., Porter, M. B., & Schmidt, H. (2011).** *Computational Ocean Acoustics* (2nd ed.). Springer. https://doi.org/10.1007/978-1-4419-8678-8
- **Southall, B. L., et al. (2019).** Marine Mammal Noise Exposure Criteria: Updated Scientific Recommendations for Residual Hearing Effects. *Aquatic Mammals*, 45(2), 125–232. https://doi.org/10.1578/AM.45.2.2019.125
- **NOAA / NMFS (2024).** *Update to: Technical Guidance for Assessing the Effects of Anthropogenic Sound on Marine Mammal Hearing (Version 3.0)*. NOAA Technical Memorandum NMFS-OPR-71.
