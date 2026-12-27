# EcoMorph: A Scalable Spatial Computing Framework for Adaptive Floating Wetlands

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![CRS](https://img.shields.io/badge/CRS-EPSG%3A32618%20(UTM%2018N)-orange.svg)](https://epsg.io/32618)
[![Datum](https://img.shields.io/badge/Vertical%20Datum-NAVD88-lightgrey.svg)](https://geodesy.noaa.gov/datums/vertical/north-american-vertical-datum-1988.shtml)

> **Interactive Visual Narrative:** [Explore the ArcGIS StoryMap Here](#) *(Link to be updated upon publishing)*

**EcoMorph** is a federal-standard-compliant multi-physics spatial computing framework designed to site and discretize adaptive Floating Treatment Wetlands (FTWs) and bio-attenuation islands without custom field surveys. Prototyped in **Baltimore Inner Harbor (Middle Branch, MD)**, the pipeline relies exclusively on open U.S. federal geospatial datasets (NOAA, USGS, DOE, EPA) and open-source automation—enabling low-cost replication across coastal and estuarine waters nationwide (e.g., Great Lakes, Gulf Coast, Mississippi Delta).

---

## Key Technical Highlights

* **Multi-Source Geospatial Data Engineering (QGIS):** Fused NOAA NCEI CUDEM (1/9th arc-sec) bathymetry with USGS 3DEP topography to correct conventional DEM *hydro-flattening* artifacts, anchored strictly to **EPSG:32618 (WGS 84 / UTM Zone 18N)** and **NAVD88** vertical datum.
* **Automated Python HDF5/XMDF ETL Pipeline:** Bypassed commercial UI export restrictions in SMS 14 Community Edition by developing [`EcoMorph_SMS_Data_Extraction.py`](scripts/EcoMorph_SMS_Data_Extraction.py). Directly parses multi-step `XMDFC` hydrodynamic binary containers (`104 MB`, 72 steps, 51,674 cell centers), resolves Fortran 1-based to Python 0-based indexing, reconstructs true bed elevations via shallow-water physics, and filters dry-cell NoData (`-999`) anomalies.
* **Cross-Media Dynamic Pressure Coupling (Grasshopper / Rhino 8):** Aligned near-water microclimate wind fields (Ladybug + Butterfly / OpenFOAM `simpleFoam` across 4 seasonal equinox/solstice profiles) with steady-state hydrodynamic velocity fields (SMS / SRH-2D), normalizing forces using the $\sim 816\times$ air-to-water density ratio.
* **Site-Specific Modular Discretization:** Translated continuous force distributions into 4 prefabrication-ready archetype families (`Type Core` + `Type I–III`) based on site-specific CDF quantiles ($P_{30}, P_{70}$) and EPA ecological design thresholds.

---

## System Architecture & Data Pipeline

<!-- Upload assets/pipeline_architecture.png before uncommenting:
![EcoMorph Pipeline Architecture](assets/pipeline_architecture.png)
-->

```text
[Federal Open Data]                [Multi-Physics Solvers]            [Automation & Coupling]         [Design Outputs]
USGS 3DEP + NOAA CUDEM  ──QGIS──>  SMS 14 / SRH-2D (.h5)    ──Python──>  Standard 6-Col CSV     ──GH──>  194 Macro Buffers
NOAA Station 8574680               (72 steps, 6h steady)      (h5py)     (X,Y,Z,VEL_X,VEL_Y,MAG)         24 Core Anchors
DOE TMY3 / EPW Weather  ──LBT───>  OpenFOAM (simpleFoam)    ──────────────────────────────────────────>  4 Archetype Families
QuickOSM Buildings                 (4 seasonal wind fields)                                              (Type Core, I, II, III)
```

---

## Methodology Overview

### 1. Global Datum & Hydrological Constraints
| Parameter | Specification / Value | Reference Source |
| :--- | :--- | :--- |
| **Projected CRS** | `EPSG:32618` (WGS 84 / UTM Zone 18N, meters) | Global Metric Alignment |
| **Vertical Datum** | `NAVD88` (meters) | NOAA Vertical Datum |
| **Design Shoreline (MHW)** | `+0.31 m` | NOAA Station 8574680 (Baltimore) |
| **Navigation Redline** | `-6.0 m` (hard exclusion zone for siting) | USACE / Inner Harbor Channel |
| **Upland Safety Line** | `+1.5 m` | Flood Fringe / Stormwater Protection |

**Manning's Roughness ($n$) Classification (`Baltimore_Materials_Final.shp`):**
* Deep Channel (`< -6.0 m`): `0.025`
* Shallow Bed (`-6.0 m` to `-1.2 m`): `0.035`
* Intertidal Bank (`-1.2 m` to `+0.31 m`): `0.065`
* Flood Fringe / Wetland Grass (`+0.31 m` to `+1.5 m`): `0.080`
* Upland Hardscape (`> +1.5 m`): `0.016`

**Building Height Imputation (`Buildings_Clean.shp`):**
$$\text{Bldg\_H} = \begin{cases} \text{height}, & \text{if } \text{height} \text{ exists} \\ \text{building:levels} \times 3.5\,\text{m}, & \text{if only levels exist} \\ 8.0\,\text{m}, & \text{otherwise} \end{cases}$$

### 2. Python HDF5 Extraction & Physics Reconstruction
In SRH-2D's `Baltimore_Mid_Run_XMDFC.h5`, velocity fields are stored at cell centers `(72, 51674, 2)` while `NodeLocs` in the mesh file omits true bed elevation in the 3rd column. [`scripts/EcoMorph_SMS_Data_Extraction.py`](scripts/EcoMorph_SMS_Data_Extraction.py) resolves both issues:

1. **1-Based to 0-Based Topology Mapping:** Converts Fortran node IDs (`1..26949`) to Python indices (`0..26948`) to compute exact cell centroids `(X, Y)`.
2. **Shallow-Water Bed Reconstruction:**
   $$Z_{\text{bed}} = \text{Water\_Elev\_m} - \text{Water\_Depth\_m}$$
3. **Anomaly Cleaning:** Strips dry/inactive cells flagged with `-999` and outputs a clean 6-column CSV (`X, Y, Z, VEL_X, VEL_Y, MAG`).

### 3. Multi-Physics Coupling & Siting Matrix
Because water density ($\rho_{\text{water}} \approx 1000\,\text{kg/m}^3$) is roughly **816×** greater than air density ($\rho_{\text{air}} \approx 1.225\,\text{kg/m}^3$), dynamic pressure ($P = \frac{1}{2}\rho V^2$) is used to normalize wind and hydrodynamic vectors into a unified physical unit:

$$\vec{F}_{\text{wind}} = 0.6125 \cdot |\vec{V}_{\text{wind}}|\,\vec{V}_{\text{wind}} \qquad \vec{F}_{\text{water}} = 500.0 \cdot |\vec{V}_{\text{water}}|\,\vec{V}_{\text{water}}$$

Each probe point is evaluated across 4 seasonal regimes (Vernal Equinox, Summer Solstice, Autumnal Equinox, Winter Solstice) using a deterministic stability rule:
$$|\vec{F}_{\text{net}}| \le P_{25} \quad \mathbf{AND} \quad \theta \ge 120^\circ \ (\text{opposing vector cancellation } \ge 50\%)$$

* **Macro Energy-Dissipation Network (`Score ≥ 2`):** **194 nodes**, linked via a Delaunay lattice (`35–50 m` edges) serving as seasonal dynamic buffers.
* **Core High-Stability Anchors (`Score ≥ 3`):** **24 nodes**, positioned in sheltered eddy zones as permanent gravity-anchored bio-sanctuaries.

### 4. Modular Discretization (Type Core & Types I–III)
Non-core perimeter nodes (170 points) are sorted by composite dynamic pressure $|\vec{F}_{\text{net, rep}}|$ and discretized at $P_{30}$ and $P_{70}$ thresholds to enable industrialized prefabrication:
* **Type Core (24 units):** Permanent mooring hub with avian perches & water quality sensors.
* **Type I (51 units, $\le P_{30}$):** `1.3:1` aspect ratio — maximized solar exposure & quiescent sedimentation.
* **Type II (68 units, $P_{30}\text{–}P_{70}$):** `2.0:1` standard teardrop (NACA 0024 profile) — primary prototype with $S = 0.16\,\text{m}$ hexagonal bio-retention matrix (`277 mm` clear width, compliant with EPA 625/1-88/022).
* **Type III (51 units, $> P_{70}$):** `2.8:1` slender hydrofoil — minimizes drag & vortex-induced vibration (VIV).

---

## Quick Start (Python ETL)

```bash
git clone https://github.com/SB-work-0802/EcoMorph-Spatial-Framework.git
cd EcoMorph-Spatial-Framework
pip install -r requirements.txt
python scripts/EcoMorph_SMS_Data_Extraction.py
```

*Note: Raw `XMDFC.h5` solver outputs (~104 MB) are excluded from version control; a 100-row sanitized output schema is provided in [`data_samples/sample_velocity_6h.csv`](data_samples/sample_velocity_6h.csv).*

---

## Limitations & Future Work
* **Decoupled Steady-State Assumption:** Current simulations couple 2D steady-state tidal hydrodynamics with seasonal steady-state microclimate winds; future iterations can incorporate transient storm-surge coupling and 3D stratification.
* **Real-Time Sensing Loop:** The modular platform is designed to host edge water-quality sensors (DO, turbidity) and avian vision pipelines, enabling future integration with real-time geospatial dashboards (e.g., ArcGIS Velocity / cloud-native GIS).

---

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.