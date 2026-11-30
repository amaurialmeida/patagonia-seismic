# 🌋 Monitoramento Sísmico — Patagônia e Passagem de Drake

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://patagonia-seismic.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Pesquisa de campo independente — sismicidade e vulnerabilidade comunitária**
Puerto Williams · Ushuaia · Punta Arenas · Santiago · nov/2024–out/2025 · Atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior

---

## ❓ Pergunta de pesquisa

> "O que viver pessoalmente um terremoto de magnitude 7,4 em Puerto Williams, uma cidade de cerca de 3.000 habitantes no extremo sul do planeta, revela sobre a sismicidade patagônica e a vulnerabilidade comunitária na interface das placas de Nazca, Antártica e Scotia?"

**Resposta:** o terremoto M7,4 da Passagem de Drake, em 2 de maio de 2025, foi o maior evento da região em décadas. Sua intensidade em Puerto Williams (MMI V–VI) se explica pelo fato de a cidade estar sobre o sistema de falhas Magallanes-Fagnano.

---

## 📊 O terremoto da Passagem de Drake — 2 de maio de 2025

| Parâmetro | Valor |
|---|---|
| Magnitude | M7,4 |
| Profundidade | 10 km (raso) |
| Epicentro | Passagem de Drake, ~219 km ao sul de Ushuaia (conforme as fontes) |
| Hora local | 09:58 (GMT-3) |
| ID do evento USGS | us7000pwkn |
| Intensidade em Puerto Williams | MMI V–VI |
| Alerta de tsunami | Sim — NOAA PTWC |
| Evacuações preventivas | ~1.800 pessoas (relatadas pelas fontes citadas) |
| Réplicas (24 h) | 50+ (relatadas); a maior, M6,4 |

---

## 🔵 Principais achados

- **M7,4 a 10 km de profundidade:** o foco raso amplificou o impacto na superfície; o MMI V–VI em Puerto Williams causou queda de objetos, danos leves e alarme.
- **Sirenes de tsunami às 09:58:** o protocolo da NOAA funcionou; ~1.800 pessoas foram evacuadas preventivamente e não houve onda destrutiva.
- **Puerto Williams está sobre a falha Magallanes-Fagnano**, o que ajuda a explicar um tremor mais forte que em Ushuaia.
- **Quatro placas tectônicas** interagem na região (Nazca, Sul-Americana, Antártica, Scotia).
- **Cidades monitoradas:** Santiago, Punta Arenas, Puerto Natales, Puerto Williams, Río Grande, Ushuaia e Río Gallegos, com níveis de risco e sismicidade anual estimada.

---

## 🔬 Metodologia

1. **Experiência de campo** do terremoto de 2 de maio de 2025 e das réplicas (fotos e notas).
2. **Consultas ao vivo ao USGS** (API FDSN de eventos) para eventos recentes ao redor de cada cidade (raio de 300 km, M ≥ 2,0, 30 dias) e para a Patagônia em 365 dias.
3. **Linhas de base e indicadores:** séries mensais por cidade, distribuição de profundidade (45 / 35 / 20 %) e estimativas de MMI por cidade são digitadas pelo autor.
4. **Índice de atividade:** % de atividade = (contagem em 30 dias / linha de base mensal) × 100.

---

## 🖥️ Visão geral do painel

Oito abas: **Mapa e Análise** · **Metodologia e Pipeline** · **O que encontramos** · **Pesquisa de campo** (fotos do terremoto e da sirene de tsunami) · **Tendências** · **Parâmetros** (MMI por cidade/distância, profundidade) · **Dados brutos** (com exportação) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo do app; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda. Todos os textos ficam em `translations.py`. O mapa pode usar uma base CARTO quando há uma chave nos Secrets do Streamlit.

---

## ⚠️ Limitações conhecidas / Transparência

- **Avisos na tela:** os gráficos feitos com dados ilustrativos ou digitados à mão agora trazem uma nota curta (ℹ️) nos 10 idiomas, para o visitante não precisar abrir o README para saber.
- **Só as consultas ao USGS são ao vivo.** Linhas de base, séries mensais, proporções de profundidade (45/35/20 %), valores de MMI e distâncias das cidades são digitados à mão; se a API do USGS falha, os cartões mostram 0 evento e alguns gráficos usam dados aleatórios.
- **Séries mensais vs. contagem de eventos:** as séries somam 37/34/11/210 por ano para as cidades, enquanto as estimativas anuais declaradas são ~35/30/10/~174; não são consistentes.
- **As séries rotuladas "2024"** marcam o M7,4 de maio de 2025.
- **Distância:** 219 km é usado tanto para Puerto Williams quanto para Ushuaia, mas as coordenadas dos marcadores dão cerca de 334 e 370 km.
- **O mapa de 365 dias** já não inclui o evento de 2 de maio de 2025.
- **Métodos citados mas não implementados:** a atenuação de Boore-Atkinson e os catálogos CSN/INPRES aparecem em textos anteriores, mas não no código.
- **Fotos de campo:** as três fotos em `assets/` têm extensão dupla (`.jpg.JPG`, `.jpg.jpg`); o app agora as encontra mesmo assim, mas renomeá-las para `assets/campo/NN_….jpg` é mais limpo (`assets/campo` hoje é um arquivo vazio, não uma pasta).
- **Os números relatados** (~1.800 evacuados, 50+ réplicas) vêm das fontes citadas, não deste código.
- Alguns títulos de gráficos, a citação de campo e a lista de fontes podem continuar em português nos outros idiomas.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium · Plotly · Pandas / NumPy · Requests (USGS FDSN event API, cached 5–10 min)

---

## 📁 Estrutura do repositório

```
patagonia-seismic/
├── app.py              # Dashboard (8 tabs, 10 languages, USGS queries)
├── translations.py     # All texts in 10 languages
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/             # Field photos of the 2 May 2025 earthquake (see limitations)
```

---

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/patagonia-seismic.git
cd patagonia-seismic
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [patagonia-seismic.streamlit.app](https://patagonia-seismic.streamlit.app/)

---

## 📚 Referências

- USGS Earthquake Hazards Program (evento us7000pwkn; API FDSN) · NOAA Pacific Tsunami Warning Center · literatura da falha Magallanes-Fagnano · registro de campo do autor (Puerto Williams, 2/mai/2025).

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Pesquisa de campo independente · Projeto de portfólio
