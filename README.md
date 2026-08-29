<p align="center">
  <img src="https://img.icons8.com/color/96/traffic-jam.png" alt="Traffic Accident Simulation Logo"/>
</p>

<h1 align="center">🚗 Traffic Accident Simulation on Av. Simón Bolívar (Quito)</h1>

<p align="center">
  <strong>An Agent-Based Modeling (ABM) and GIS simulation evaluating the impact of weather, human factors, and critical road infrastructure on traffic accident rates in Quito, Ecuador.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-GAMA_1.9_%2F_2024-2C3E50?style=for-the-badge&logo=eclipseide&logoColor=white"/>
  <img src="https://img.shields.io/badge/Language-GAML-007ACC?style=for-the-badge&logo=codeforces&logoColor=white"/>
  <img src="https://img.shields.io/badge/GIS-OpenStreetMap_%2F_Shapefiles-4A90E2?style=for-the-badge&logo=qgis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Graphics-OpenGL_3D-5586A4?style=for-the-badge&logo=opengl&logoColor=white"/>
  <img src="https://img.shields.io/badge/Analysis-Python_%2F_Jupyter-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Validation-AMT_Official_Data-27AE60?style=for-the-badge&logo=databricks&logoColor=white"/>
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Agent-Based Modeling (ABM) Engine](#-agent-based-modeling-abm-engine)
  - [1. Vehicle Fleet Distribution](#1-vehicle-fleet-distribution)
  - [2. Driver Behavior & Human Factors](#2-driver-behavior--human-factors)
  - [3. Environmental Dynamics (Weather & Day/Night)](#3-environmental-dynamics-weather--daynight)
  - [4. Mathematical Risk Model](#4-mathematical-risk-model)
  - [5. Critical Hotspots (Puntos Negros)](#5-critical-hotspots-puntos-negros)
- [Dynamic Heatmap Engine](#-dynamic-heatmap-engine)
- [Data Science & Real-World Validation](#-data-science--real-world-validation)
- [User Interface & Real-Time Analytics](#-user-interface--real-time-analytics)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)

---

## 🔍 Overview

The **Avenida Simón Bolívar** in Quito, Ecuador, is one of the highest-accident arterial highways in the country due to steep topographies, erratic weather conditions (sudden rainstorms), and high-speed transit.

This project implements a **GIS-integrated Agent-Based Model (ABM)** using the **GAMA Platform** and **GAML** (GAMA Modeling Language). Autonomous vehicles navigate real topological road vectors while encountering dynamic weather changes, time-of-day visibility cycles, and behavioral variations (recklessness, drunk driving, tailgating).

The simulation calibrates its stochastic events against **real historical accident data** from the **Metropolitan Transit Agency (AMT)**, projecting accident accumulation over an 8-month window (243 simulated days) and matching the real-world threshold of ~268 incidents.

---

## 🏗 System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                          GEOSPATIAL INPUT DATA                              │
│  ┌───────────────────────┐  ┌──────────────────────┐  ┌──────────────────┐  │
│  │ red_vial_unificada.shp│  │ eje_simon_bolivar.shp│  │Barrios_Final.shp │  │
│  │ (Quito Street Network)│  │ (Main Highway Axis)  │  │ (Neighborhoods)  │  │
└──────────────┬───────────────────────┬──────────────────────────┬───────────┘
               │                       │                          │
┌──────────────▼───────────────────────▼──────────────────────────▼───────────┐
│                      GAMA AGENT-BASED MODEL (simulacion.gaml)                │
│                                                                             │
│  ┌────────────────────────┐  ┌──────────────────────┐  ┌─────────────────┐  │
│  │ 🚗 Autonomous Agents   │  │ 🌦️ Environment Clock  │  │ 🗺️ Spatial Graph│  │
│  │ • Cars (60%)           │  │ • 24h Day/Night cycle│  │ • Road Network  │  │
│  │ • Pickups (20%)        │  │ • Monthly Rain Prob  │  │ • Topology Graph│  │
│  │ • Motorcycles (12%)    │  │ • Risk Matrix 7x24   │  │ • Hotspot Zones │  │
│  │ • Heavy Trucks (4%)    │  └──────────┬───────────┘  └────────┬────────┘  │
│  │ • Buses (3.5%)         │             │                       │           │
│  │ • Bicycles (0.5%)      │             │                       │           │
│  └───────────┬────────────┘             │                       │           │
│              │                          │                       │           │
│              ▼                          ▼                       ▼           │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                      Stochastic Collision Engine                      │  │
│  │ P(crash) = P_base * Factor_Month * Factor_Hour * Weather * Hotspot... │  │
│  └──────────────────────────────────┬────────────────────────────────────┘  │
│                                     │                                       │
│                                     ▼                                       │
│  ┌────────────────────────┐  ┌──────────────────────┐  ┌─────────────────┐  │
│  │ 🔥 Dynamic Heatmap     │  │ 🖥️ OpenGL 3D Render  │  │ 📊 Real-Time    │  │
│  │ • 150 Heat Grid Cells  │  │ • OpenStreetMap View │  │    Analytics    │  │
│  │ • Distance Proximity   │  │ • Day/Night Shaders  │  │ • Pie Causes    │  │
│  │ • Chromatic Gradient   │  │ • Vehicle Visuals    │  │ • Curve vs Real │  │
│  └────────────────────────┘  └──────────────────────┘  └─────────────────┘  │
└─────────────────────────────────────┬───────────────────────────────────────┘
                                      │ Output Metrics (CSV)
┌─────────────────────────────────────▼───────────────────────────────────────┐
│                      DATA SCIENCE & VALIDATION PIPELINE                      │
│                                                                             │
│  ┌──────────────────────────────┐          ┌─────────────────────────────┐  │
│  │  analisis_accidentes.ipynb   │◀─────────│   CompletoSiniestros.xlsx   │  │
│  │  (Pandas, Seaborn, Matplot)  │          │   (Official AMT Records)    │  │
│  └──────────────────────────────┘          └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🤖 Agent-Based Modeling (ABM) Engine

### 1. Vehicle Fleet Distribution

The road network is populated dynamically with 1,500 simultaneous vehicle agents calibrated to metropolitan transit proportions:

| Vehicle Type | Proportion | Base Velocity | Visual Radius |
|--------------|------------|---------------|---------------|
| **Automobile (Auto)** | 60.0% | 90 km/h | 20.0 m |
| **Pickup Truck (Camioneta)** | 20.0% | 90 km/h | 30.0 m |
| **Motorcycle (Moto)** | 12.0% | 90 km/h | 15.0 m |
| **Heavy Cargo (Transporte Pesado)** | 4.0% | 70 km/h | 70.0 m |
| **Public Bus (Bus)** | 3.5% | 70 km/h | 50.0 m |
| **Bicycle (Bicicleta)** | 0.5% | 30 km/h | 10.0 m |

---

### 2. Driver Behavior & Human Factors

Each spawned vehicle agent receives independent stochastic behavioral flags:

- **Reckless Driving (`es_imprudente = 40%`)**: Increases travel speed by **+30%** and doubles crash risk.
- **Tailgating / Distance Violation (`no_respeta_distancia = 20%`)**: Detects adjacent vehicles within 50m and doubles collision probability.
- **Driving Under Influence (`es_ebrio`)**:
  - **Weekdays (Mon–Thu)**: 1.0% probability.
  - **Weekends (Fri–Sun)**: 5.0% probability.
  - Alcohol intoxication causes a **+50% speed increase** and **4.0× collision multiplier**.

---

### 3. Environmental Dynamics (Weather & Day/Night)

- **24-Hour Time Cycle**: Internal clock steps in 5-minute intervals. Between 19:00 and 05:00, the simulation transitions to **Night Mode**, activating dark lighting shaders and high-contrast road styling.
- **Monthly Rain Model**: Rain probability is parameterized by month according to historical Quito precipitation tables (March/April highest at 80%, July/August dry season at 10%):
  $$\mathbf{P}_{\text{rain}} = [0.60, 0.70, 0.80, 0.80, 0.50, 0.20, 0.10, 0.10, 0.40, 0.60, 0.70, 0.70]$$
- **Wet Asphalt Effect**: When active, rain reduces global vehicle velocity by **-30%** while increasing collision probability by **+20%** (+100% if reckless).

---

### 4. Mathematical Risk Model

The probability $P_{\text{accident}}$ that an agent experiences a crash during a simulation cycle is modeled as:

$$P_{\text{accident}} = P_{\text{base}} \times \left(\frac{R_{\text{month}}}{8.0}\right) \times M_{\text{weekday, hour}} \times \prod K_i$$

Where:
- $P_{\text{base}} = 5.0 \times 10^{-7}$
- $R_{\text{month}}$: Monthly risk index derived from historical accident logs.
- $M_{7 \times 24}$: Empirical risk matrix across day-of-week and hour-of-day.
- $\prod K_i$: Dynamic situational multipliers:
  - $K_{\text{rain}} = 1.20$
  - $K_{\text{hotspot}} = 3.50$ (within 300m of critical interchanges)
  - $K_{\text{reckless}} = 1.50$ ($2.0$ if raining)
  - $K_{\text{tailgating}} = 2.00$
  - $K_{\text{alcohol}} = 4.00$

---

### 5. Critical Hotspots (Puntos Negros)

Three primary high-accident intersections on Av. Simón Bolívar are georeferenced and monitored with a **3.5× hazard multiplier**:

1. **Intercambiador Rumiñahui** (`{6391.94, 24177.32}`)
2. **Sector Juan Bautista Aguirre** (`{4820.37, 24729.05}`)
3. **Intercambiador Interoceánica** (`{9644.12, 18905.70}`)

---

## 🔥 Dynamic Heatmap Engine

The simulation incorporates 150 reactive `celda_calor` spatial agents overlaid on the highway topology:

- Each cell calculates a decay intensity based on nearby crash occurrences within a detection radius ($R = 600\text{ m}$):
  $$I = \sum_{a \in \text{Accidentes}} \left(1.0 - \frac{\text{dist}(p_{\text{cell}}, p_a)}{600}\right)$$
- Color and radius scale progressively from **Yellow** (low density) $\to$ **Orange** $\to$ **Bright Red** ($I \ge 4.0$, circle radius $350\text{ m}$).

---

## 📊 Data Science & Real-World Validation

The repository includes a dedicated Jupyter Notebook (`Colab/analisis_accidentes.ipynb`) that compares simulation outputs against real accident records from the **AMT (Agencia Metropolitana de Tránsito)**:

```text
┌────────────────────────────────────────────────────────────┐
│                    STATISTICAL FINDINGS                    │
├────────────────────────────────────────────────────────────┤
│ • Real 8-Month Baseline:         268 accidents             │
│ • Simulation Projected Total:     240 - 280 accidents       │
│ • Primary Cause Distribution:                              │
│     - Speeding / Recklessness:   ~42%                      │
│     - Bad Weather (Rain):        ~28%                      │
│     - Alcohol Intoxication:      ~16%                      │
│     - Tailgating / Distance:     ~10%                      │
│     - Random Stochastic Fail:    ~4%                       │
└────────────────────────────────────────────────────────────┘
```

---

## 🖥 User Interface & Real-Time Analytics

When running in GAMA GUI mode, the simulation renders dual interactive viewports:

```text
┌───────────────────────────────────────┬───────────────────────────────────┐
│ 🗺️ Geospatial Simulation Display      │ 📊 Real-Time Analytics            │
├───────────────────────────────────────┼───────────────────────────────────┤
│ [ Day / Night OpenStreetMap Theme ]   │ 🥧 Crash Causes (Pie Chart):      │
│                                       │   ■ Speeding (Blue)               │
│ • Red Outlined Circles: Hotspots      │   ■ Weather / Rain (Gray)         │
│ • Dynamic Heatmap Overlay             │   ■ Alcohol (Orange)              │
│ • Moving Colored Vehicle Agents       │   ■ Tailgating (Sky Blue)         │
│ • Crash Events Marked in Red Pulse    │                                   │
│                                       │ 📈 Cumulative Projection vs Real: │
│ Monitors:                             │   ── Simulation Curve (Red)       │
│ • Day: Sábado | Hour: 23:00           │   ── Real AMT Target 268 (Green)  │
│ • Total Crashes: 184                  │                                   │
└───────────────────────────────────────┴───────────────────────────────────┘
```

---

## 🛠 Tech Stack

| Component | Technology | Description |
|-----------|------------|-------------|
| **Simulation Platform** | [GAMA Platform](https://gama-platform.org/) | Open-source spatial modeling and simulation environment |
| **Modeling Language** | GAML (GAMA Modeling Language) | High-level agent-oriented modeling language |
| **GIS / Spatial Data** | ESRI Shapefiles (`.shp`) | Vector road layers, unified network, and neighborhood polygons |
| **Data Science** | Python, Pandas, NumPy | Data cleaning, statistical distributions, correlation matrices |
| **Visualization** | Seaborn, Matplotlib, OpenGL | Heatmaps, time-series curves, spatial charts |
| **Benchmark Dataset** | AMT Traffic Data (`.xlsx`) | Official traffic accident records from Quito Transit Authority |

---

## 🚀 Getting Started

### Prerequisites

1. Download and install **[GAMA Platform](https://gama-platform.org/download)** (Version 1.9.x or 2024+).
2. Install Python 3.9+ with Jupyter Notebook (for data analysis).

### Running the GAMA Simulation

1. Open GAMA Platform.
2. Go to **File $\to$ Import $\to$ Existing Projects into Workspace**.
3. Select this repository folder (`Proyecto-Simon-Bolivar-GAMA`).
4. In the GAMA Models explorer, open:
   ```text
   models/simulacion.gaml
   ```
5. Click **Run $\to$ Experiment: `Simulacion_SimonBolivar`**.
6. Use the parameter controls to adjust vehicle density, simulation month, and run speed!

### Running the Validation Notebook

```bash
# Clone the repository
git clone https://github.com/Byron45/Proyecto-Simon-Bolivar-GAMA.git
cd Proyecto-Simon-Bolivar-GAMA/Colab

# Install dependencies
pip install pandas numpy matplotlib seaborn openpyxl

# Start Jupyter
jupyter notebook analisis_accidentes.ipynb
```

---

## 📁 Project Structure

```
Proyecto-Simon-Bolivar-GAMA/
├── simulacion.gaml                 # Main GAML simulation model & experiments
├── models/
│   └── simulacion.gaml             # Workspace model link
├── includes/                       # GIS Spatial Shapefiles
│   ├── red_vial_unificada.shp      # Full road network vector lines
│   ├── eje_simon_bolivar.shp       # Main highway corridor vector axis
│   ├── Barrios_Final.shp           # Quito neighborhood boundary polygons
│   └── red_vial_LIMPIA.shp         # Cleaned auxiliary road layer
├── Colab/
│   └── analisis_accidentes.ipynb   # Python statistical validation & charts
├── CompletoSiniestros.xlsx         # Historical AMT road incident dataset
├── DatosParaElProyecto.xlsx        # Processed data tables and risk parameters
├── Informe_Latex.txt               # Academic technical report in LaTeX
└── README.md                       # Documentation
```

---

<p align="center">
  <sub>Built with ❤️ as a Collaborative Systems & Agent-Based Simulation Project at Universidad Central del Ecuador</sub>
</p>
