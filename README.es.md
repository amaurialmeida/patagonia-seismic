# 🌋 Monitoreo Sísmico — Patagonia y Pasaje de Drake

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-seismic.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Investigación de campo independiente — sismicidad y vulnerabilidad comunitaria**
Puerto Williams · Ushuaia · Punta Arenas · Santiago · nov. 2024–oct. 2025 · Actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pregunta de investigación

> "¿Qué revela vivir personalmente un terremoto de magnitud 7,4 en Puerto Williams, un pueblo de unos 3.000 habitantes en el extremo sur del planeta, sobre la sismicidad patagónica y la vulnerabilidad comunitaria en la interfaz de las placas de Nazca, Antártica y Scotia?"

**Respuesta:** el terremoto M7,4 del Pasaje de Drake del 2 de mayo de 2025 fue el mayor evento de la región en décadas. Su intensidad en Puerto Williams (MMI V–VI) se explica porque el pueblo se asienta sobre el sistema de fallas Magallanes-Fagnano.

---

## 📊 El terremoto del Pasaje de Drake — 2 de mayo de 2025

| Parámetro | Valor |
|---|---|
| Magnitud | M7,4 |
| Profundidad | 10 km (superficial) |
| Epicentro | Pasaje de Drake, ~219 km al sur de Ushuaia (según las fuentes) |
| Hora local | 09:58 (GMT-3) |
| ID del evento USGS | us7000pwkn |
| Intensidad en Puerto Williams | MMI V–VI |
| Alerta de tsunami | Sí — NOAA PTWC |
| Evacuaciones preventivas | ~1.800 personas (informadas por las fuentes citadas) |
| Réplicas (24 h) | 50+ (informadas); la mayor, M6,4 |

---

## 🔵 Hallazgos principales

- **M7,4 a 10 km de profundidad:** el foco superficial amplificó el impacto en superficie; el MMI V–VI en Puerto Williams causó caída de objetos, daños leves y alarma.
- **Sirenas de tsunami a las 09:58:** el protocolo de la NOAA funcionó; ~1.800 personas fueron evacuadas preventivamente y no hubo ola destructiva.
- **Puerto Williams está sobre la falla Magallanes-Fagnano**, lo que ayuda a explicar un sacudimiento más fuerte que en Ushuaia.
- **Cuatro placas tectónicas** interactúan en la región (Nazca, Sudamericana, Antártica, Scotia).
- **Ciudades monitoreadas:** Santiago, Punta Arenas, Puerto Natales, Puerto Williams, Río Grande, Ushuaia y Río Gallegos, con niveles de riesgo y sismicidad anual estimada.

---

## 🔬 Metodología

1. **Experiencia de campo** del terremoto del 2 de mayo de 2025 y de las réplicas (fotos y notas).
2. **Consultas en vivo a USGS** (API FDSN de eventos) para eventos recientes alrededor de cada ciudad (radio de 300 km, M ≥ 2,0, 30 días) y para la Patagonia en 365 días.
3. **Líneas base e indicadores:** series mensuales por ciudad, distribución de profundidad (45 / 35 / 20 %) y estimaciones de MMI por ciudad son ingresadas por el autor.
4. **Índice de actividad:** % de actividad = (conteo en 30 días / línea base mensual) × 100.

---

## 🖥️ Resumen del tablero

Ocho pestañas: **Mapa y Análisis** · **Metodología y Pipeline** · **Qué encontramos** · **Investigación de campo** (fotos del terremoto y de la sirena de tsunami) · **Tendencias** · **Parámetros** (MMI por ciudad/distancia, profundidad) · **Datos brutos** (con exportación) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma en la parte superior de la app; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda. Todos los textos están en `translations.py`. El mapa puede usar una base CARTO cuando hay una clave en los Secrets de Streamlit.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Avisos en pantalla:** los gráficos hechos con datos ilustrativos o ingresados a mano ahora llevan una nota breve (ℹ️) en los 10 idiomas, para que el visitante no tenga que abrir el README para saberlo.
- **Solo las consultas a USGS son en vivo.** Líneas base, series mensuales, proporciones de profundidad (45/35/20 %), valores de MMI y distancias de las ciudades se ingresan a mano; si la API de USGS falla, las tarjetas muestran 0 eventos y algunos gráficos usan datos aleatorios.
- **Series mensuales vs. conteo de eventos:** las series suman 37/34/11/210 por año para las ciudades, mientras que las estimaciones anuales declaradas son ~35/30/10/~174; no son consistentes.
- **Las series rotuladas "2024"** marcan el M7,4 de mayo de 2025.
- **Distancia:** se usa 219 km tanto para Puerto Williams como para Ushuaia, pero las coordenadas de los marcadores dan unos 334 y 370 km.
- **El mapa de 365 días** ya no incluye el evento del 2 de mayo de 2025.
- **Métodos nombrados pero no implementados:** la atenuación de Boore-Atkinson y los catálogos CSN/INPRES aparecen en textos anteriores, pero no en el código.
- **Fotos de campo:** las tres fotos en `assets/` tienen doble extensión (`.jpg.JPG`, `.jpg.jpg`); la app ahora las encuentra igualmente, pero renombrarlas a `assets/campo/NN_….jpg` es más limpio (`assets/campo` hoy es un archivo vacío, no una carpeta).
- **Las cifras informadas** (~1.800 evacuados, 50+ réplicas) provienen de las fuentes citadas, no de este código.
- Algunos títulos de gráficos, la cita de campo y la lista de fuentes pueden seguir en portugués en otros idiomas.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (USGS FDSN event API, cached 5–10 min)

---

## 📁 Estructura del repositorio

```
patagonia-seismic/
├── app.py              # Dashboard (8 tabs, 10 languages, USGS queries)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/             # Field photos of the 2 May 2025 earthquake (see limitations)
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-seismic.git
cd patagonia-seismic
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [patagonia-seismic.streamlit.app](https://patagonia-seismic.streamlit.app/)

---

## 📚 Referencias

- USGS Earthquake Hazards Program (evento us7000pwkn; API FDSN) · NOAA Pacific Tsunami Warning Center · literatura de la falla Magallanes-Fagnano · registro de campo del autor (Puerto Williams, 2/may/2025).

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Investigación de campo independiente · Proyecto de portafolio
