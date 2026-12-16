# Mariphony

**Open-source, physics-informed marine bioacoustics, ocean sound digital twin, conservation policy, and open hardware ecosystem.**

Mariphony unifies the full scientific pipeline of underwater acoustics—from open-source 4-channel hydrophone + 3-axis vector-sensor hardware and SI-unit seawater physics, to cloud-native Zarr/STAC archives with defense acoustic sanitization, physics-augmented AI, 20-year PCoD digital twins, multi-taxa regulatory rulebooks, and a unified minimalist scientific cockpit.

---

## Ecosystem Architecture

```mermaid
flowchart TB
    SPEC["mariphony-spec<br/>Universal Ocean Sound EOV · Ontology · CLI"]
    HW["mariphony-hw<br/>Parametric CAD · JFET AFE · C11 Firmware · HIL"]
    PHY["mariphony-physics (:8000)<br/>Mackenzie · Francois–Garrison · Particle Motion · Tank Modes"]
    VLT["mariphony-vault (:8001)<br/>Zarr/STAC Archive · Defense Scrubber · Mystery Atlas"]
    AI["mariphony-ai (:8002)<br/>PCEN SSL Foundation · 3-Stem Separator · Density · ONNX"]
    TWN["mariphony-twin (:8003)<br/>Non-AIS Dark Fleet · Emerging Noise · PCoD · Food Web"]
    PLC["mariphony-policy (:8004)<br/>Rulebook 2026.1 · Whale-Safe Routing · EIA · Reef Restoration"]
    STD["mariphony-studio (:5173)<br/>Unified 5-Workspace Scientific Cockpit & Docker Orchestrator"]

    SPEC --> HW & PHY & VLT & AI & TWN & PLC
    HW --> VLT
    PHY --> VLT & AI & TWN & PLC
    VLT --> AI
    PHY & VLT & AI & TWN & PLC <--> STD
```

---

## Visual Gallery

### Unified Scientific Cockpit (`mariphony-studio`)

| 3D Lab Tank Standing-Wave Calibrator (`:8000`) | 60fps Cloud-Native Sound Vault (`:8001`) |
| :---: | :---: |
| ![3D Tank Calibrator](https://raw.githubusercontent.com/Mariphony/mariphony-studio/main/docs/assets/physics-tank-3d.png) | ![Sound Vault Spectrogram](https://raw.githubusercontent.com/Mariphony/mariphony-studio/main/docs/assets/vault-spectrogram-atlas.png) |

| AI Workbench: Posterior, Indices & 3-Stem Mixer (`:8002`) | Ocean Twin: Dark Fleet & 20-Year PCoD (`:8003`) |
| :---: | :---: |
| ![AI Workbench](https://raw.githubusercontent.com/Mariphony/mariphony-studio/main/docs/assets/ai-workbench.png) | ![Ocean Twin](https://raw.githubusercontent.com/Mariphony/mariphony-studio/main/docs/assets/twin-ocean-map.png) |

| Policy & Routing: Multi-Taxa Matrix, Corridor & EIA (`:8004`) | Open Hardware: 4-Channel Node & 50-Byte Packet (`mariphony-hw`) |
| :---: | :---: |
| ![Policy & Routing](https://raw.githubusercontent.com/Mariphony/mariphony-studio/main/docs/assets/policy-routing.png) | ![Hardware Node Architecture](https://raw.githubusercontent.com/Mariphony/mariphony-hw/main/docs/assets/hardware_node_architecture.png) |

---

## The 8-Repository Ecosystem

| Repository | Focus | Port / Target | Release |
| :--- | :--- | :--- | :--- |
| [**mariphony-spec**](https://github.com/Mariphony/mariphony-spec) | Universal Ocean Sound EOV schemas, `BIO/GEO/ANT` ontology, validation CLI | Python SDK / CLI | `v0.1.1` |
| [**mariphony-physics**](https://github.com/Mariphony/mariphony-physics) | pH-aware seawater absorption, `kr < 1` particle motion, 3D tank calibrator | FastAPI `:8000` | `v0.1.1` |
| [**mariphony-vault**](https://github.com/Mariphony/mariphony-vault) | Zarr/STAC spectrogram pyramids, `DEFENSE_SANITIZED` scrubber, mystery atlas | FastAPI `:8001` | `v0.1.1` |
| [**mariphony-ai**](https://github.com/Mariphony/mariphony-ai) | Physics-augmented SSL foundation model, 3-stem separator, density, INT8 ONNX | FastAPI `:8002` | `v0.1.1` |
| [**mariphony-twin**](https://github.com/Mariphony/mariphony-twin) | Non-AIS dark-fleet noise gap, deep-sea mining/wind footprints, PCoD, food web | FastAPI `:8003` | `v0.1.1` |
| [**mariphony-policy**](https://github.com/Mariphony/mariphony-policy) | Multi-taxa Rulebook `2026.1`, whale-safe slowdown corridors, EIA, reef restoration | FastAPI `:8004` | `v0.1.1` |
| [**mariphony-hw**](https://github.com/Mariphony/mariphony-hw) | Parametric OpenSCAD vessels, `<$250` 4-ch AFE/BOM, C11 firmware, HIL tools | Open Hardware / C11 | `v0.1.1` |
| [**mariphony-studio**](https://github.com/Mariphony/mariphony-studio) | Unified 5-workspace scientific cockpit (React 19, Three.js, MapLibre, Deck.gl) | Web `:5173` / Docker | `v0.1.1` |

---

## Quickstart (`v0.1.1`)

```bash
# Clone the studio orchestrator alongside the sibling service repositories
git clone https://github.com/Mariphony/mariphony-studio.git
cd mariphony-studio
docker compose up --build
```

---

## Core Scientific Foundation

- **Ocean Sound EOV & Soundscapes:** Tyack et al. (2023), *Ocean Sound Essential Ocean Variable Implementation Plan*, IQOE/SCOR/POGO (https://doi.org/10.5281/zenodo.10067187); Duarte et al. (2021), *Science*, 371(6529), eaba4658 (https://doi.org/10.1126/science.aba4658).
- **Seawater Physics & Acidification:** Mackenzie (1981), *JASA*, 70(3), 807–812 (https://doi.org/10.1121/1.386920); Francois & Garrison (1982), *JASA*, 72(3), 896–907 (https://doi.org/10.1121/1.388170) & 72(6), 1879–1890 (https://doi.org/10.1121/1.388673); Hester et al. (2008), *GRL*, 35(19), L19601 (https://doi.org/10.1029/2008GL034913).
- **Particle Motion & Tank Calibration:** Nedelec et al. (2016), *Methods Ecol. Evol.*, 7(7), 836–842 (https://doi.org/10.1111/2041-210X.12544); Popper & Hawkins (2018), *JASA*, 143(1), 470–488 (https://doi.org/10.1121/1.5021594); Rogers et al. (2016), *Effects of Noise on Aquatic Life II*, Springer (https://doi.org/10.1007/978-1-4939-2981-8_115).
- **Archives, AI, Density & Meteorology:** Parsons et al. (2022), *Front. Ecol. Evol.*, 10, 810156 (https://doi.org/10.3389/fevo.2022.810156); Lostanlen et al. (2019), *IEEE SPL*, 26(1), 39–43 (https://doi.org/10.1109/LSP.2018.2878620); Marques et al. (2013), *Biol. Rev.*, 88(2), 287–309 (https://doi.org/10.1111/brv.12001); Wenz (1962), *JASA*, 34(12), 1936–1956 (https://doi.org/10.1121/1.1909155); Nystuen (1986), *JASA*, 79(4), 972–982 (https://doi.org/10.1121/1.393695).
- **Digital Twin, Policy & Restoration:** Williams et al. (2022), *Science*, 377(6602), 157–158 (https://doi.org/10.1126/science.abo2804); Pirotta et al. (2018), *Ecol. Evol.*, 8(19), 9934–9946 (https://doi.org/10.1002/ece3.4458); Southall et al. (2019), *Aquatic Mammals*, 45(2), 125–232 (https://doi.org/10.1578/AM.45.2.2019.125); MacGillivray et al. (2019), *JASA*, 146(1), 340–351 (https://doi.org/10.1121/1.5116140); Gordon et al. (2019), *Nature Communications*, 10(1), 5414 (https://doi.org/10.1038/s41467-019-13186-2).

## License

Software across Mariphony is licensed under **Apache-2.0**; open hardware designs in `mariphony-hw` (`cad/`, `electronics/`) are licensed under **CERN-OHL-S v2**.
