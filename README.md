# 🌋 Seismic Monitoring — Patagonia & the Drake Passage

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-seismic.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Independent Field Research — Seismicity and community vulnerability**
Puerto Williams · Ushuaia · Punta Arenas · Santiago · Nov 2024–Oct 2025 · Updated Nov 2026
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Research Question

> "What does personally living through a magnitude 7.4 earthquake in Puerto Williams, a town of about 3,000 people at the southern edge of the planet, reveal about Patagonian seismicity and community vulnerability at the interface of the Nazca, Antarctic and Scotia plates?"

**Answer:** The M7.4 Drake Passage earthquake of 2 May 2025 was the region's largest event in decades. Its intensity in Puerto Williams (MMI V–VI) is explained by the town lying on the Magallanes-Fagnano fault system.

---

## 📊 The Drake Passage Earthquake — 2 May 2025

| Parameter | Value |
|---|---|
| Magnitude | M7.4 |
| Depth | 10 km (shallow) |
| Epicenter | Drake Passage, ~219 km south of Ushuaia (as given in the sources) |
| Local time | 09:58 (GMT-3) |
| USGS event ID | us7000pwkn |
| Intensity in Puerto Williams | MMI V–VI |
| Tsunami alert | Yes — NOAA PTWC |
| Preventive evacuations | ~1,800 people (reported by the cited sources) |
| Aftershocks (24 h) | 50+ (reported); largest M6.4 |

---

## 🔵 Key Findings

- **M7.4 at 10 km depth:** shallow focus amplified surface impact; MMI V–VI in Puerto Williams caused falling objects, minor damage and alarm.
- **Tsunami sirens at 09:58:** the NOAA protocol worked; ~1,800 people were evacuated preventively and no destructive wave occurred.
- **Puerto Williams sits on the Magallanes-Fagnano fault**, which helps explain stronger shaking than in Ushuaia.
- **Four tectonic plates** interact in the region (Nazca, South America, Antarctic, Scotia).
- **Monitored cities:** Santiago, Punta Arenas, Puerto Natales, Puerto Williams, Río Grande, Ushuaia and Río Gallegos, with risk levels and estimated annual seismicity.

---

## 🔬 Methodology

1. **Field experience** of the 2 May 2025 earthquake and aftershocks (photos and notes).
2. **Live USGS queries** (FDSN event API) for recent events around each city (radius 300 km, M ≥ 2.0, 30 days) and for Patagonia over 365 days.
3. **Baselines and indicators:** monthly series per city, depth distribution (45 / 35 / 20 %) and MMI estimates per city are entered by the author.
4. **Activity index:** % activity = (30-day count / monthly baseline) × 100.

---

## 🖥️ Dashboard Overview

Eight tabs: **Map & Analysis** · **Methodology & Pipeline** · **What We Found** · **Field Research** (photos of the earthquake and tsunami siren) · **Trends** · **Parameters** (MMI by city/distance, depth) · **Raw Data** (with export) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top of the app; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left. All texts live in `translations.py`. The map can use a CARTO basemap when a key is set in Streamlit Secrets.

---

## ⚠️ Known Limitations / Transparency

- **On-screen notices:** charts built from illustrative or hand-entered data now carry a short note (ℹ️) in all 10 languages, so visitors do not have to open the README to know.
- **Only the USGS queries are live.** Baselines, monthly series, depth shares (45/35/20 %), MMI values and city distances are typed by hand; if the USGS API fails, the cards show 0 events and some charts use random data.
- **Monthly series vs. event counts:** the series add up to 37/34/11/210 per year for the cities, while the stated annual estimates are ~35/30/10/~174, so they are not consistent.
- **Series labelled "2024"** mark the M7.4 of May 2025.
- **Distance:** 219 km is used for both Puerto Williams and Ushuaia, but the marker coordinates give roughly 334 and 370 km.
- **The 365-day map** no longer includes the 2 May 2025 event.
- **Methods named but not implemented:** Boore-Atkinson attenuation and the CSN/INPRES catalogues appear in earlier text but not in the code.
- **Field photos:** the three photos in `assets/` have double extensions (`.jpg.JPG`, `.jpg.jpg`); the app now finds them anyway, but renaming them to `assets/campo/NN_….jpg` is cleaner (`assets/campo` is currently an empty file, not a folder).
- **Reported figures** (~1,800 evacuated, 50+ aftershocks) come from the cited sources, not from this code.
- Some chart titles, the field quote and the source list may remain in Portuguese in other languages.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (USGS FDSN event API, cached 5–10 min)

---

## 📁 Repository Structure

```
patagonia-seismic/
├── app.py              # Dashboard (8 tabs, 10 languages, USGS queries)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/             # Field photos of the 2 May 2025 earthquake (see limitations)
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/patagonia-seismic.git
cd patagonia-seismic
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [patagonia-seismic.streamlit.app](https://patagonia-seismic.streamlit.app/)

---

## 📚 References

- USGS Earthquake Hazards Program (event us7000pwkn; FDSN API) · NOAA Pacific Tsunami Warning Center · Magallanes-Fagnano fault literature · author's field record (Puerto Williams, 2 May 2025).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Independent Field Research · Portfolio Project
