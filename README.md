# Osservatorio Dati DCA Italia · DCA Italy Data Monitor

**Live Dashboard:** https://nataliamardare4.github.io/dca-italy-dashboard/  
**License:** MIT (bilingual)

> **Risorse di aiuto / Help resources (Italy):** Numero Verde SOS Disturbi Alimentari — **800 180 969** (gratuito, anonimo, 24/7).

## Italiano

### Panoramica
Dashboard bilingue (IT/EN) ospitata su GitHub Pages per esplorare l'andamento temporale e territoriale dell'interesse di ricerca in Italia legato ai Disturbi del Comportamento Alimentare (DCA), a partire da esportazioni manuali di Google Trends affiancate da uno snapshot istituzionale ISS.

### Metriche e dataset
- **Sintomi / Consapevolezza** (`sintomi_timeline`, `sintomi_regions`): `disturbi_alimentari`, `anoressia`, `bulimia` (frequenza mensile, 60 osservazioni, 19 regioni con codici ISO 3166-2).
- **Peso / BMI / Calorie** (`peso_timeline`, `peso_regions`): `bmi` (predefinita per KPI e confronto regionale), `calcolo_bmi`, `calcolo_calorie` (frequenza settimanale, 262 osservazioni, 20 regioni con codici ISO 3166-2).
- **Criteri di qualità e perimetro:** i termini farmacologici sono stati esclusi per responsabilità etica; le query a basso volume/sparse (es. `peso ideale ragazza`) sono state scartate dai grafici principali per evitare artefatti da soglia.

### Metodologia
- Google Trends restituisce **indici relativi** (0–100 o quote normalizzate), non prevalenza clinica né incidenza epidemiologica.
- Non sono disponibili dati pubblici sui prompt di chat AI private e Google Trends non consente filtri per età.
- La pipeline in `notebooks/01_data_cleaning.ipynb` normalizza intestazioni, percentuali, nomi regionali inglesi e codici `IT-XX` in `data/processed/dashboard_data.json` e `docs/data.json`.

### Fonti istituzionali ISS e limiti di visualizzazione
- **Snapshot nazionale ISS (febbraio 2026):** i dati in `docs/data.json` sotto `istituzionali_iss_feb_2026` provengono dalla *Mappa dei Servizi territoriali dedicati ai DNA: le associazioni e i servizi di cura* (Istituto Superiore di Sanità — Centro Nazionale Dipendenze e Doping). Per dettagli, file di riferimento e note di tracciabilità vedi [`data/sources/iss_2026_02/SOURCE_NOTES.md`](data/sources/iss_2026_02/SOURCE_NOTES.md).
- **Perimetro e non incrociabilità:** il censimento copre **232 strutture** totali (**176 centri di cura**: 141 SSN e 35 privati accreditati, 2.091 professionisti dichiarati, 41% con posti letto dedicati; **56 associazioni**) con ripartizione per macro-aree. Non include una tabella regionale `IT-XX` e **non va mescolato o incrociato** con l'indice relativo di ricerca Google Trends (`0–100`), che non rappresenta prevalenza clinica.
- **Limite visivo dei cluster Leaflet / OpenStreetMap:** eventuali viste cartografiche basate su Leaflet e tile OpenStreetMap raggruppano i marker in cluster a bassa zoomata e risentono della sovrapposizione spaziale nelle aree ad alta densità (in particolare nel Nord Italia), oltre a non restituire da sole la capacità assistenziale (posti letto, équipe, accreditamento). Per confronti territoriali si raccomanda di leggere i totali e le macro-aree dichiarate dalla fonte ufficiale.

### Struttura del repository
- `data/raw/` — CSV grezzi esportati da Google Trends.
- `data/sources/iss_2026_02/` — Fonti ufficiali ISS (PDF, cattura mappa di febbraio 2026 e [`SOURCE_NOTES.md`](data/sources/iss_2026_02/SOURCE_NOTES.md)).
- `data/processed/dashboard_data.json` — Dataset pulito e normalizzato.
- `notebooks/01_data_cleaning.ipynb` — Notebook Google Colab per pulizia, mappatura ISO e export JSON.
- `docs/index.html` & `docs/data.json` — Interfaccia interattiva Plotly.js con toggle IT/EN, dataset, metrica e scheda ISS.

---

## English

### Overview
Bilingual (IT/EN) dashboard on GitHub Pages exploring temporal and regional search interest in Italy related to eating disorders (ED), built on manual Google Trends exports paired with an official ISS snapshot.

### Metrics & datasets
- **Symptoms / Awareness** (`sintomi_timeline`, `sintomi_regions`): `disturbi_alimentari`, `anoressia`, `bulimia` (monthly, 60 observations, 19 regions mapped with ISO 3166-2 codes).
- **Weight / BMI / Calories** (`peso_timeline`, `peso_regions`): `bmi` (default for KPIs and regional bars), `calcolo_bmi`, `calcolo_calorie` (weekly, 262 observations, 20 regions mapped with ISO 3166-2 codes).
- **Quality & scope guardrails:** medication queries were excluded on ethical grounds; low-volume/sparse queries (e.g., `peso ideale ragazza`) were kept out of primary views to avoid threshold artifacts.

### Methodology
- Google Trends provides **relative indices** (0–100 or normalized shares), not clinical prevalence or epidemiological counts.
- Public datasets for private AI chat prompts do not exist, and Google Trends does not support age filtering.
- `notebooks/01_data_cleaning.ipynb` standardizes headers, percentages, English regional labels, and `IT-XX` codes into `data/processed/dashboard_data.json` and `docs/data.json`.

### ISS Sources & Map Limitations
- **ISS national snapshot (February 2026):** the `istituzionali_iss_feb_2026` block in `docs/data.json` comes from *Mappa dei Servizi territoriali dedicati ai DNA: le associazioni e i servizi di cura* (Istituto Superiore di Sanità — Centro Nazionale Dipendenze e Doping). See [`data/sources/iss_2026_02/SOURCE_NOTES.md`](data/sources/iss_2026_02/SOURCE_NOTES.md) for source files and traceability notes.
- **Scope & non-comparability:** it covers **232 structures** in total (**176 treatment centers**: 141 SSN and 35 accredited private, 2,091 declared professionals, 41% with dedicated beds; **56 associations**) broken down by macro-area. No `IT-XX` regional table is available, and these counts **must not be merged or cross-tabulated** with Google Trends relative search interest (`0–100`), which is not clinical prevalence.
- **Leaflet / OpenStreetMap cluster limitation:** map views built on Leaflet and OpenStreetMap tiles aggregate markers into clusters at lower zoom levels and can obscure overlapping facilities in dense areas (especially Northern Italy), while not conveying care capacity (beds, multidisciplinary teams, accreditation). Rely on official macro-area totals for structural comparisons.

### Repository structure
- `data/raw/` — Raw CSV exports from Google Trends.
- `data/sources/iss_2026_02/` — Official ISS source files (February 2026 PDF, map capture, and [`SOURCE_NOTES.md`](data/sources/iss_2026_02/SOURCE_NOTES.md)).
- `data/processed/dashboard_data.json` — Cleaned and normalized dataset.
- `notebooks/01_data_cleaning.ipynb` — Google Colab notebook for cleaning, ISO mapping, and JSON export.
- `docs/index.html` & `docs/data.json` — Interactive Plotly.js interface with IT/EN toggle, dataset/metric selectors, and ISS card.
