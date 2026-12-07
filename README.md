<p align="center">
  <img alt="Rub' al Khali Sabkha Atlas — MAS" src="https://raw.githubusercontent.com/MASVibes/MASVibes/main/assets/repo-header-sabkha.png" width="100%" />
</p>

# Rub' al Khali — Sabkha Floor & Steep Slope Interactive Atlas

An interactive, zero-server web atlas covering **109,483 km²** of the Rub' al Khali (Empty Quarter), providing live terrain telemetry on mouse hover across three switchable geospatial layers:

1. **Sabkha Floor v2 Elevation (`m` MSL, EGM2008)** — Adaptive Gaussian interdune floor model (`< 1.8°` flat salt-pan baseline, `58–212 m` MSL).
2. **Steep Slope Heat Map (`°`)** — `4×` block-max gradient derived from `30 m` Copernicus GLO-30 (`Green <3°` flat sabkha → `Yellow 3°–10°` → `Orange 10°–20°` → `Red ≥20°` steep slipfaces).
3. **Sabkha Exposure Probability (`0–100%`)** — Isolates exposed flat interdune corridors from continuous dune fields.

## Methodology & Empirical Calibration

* **Multi-Sensor Satellite Stack:**
  * **Copernicus GLO-30 (`30 m`):** Regional surface DEM, height-above-sabkha (`HAS`), and steep-slope extraction.
  * **ALOS AW3D30 (`5 m` stereo base):** Optical stereo cross-check free of radar dry-sand penetration.
  * **NASA ICESat-2 (`ATL06-SR`):** Spaceborne photon-counting LiDAR validation (`~0.14 m` flat-surface precision).
* **Decade of Personal Field Calibration:**
  * Empirically calibrated and validated against **over a decade of personal recorded expedition GPS data (`2010–2026`)**, comprising **1,026 deduplicated tracks (`38,898 km`)** and **135,450 flat interdune field GPS points**, achieving a verified **0.739 m MAE** on Sabkha Floor v2.

## Live Map (GitHub Pages)

* **Launch Live Atlas:** [https://masvibes.github.io/rub-al-khali-sabkha-atlas/](https://masvibes.github.io/rub-al-khali-sabkha-atlas/)

`index.html` is completely self-contained (`7.25 MB`, zero external data dependencies).

---
**© 2026 Mukarram Ahmed Sultan (MAS). All Rights Reserved.**
