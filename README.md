# Osservatorio Dati DCA Italia · DCA Italy Data Monitor

**Live Dashboard:** https://nataliamardare4.github.io/dca-italy-dashboard/  
**License:** MIT (bilingual)

> **Risorse di aiuto / Help resources (Italy):** Numero Verde SOS Disturbi Alimentari — **800 180 969** (gratuito, anonimo, 24/7).

## Italiano

### Panoramica
Dashboard bilingue (IT/EN) di data journalism ospitata su GitHub Pages per esplorare l'andamento temporale e territoriale dell'interesse di ricerca in Italia legato ai Disturbi del Comportamento Alimentare (DCA), a partire da esportazioni manuali di Google Trends.

### Metriche e dataset
- **Sintomi / Consapevolezza** (`sintomi_timeline`, `sintomi_regions`): `disturbi_alimentari`, `anoressia`, `bulimia` (frequenza mensile, 60 osservazioni, 19 regioni con codici ISO 3166-2).
- **Peso / BMI / Calorie** (`peso_timeline`, `peso_regions`): `bmi` (predefinita per KPI e confronto regionale), `calcolo_bmi`, `calcolo_calorie` (frequenza settimanale, 262 osservazioni, 20 regioni con codici ISO 3166-2).
- **Scelte editoriali e di qualità:** i termini farmacologici sono stati esclusi per responsabilità etica; le query a basso volume/sparse (es. `peso ideale ragazza`) sono state scartate dai grafici principali per evitare artefatti da soglia.

### Metodologia e limiti
- Google Trends restituisce **indici relativi** (0–100 o quote normalizzate), non prevalenza clinica né incidenza epidemiologica.
- Non sono disponibili dati pubblici sui prompt di chat AI private e Google Trends non consente filtri per età.
- La pipeline in `notebooks/01_data_cleaning.ipynb` normalizza intestazioni, percentuali, nomi regionali inglesi e codici `IT-XX` in `data/processed/dashboard_data.json` e `docs/data.json`.

### Struttura del repository
- `data/raw/` — CSV grezzi esportati da Google Trends.
- `data/processed/dashboard_data.json` — Dataset pulito e normalizzato.
- `notebooks/01_data_cleaning.ipynb` — Notebook Google Colab per pulizia, mappatura ISO e export JSON.
- `docs/index.html` & `docs/data.json` — Interfaccia interattiva Plotly.js con toggle IT/EN, dataset e metrica.

---

## English

### Overview
Bilingual (IT/EN) data journalism dashboard on GitHub Pages exploring temporal and regional search interest in Italy related to eating disorders (ED), built on manual Google Trends exports.

### Metrics & datasets
- **Symptoms / Awareness** (`sintomi_timeline`, `sintomi_regions`): `disturbi_alimentari`, `anoressia`, `bulimia` (monthly, 60 observations, 19 regions mapped with ISO 3166-2 codes).
- **Weight / BMI / Calories** (`peso_timeline`, `peso_regions`): `bmi` (default for KPIs and regional bars), `calcolo_bmi`, `calcolo_calorie` (weekly, 262 observations, 20 regions mapped with ISO 3166-2 codes).
- **Editorial & quality guardrails:** medication queries were excluded on ethical grounds; low-volume/sparse queries (e.g., `peso ideale ragazza`) were kept out of primary views to avoid threshold artifacts.

### Methodology & limitations
- Google Trends provides **relative indices** (0–100 or normalized shares), not clinical prevalence or epidemiological counts.
- Public datasets for private AI chat prompts do not exist, and Google Trends does not support age filtering.
- `notebooks/01_data_cleaning.ipynb` standardizes headers, percentages, English regional labels, and `IT-XX` codes into `data/processed/dashboard_data.json` and `docs/data.json`.
