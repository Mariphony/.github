<p align="center">
  <img src="assets/hero-banner.svg" alt="Mariphony — Open-Source Full-Stack Marine Bioacoustics & Ocean Sound Ecosystem" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-v0.1.1-0F0F12?style=flat-square&labelColor=09090B&color=38BDF8" alt="Release v0.1.1" />
  <img src="https://img.shields.io/badge/license-Apache--2.0%20%2F%20CERN--OHL--S%20v2-0F0F12?style=flat-square&labelColor=09090B&color=A1A1AA" alt="License" />
  <img src="https://img.shields.io/badge/standard-Ocean%20Sound%20EOV-0F0F12?style=flat-square&labelColor=09090B&color=38BDF8" alt="Ocean Sound EOV" />
  <img src="https://img.shields.io/badge/ecosystem-8%20Repositories-0F0F12?style=flat-square&labelColor=09090B&color=F59E0B" alt="8 Repositories" />
  <img src="https://img.shields.io/badge/CI-300%2B%20Tests%20Passing-0F0F12?style=flat-square&labelColor=09090B&color=10B981" alt="300+ Tests Passing" />
</p>

<p align="center">
  <strong>Mariphony</strong> is an open-source, SI-unit marine bioacoustics and ocean-sound engineering ecosystem built for reproducible research, real-time monitoring, and conservation policy. Across eight tightly typed repositories, it closes the critical gaps holding back underwater acoustics—from small-tank standing-wave artifacts, near-field particle motion (<code>kr &lt; 1</code>), and ocean-acidification absorption shifts, to defense-sanitized Zarr/STAC archives, physics-informed AI, non-AIS dark-fleet digital twins, 20-year PCoD population dynamics, multi-taxa regulatory routing, and sub-$250 4-channel vector-sensor hardware. Every model, API, firmware test, and visualization shares one verified scientific contract (<code>mariphony-spec</code>) and one live dark-mode cockpit (<code>mariphony-studio</code>).
</p>

---

## System Architecture

<p align="center">
  <img src="assets/ecosystem-architecture.svg" alt="Mariphony Ecosystem Architecture" width="100%" />
</p>

---

## Live Cockpit Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Mariphony/mariphony-physics">
        <img src="assets/demo-tank-3d.gif" alt="3D Tank Calibrator, Particle Motion & Acidification Demo" width="100%" />
      </a>
      <br />
      <strong>Physics Workbench (<code>:8000</code>)</strong> — Live 3D Three.js standing-wave cavity calibration, <code>kr &lt; 1</code> near-field particle motion, and pH 8.1 → 7.7 seawater absorption.
      <br />
      <a href="https://github.com/Mariphony/mariphony-physics"><code>mariphony-physics</code> →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Mariphony/mariphony-vault">
        <img src="assets/demo-vault-ai.gif" alt="Sound Vault Spectrogram, Defense Sanitizer & AI Workbench Demo" width="100%" />
      </a>
      <br />
      <strong>Sound Vault (<code>:8001</code>) &amp; AI Workbench (<code>:8002</code>)</strong> — 60fps tiled spectrogram, <code>DEFENSE_SANITIZED</code> tonal scrubber, Gamma–Poisson density posterior, and 3-stem separation.
      <br />
      <a href="https://github.com/Mariphony/mariphony-vault"><code>mariphony-vault</code> →</a> &nbsp;·&nbsp; <a href="https://github.com/Mariphony/mariphony-ai"><code>mariphony-ai</code> →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Mariphony/mariphony-twin">
        <img src="assets/demo-twin-policy.gif" alt="Ocean Twin MapLibre & Policy Slowdown Corridor Demo" width="100%" />
      </a>
      <br />
      <strong>Ocean Twin (<code>:8003</code>) &amp; Policy &amp; Routing (<code>:8004</code>)</strong> — Non-AIS dark-fleet maps, emerging mining footprints, 4-tier food-web cascades, Rulebook <code>2026.1</code>, and whale-safe corridors.
      <br />
      <a href="https://github.com/Mariphony/mariphony-twin"><code>mariphony-twin</code> →</a> &nbsp;·&nbsp; <a href="https://github.com/Mariphony/mariphony-policy"><code>mariphony-policy</code> →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Mariphony/mariphony-hw">
        <img src="assets/telemetry-packet-50b.svg" alt="50-Byte Binary Satellite/LoRa Telemetry Packet Layout" width="100%" />
        <img src="https://raw.githubusercontent.com/Mariphony/mariphony-hw/main/docs/assets/hardware_node_architecture.png" alt="4-Channel Vector Sensor Node Hardware Architecture" width="100%" />
      </a>
      <br />
      <strong>Open Hardware (<code>&lt;$250</code> BOM)</strong> — Piezo hydrophone + 3-axis MEMS vector sensor, OpenSCAD pressure vessels, C11 INT8 edge firmware, and byte-exact 50-byte CRC-16 telemetry.
      <br />
      <a href="https://github.com/Mariphony/mariphony-hw"><code>mariphony-hw</code> →</a>
    </td>
  </tr>
</table>

---

## Ecosystem Navigation

| Repository | Gap Solved | Port / Interface | Key Physics & Tech | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| [**mariphony-spec**](https://github.com/Mariphony/mariphony-spec) | Fragmented, uncalibrated pressure-only formats | Python SDK / CLI | Pydantic v2, Ocean Sound EOV, `BIO/GEO/ANT`, `BIO.MYSTERY.*` | [README](https://github.com/Mariphony/mariphony-spec#readme) |
| [**mariphony-physics**](https://github.com/Mariphony/mariphony-physics) | Tank standing waves, `kr < 1` motion & pH transparency | FastAPI `:8000` | Mackenzie 1981, Francois–Garrison 1982, Three.js cavity modes | [README](https://github.com/Mariphony/mariphony-physics#readme) |
| [**mariphony-vault**](https://github.com/Mariphony/mariphony-vault) | Offline monolithic WAVs & defense tonal sensitivity | FastAPI `:8001` | Zarr/STAC pyramids, zero-phase IIR notch scrubber, SQLAlchemy | [README](https://github.com/Mariphony/mariphony-vault#readme) |
| [**mariphony-ai**](https://github.com/Mariphony/mariphony-ai) | Domain-fragile bioacoustic ML & biased indices | FastAPI `:8002` | PCEN SSL autoencoder, 3-stem separator, Wenz/Nystuen, INT8 ONNX | [README](https://github.com/Mariphony/mariphony-ai#readme) |
| [**mariphony-twin**](https://github.com/Mariphony/mariphony-twin) | Unmapped dark fleets & single-stressor blind spots | FastAPI `:8003` | Non-AIS noise gaps, deep-sea mining, 20-yr PCoD, Lotka–Volterra | [README](https://github.com/Mariphony/mariphony-twin#readme) |
| [**mariphony-policy**](https://github.com/Mariphony/mariphony-policy) | Pressure-only mammal rules & manual EIA drafting | FastAPI `:8004` | Rulebook `2026.1` (8 taxa), Ross/MacGillivray routing, Jinja2 EIA | [README](https://github.com/Mariphony/mariphony-policy#readme) |
| [**mariphony-hw**](https://github.com/Mariphony/mariphony-hw) | High-cost recorders lacking vector sensing & edge alerts | Open Hardware / C11 | OpenSCAD vessels, SPICE JFET AFE, C11 `ctest`, 50B LoRa/Iridium | [README](https://github.com/Mariphony/mariphony-hw#readme) |
| [**mariphony-studio**](https://github.com/Mariphony/mariphony-studio) | Disconnected scripts, GIS tools, and static plots | Web `:5173` / Docker | React 19, Three.js, MapLibre GL, Deck.gl, ECharts 6, Web Audio | [README](https://github.com/Mariphony/mariphony-studio#readme) |

---

## 3-Command Quickstart

```bash
git clone https://github.com/Mariphony/mariphony-studio.git
cd mariphony-studio
docker compose up --build
```

---

## Core Scientific Foundation

- **Tyack et al. (2023)** — *Ocean Sound Essential Ocean Variable Implementation Plan*, IQOE / SCOR / POGO, Zenodo. https://doi.org/10.5281/zenodo.10067187
- **Duarte et al. (2021)** — The soundscape of the Anthropocene ocean. *Science*, 371(6529), eaba4658. https://doi.org/10.1126/science.aba4658
- **Nedelec et al. (2016)** — Particle motion: the missing link in underwater acoustic ecology. *Methods in Ecology and Evolution*, 7(7), 836–842. https://doi.org/10.1111/2041-210X.12544
- **Hester et al. (2008)** — Unanticipated consequences of ocean acidification: A noisier ocean at lower pH. *Geophysical Research Letters*, 35(19), L19601. https://doi.org/10.1029/2008GL034913
- **Williams et al. (2022)** — Noise from deep-sea mining may span vast ocean areas. *Science*, 377(6602), 157–158. https://doi.org/10.1126/science.abo2804
