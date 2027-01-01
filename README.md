<div align="center">

# Oussama Bounou (`@Ab1282`)

### Building Energy & Sustainable Engineering · HVAC Automated Fault Detection (AFDD) · Simulation & LEED v5

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![ECharts](https://img.shields.io/badge/Apache%20ECharts-AA344D?style=for-the-badge)

</div>

---

## Engineering Ecosystem

```mermaid
flowchart LR
    A["CAD & Weather Inputs\nai-designbuilder · EPW · NOAA"] --> B["Simulation & Physics Analytics\ndesignbuilder-drs-analyzer · Acoustics · XGBoost"]
    B --> C["Commissioning & AFDD\nsmarthvac-fdd (APAR + IsolationForest + 1R1C)"]
    C --> D["Web Platforms & Community\nLEEDPrep v5 · Eco Build Club"]
```

---

## Visual Project Showcase

### 1. SmartHVAC FDD Studio & 1R1C Web Lab (`smarthvac-fdd`)
Hybrid **NIST / ASHRAE APAR + weather-invariant Isolation Forest ML** workbench for LEED Monitoring-Based Commissioning (`99.5%` precision, `0.19%` false-positive rate across a 30-day 3-AHU campus benchmark), paired with a client-side **1R1C + NTC thermistor web simulator**.

| 30-Day Campus MBCx Fleet Audit | Simultaneous Heating & Cooling Case Study |
| :---: | :---: |
| ![SmartHVAC Campus Overview](assets/smarthvac_campus_overview.png) | ![Simultaneous Heating and Cooling](assets/smarthvac_heat_cool.png) |

<p align="center">
  <img src="assets/fdd_web_preview.png" alt="1R1C Thermal FDD Web Simulator" width="820" />
</p>

---

### 2. DesignBuilder DRS Analyzer (`designbuilder-drs-analyzer`)
Client-side **React 19 + TypeScript + ECharts** workbench parsing DesignBuilder / EnergyPlus outputs (`.drs`, `.drb`, `.eso`, `.htm`, `.csv`) with automated envelope U-value diagnostics, Moroccan **RTCM** compliance checks, and ASHRAE 55 comfort analysis.

<p align="center">
  <img src="assets/drs_analyzer_preview.png" alt="DesignBuilder DRS Analyzer Dashboard" width="820" />
</p>

---

### 3. AI DesignBuilder (`ai-designbuilder`) & Building Physics (`building-engineering-scripts`)
DXF-to-AutoHotkey v2 geometry automation with two-point **F7** calibration and **F5** magnifier zoom, alongside comparative **Moroccan EPW climate**, **Miki/JCA acoustics**, **NOAA→SWMM hydrology**, and **XGBoost thermal load ML** tools.

| AI DesignBuilder Calibration Preview | Morocco Bioclimatic Psychrometric Chart |
| :---: | :---: |
| ![AI DesignBuilder Preview](assets/ai_designbuilder_preview.svg) | ![Morocco Psychrometric Chart](assets/climate_morocco_psychrometric.png) |

---

## Featured Projects

| Repository | Focus | Stack |
| :--- | :--- | :--- |
| [**smarthvac-fdd**](https://github.com/Ab1282/smarthvac-fdd) | AHU Fault Detection (APAR + ML) & 1R1C Web Simulator | Python, Streamlit, scikit-learn, React/TS |
| [**designbuilder-drs-analyzer**](https://github.com/Ab1282/designbuilder-drs-analyzer) | DesignBuilder / EnergyPlus Results & RTCM Analyzer | React 19, TypeScript, ECharts, Tailwind |
| [**ai-designbuilder**](https://github.com/Ab1282/ai-designbuilder) | Automated DXF Perimeter Entry for DesignBuilder 7.x | Python, ezdxf, AutoHotkey v2 |
| [**building-engineering-scripts**](https://github.com/Ab1282/building-engineering-scripts) | Climate EPW, Acoustics, XGBoost Thermal ML, SWMM | Python, NumPy, Pandas, XGBoost |
| [**eco-build-club**](https://github.com/Ab1282/eco-build-club) | Eco Build Club Official Website (FST Errachidia) | React 18, Vite, Framer Motion |
