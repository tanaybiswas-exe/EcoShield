<div align="center">

# 🌍 EcoShield.AI
### Planetary Microclimate & Urban Heat Island (UHI) Observatory

[![Track](https://img.shields.io/badge/Hackathon_Track-AI_for_Sustainability_%26_Equitable_Futures-10b981?style=for-the-badge)](https://devpost.com/)
[![NASA Data](https://img.shields.io/badge/Telemetry-NASA_ECOSTRESS_%7C_Landsat--9-0284c7?style=for-the-badge&logo=nasa&logoColor=white)](https://ecostress.jpl.nasa.gov/)
[![Weather API](https://img.shields.io/badge/NWP_Grid-Open--Meteo_%7C_OpenAQ_v3-38bdf8?style=for-the-badge)](https://open-meteo.com/)
[![Localization](https://img.shields.io/badge/Bilingual-English_%7C_%E0%A6%AC%E0%A6%BE%E0%A6%82%E0%A6%B2%E0%A6%BE-f59e0b?style=for-the-badge)](#inclusive-accessibility--emergency-dispatch)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=for-the-badge)](LICENSE)

**Bridging spaceborne Earth observation with ground-level climate equity—turning complex orbital radiometry into real-time occupational heat protection and urban cooling policy simulation.**

[Live Observatory Demo](#quick-start--deployment) • [Core Capabilities](#core-capabilities) • [Scientific Methodology](#scientific--mathematical-methodology) • [System Architecture](#system-architecture)

</div>

---

## 📖 Overview & Problem Statement

Extreme heatwaves and **Urban Heat Island (UHI)** anomalies disproportionately endanger frontline outdoor workers, agricultural laborers, and low-income urban neighborhoods—particularly across rapidly urbanizing regions in the Global South. While spaceborne radiometers aboard the International Space Station (**NASA ECOSTRESS**) and **Landsat-9 TIRS-2** capture high-resolution thermal data from orbit, that intelligence remains trapped inside complex scientific portals (`HDF5`, `GeoTIFF`) inaccessible to municipal planners and everyday citizens.

**EcoShield.AI** eliminates this barrier. Built as a zero-cost, zero-latency **Planetary WebGIS Observatory**, it fuses real-time meteorological grids, orbital thermal indices, occupational physiological triage (**ISO 7243**), and interactive urban cooling policy simulators into a unified mission-control interface—available in both **English and Bangla (বাংলা)**.

---

## 🚀 Core Capabilities

### 1. Global Click-to-Inspect WebGIS Observatory
* **Unrestricted Planetary Roaming:** Click **any coordinate on Earth** to immediately retrieve localized atmospheric telemetry, Land Surface Temperature ($\text{LST}$), relative humidity, wind vector dampening, and Direct Normal Irradiance ($\text{W/m}^2$).
* **Calibrated WMO & Thermal Layers:** Toggle between high-resolution **ArcGIS World Imagery**, **NASA ECOSTRESS Thermal Gradients**, **WMO Global Observatory Nodes**, **Ecological Sanctuaries & Oases**, and live **ISS/ECOSTRESS Orbital Swath** tracking.
* **24-Hour Diurnal Modeling:** Interactive **Chart.js** visualizations plotting hourly UHI thermal anomalies ($\Delta T$) against solar irradiance flux.

### 2. Landsat-9 Spectral Decomposition & Microclimate Downscaling
* Real-time estimation of **Normalized Difference Built-Up Index ($\text{NDBI}$)** (concrete/asphalt thermal inertia) and **Normalized Difference Vegetation Index ($\text{NDVI}$)** (canopy biomass cooling fraction) to diagnose *why* a specific neighborhood is overheating.

### 3. Urban Climate Resilience Simulator (Policy Engine)
* Empowers city planners and policymakers to test "What-If" cooling interventions before spending municipal budgets:
  * **Canopy Cover Augmentation ($+\text{NDVI}$):** Simulate urban afforestation and green corridor expansion.
  * **High-Albedo Cool Roof Retrofits ($+\text{SRI}$):** Simulate reflective building surface upgrades.
  * **Real-Time $\Delta T$ Projection:** Instantly computes exact Celsius surface temperature reductions and nighttime thermal retention relief.

### 4. ISO 7243 Occupational Heat Strain & SEDAC Vulnerability Triage
* Evaluates physiological heat-stroke risk percentage in real time based on worker physical exertion profile, sustained solar exposure duration, **NOAA Steadman Heat Index**, and **SEDAC** population density vulnerability multipliers.

### 5. Inclusive Accessibility & Planetary Emergency SOS Dispatch
* **Full Bilingual Localization ($\text{EN} \leftrightarrow \text{বাংলা}$):** One-click translation across all telemetry metrics, risk advisories, and safety protocols.
* **Web Speech Voice Advisories & Web Audio Sonification:** Spoken local-language heat warnings plus frequency-modulated thermal audio sonification for visually impaired users.
* **Microclimate Shaded Corridor Routing:** High-$\text{NDVI}$ vegetative pathfinding guiding pedestrians and outdoor workers along cooler, tree-shaded urban routes.
* **One-Tap Emergency Heat SOS & CAP Broadcasts:** Directs users to the nearest designated cooling oasis with proximity distance, one-tap emergency dialing, native **Common Alerting Protocol (CAP)** SMS/Telegram alert generation, and printable **A4 Municipal Policy Reports**.

---

## 🔬 Scientific & Mathematical Methodology

EcoShield.AI downscales synoptic meteorological data to street-level microclimates using a kinetic surface energy balance model:

$$\text{LST}_{\text{effective}} = T_{\text{ambient}} + \left[ (4.6 \cdot \text{NDBI} - 4.2 \cdot \text{NDVI} + 1.4 \cdot W_{\text{density}}) \cdot \left(\frac{I_{\text{solar}}}{800} \cdot 1.6\right) \cdot \left(\frac{1}{1 + 0.15 \cdot v_{\text{wind}}}\right) \right]$$

Where:
* $T_{\text{ambient}}$ — 2-meter air temperature ($\text{T2M}$ in $^\circ\text{C}$) ingested from Open-Meteo GFS/Copernicus numerical weather grids.
* $\text{NDBI} \in [-1, 1]$ — Built-up impervious surface index governing daytime heat absorption and **Nighttime Thermal Retention Index (NTRI)**.
* $\text{NDVI} \in [-1, 1]$ — Evapotranspiration and vegetative canopy shading index.
* $W_{\text{density}}$ — Urban canyon morphology & population exposure multiplier calibrated against NASA SEDAC grids.
* $I_{\text{solar}}$ — Direct Normal Irradiance ($\text{W/m}^2$) driving radiative surface heating.
* $v_{\text{wind}}$ — Local convective wind speed ($\text{m/s}$) dissipating boundary-layer heat accumulation.

---

## 🏗️ System Architecture & Data Pipelines

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        ORBITAL & GROUND DATA FEEDS                      │
│  • NASA ECOSTRESS & Landsat-9 (Thermal Radiometry / NDBI / NDVI)        │
│  • Open-Meteo High-Resolution NWP (T2M, RH, Wind, Solar Irradiance)     │
│  • OpenAQ v3 API (Ground-Truth PM2.5 Particulate Validation)            │
│  • OpenStreetMap Nominatim (High-Precision Reverse Geocoding)           │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Asynchronous Multi-Sensor Fusion
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     ECOSHIELD.AI MICROCLIMATE ENGINE                    │
│  • Kinetic Surface Anomaly Downscaler (ΔT) & NOAA Heat Index            │
│  • Policy Resilience Simulator (+NDVI Canopy / +SRI Cool Roofs)         │
│  • ISO 7243 Occupational Strain & SEDAC Vulnerability Classifier        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Zero-Latency Client Rendering
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    MISSION-CONTROL & HUMANITARIAN UI                    │
│  • Leaflet.js + Leaflet.heat + ArcGIS Satellite WebGIS Canvas           │
│  • Chart.js 24-Hour Diurnal Radiative Curves                            │
│  • Bilingual Engine (EN / বাংলা) + Web Speech + Web Audio Sonification  │
│  • CAP Emergency SOS Dispatch & Printable A4 Municipal PDF Generator    │
└─────────────────────────────────────────────────────────────────────────┘
## 🛠️ Tech Stack

| Layer | Technologies & APIs |
| :--- | :--- |
| **Frontend & UI** | HTML5, CSS3 (Aerospace Glassmorphism), Vanilla JavaScript (ES6+), Tailwind CSS, Lucide Icons |
| **Geospatial & Mapping** | Leaflet.js, Leaflet.heat, ArcGIS World Imagery Tiles, OpenStreetMap Nominatim |
| **Data Visualization** | Chart.js (Diurnal Thermal & Irradiance Curves), HTML5 Canvas |
| **Telemetry & Earth APIs** | NASA Open APIs (ECOSTRESS / Landsat-9 Models / APOD), Open-Meteo NWP API, OpenAQ v3 API |
| **Accessibility & Alerts** | Web Speech API (EN/BN Synthesis), Web Audio API (Thermal Sonification), CAP SMS/Telegram Protocol |

---

## 📂 Project Structure

```text
EcoShield.AI/
├── index.html                  # Main Mission-Control WebGIS Dashboard & Modals
├── css/
│   └── style.css               # Aerospace dark glassmorphic theme & print report styles
├── js/
│   └── app.js                  # Multi-sensor API pipelines, LST math engine, Policy Simulator & UI state
├── assets/                     # Screenshots, icons, and visual documentation
└── README.md                   # Project documentation
```

---

## ⚡ Quick Start & Deployment

EcoShield.AI requires **no backend build step or API paywalls** to run locally or deploy on static edge networks (Vercel, Netlify, GitHub Pages).

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/tanaybiswas-exe/EcoShield.AI.git](https://github.com/tanaybiswas-exe/EcoShield.AI.git)
   cd EcoShield.AI
   ```

2. **Launch a local development server:**
   * **Using VS Code Live Server:** Right-click `index.html` → **Open with Live Server**.
   * **Or using Python:**
     ```bash
     python -m http.server 8080
     ```
     Then open `http://localhost:8080` in your browser.

### Usage Tips
* Click **any location on the global map** to inspect live satellite and weather telemetry for that coordinate.
* Click **`IN-SITU GPS`** in the top navigation bar to lock onto your current neighborhood microclimate.
* Toggle **`বাংলা (BN)`** to switch the entire observatory and voice advisories into Bangla.
* Open **`Tools`** in the top-right header to access **Audio Sonification**, **NASA Earth/Space Spotlight**, **CAP Alert Dispatch**, and **Print Municipal Report (PDF)**.

---

## 🔭 Future Roadmap

- [ ] **Direct NASA AppEEARS / Google Earth Engine Ingestion:** Automated streaming of 70m resolution ECOSTRESS Level-2 Land Surface Temperature granules.
- [ ] **Edge-AI 7-Day Heatwave Forecasting:** Lightweight time-series ML models trained on historical ERA5 heatwave records to predict neighborhood-level mortality spikes.
- [ ] **Municipal SMS Gateway Integration:** Automated Twilio/SMS early-warning broadcasts registered for outdoor construction and agricultural worker cooperatives.

---

## 👨‍💻 Author & Developer

**Tanay Biswas Bandhan**  
*B.Sc. in Software Engineering — Daffodil International University*  
*Student ID: `253-35-094`*
* **Portfolio Website:** [tanay-dev.netlify.app](https://tanay-dev.netlify.app/)
* **GitHub:** [@tanaybiswas-exe](https://github.com/tanaybiswas-exe)
* **Email:** [tanaybiswas705@gmail.com](mailto:tanaybiswas705@gmail.com)
