# Supercharged Storms: Earth's Rising Heat & Cyclonic Intensity

An interactive data visualization story investigating how rising global ocean temperatures affect tropical cyclone frequency, peak intensity, and coastal flood risk (1999–2024).

* **Live Interactive Story:** [https://popchampagne.github.io/supercharged_storms/temperature_v7.html](https://popchampagne.github.io/supercharged_storms/temperature_v8.html)
* **Course:** CUNY School of Professional Studies — DATA 608: Knowledge and Visual Analytics
* **Author:** Dariusz Siergiejuk
* **Target Audience:** High School Earth Science Students & Educators

---

## Core Thesis

> **Global warming is not creating more hurricanes—it is turning ordinary storms into Category 4–5 monsters.**

While global tropical cyclone counts remain remarkably stable at **~85 storms per year**, surging Upper Ocean Heat Content (0–700m) and elevated sea-surface temperatures (>26.5°C) inject massive thermal energy into developing systems, driving a **55% relative increase in Category 4–5 storm share** (from 22.8% to 35.4%) and compressing coastal evacuation windows through rapid intensification.

---

## Storytelling Framework & Message Architecture

This project is structured around the **Situation–Complication–Resolution (SCR)** framework (aligned with Cole Nussbaumer Knaflic’s narrative arc) using progressive disclosure across four acts:

1. **Act 1 — Situation & Context (`Visuals 1–2`)**
   * **Visual 1 (*Global Temperature Anomaly Tripled Since 1999*):** Establishes baseline planetary warming from +0.45°C (1999) to a record +1.28°C (2024).
   * **Visual 2 (*Total Storm Count Stays Flat at ~85/Year*):** A dual-axis myth-buster chart demonstrating that annual storm frequency has not spiked despite steady warming.
2. **Act 2 — Complication (`Visual 3`)**
   * **Visual 3 (*Category 4–5 Share Jumped From 22.8% to 35.4%*):** A 100% stacked bar chart grouped into 5-year climatological windows showing how catastrophic Category 4–5 storms are replacing moderate Category 1–2 systems.
3. **Act 3 — Climax & Spatial Proof (`Visual 4` + `Interactive GIS Map`)**
   * **Visual 4 (*Deep Ocean Heat Fuels Record Cyclone Energy*):** Correlates Upper Ocean Heat Content (0–700m) with global Accumulated Cyclone Energy (ACE), reaching a 25-year peak of 990 in 2024.
   * **Interactive Vector GIS Map (*Where Superheated Basins Trigger Rapid Intensification*):** Maps >26.5°C sea-surface thermal fuel pools and real-world rapid intensification events across the Gulf & Atlantic (Milton, Dorian), Eastern Pacific (Otis), Typhoon Alley, Bay of Bengal, and Tornado Alley.
4. **Act 4 — Ground Impact & Resolution (`Visual 5` + `Core Takeaway`)**
   * **Visual 5 (*Warmer Air Holds +7% More Water Per °C*):** Connects Clausius-Clapeyron moisture scaling (+7% per 1°C) and +20–30 cm baseline sea-level rise to extreme inland rainfall and coastal storm surges.
   * **Resolution Banner:** Delivers a clear, actionable bottom-line takeaway (*Same Storm Count, Half the Warning Time, Twice the Destructive Punch*) paired with a collapsible classroom discussion guide.

---

## Data Sources

* **NASA GISTEMP v4:** Global Land-Ocean Temperature Index (1999–2024 surface temperature anomalies).
* **NOAA IBTrACS v04:** International Best Track Archive for Climate Stewardship (global tropical cyclone counts, Saffir-Simpson intensity distributions, and storm tracks).
* **NOAA NCEI:** Global Upper Ocean Heat Content (0–700m anomaly in $10^{22}$ Joules) and Accumulated Cyclone Energy (ACE) index.
* **National Hurricane Center (NHC):** Rapid intensification case metrics (Hurricanes Otis, Milton, Dorian, Harvey, and Helene).

---

## Repository Structure

```text
supercharged_storms/
├── temperature_v7.html   # Latest version with explicit SCR narrative roadmap & resolution banner
├── temperature_v6.html   # Intermediate revision adding SCR framework & closing takeaway
├── temperature_v5.html   # Initial interactive dashboard release
└── README.md             # Project documentation and narrative architecture guide
```

---

## Technical Stack

* **HTML5 & Tailwind CSS (CDN):** Responsive dark-mode visual hierarchy and layout.
* **Chart.js (v4.4.1):** Interactive time-series, dual-axis, and 100% stacked bar visualizations.
* **Custom Vector SVG GIS:** Zero-dependency interactive world map with clickable hotspot pins and basin filters.