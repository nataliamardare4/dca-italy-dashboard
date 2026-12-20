# Osservatorio Dati DCA Italia / DCA Italy Data Monitor

[🇮🇹 Italiano](#-italiano) | [🇬🇧 English](#-english)

---

## 🇮🇹 Italiano

### Obiettivo del progetto
Dashboard interattiva di **data journalism** e analisi dati dedicata all'andamento territoriale dei **Disturbi del Comportamento Alimentare (DCA)** in Italia. L'obiettivo è sensibilizzare attraverso dati verificabili, confrontando la rete di cura istituzionale con l'interesse di ricerca online a livello regionale.

### Fonti ufficiali e verificate
* **Dati clinici e territoriali:** Istituto Superiore di Sanità (ISS — Piattaforma Disturbi Alimentari), ISTAT, report ospedalieri e ministeriali.
* **Tendenze di ricerca:** Google Trends (file CSV esportati manualmente e versionati in `data/raw/`, intervallo 5 anni, dettaglio regionale con codici ISO 3166-2).

### Metodologia e limiti dichiarati
* **Indice relativo vs. dati clinici:** Google Trends misura un indice di interesse relativo (**0–100**) normalizzato rispetto al picco del periodo e dell'area selezionata, **non** il numero assoluto di persone che effettuano una ricerca.
* **Assenza di dati su chat AI private:** le piattaforme di intelligenza artificiale non rilasciano dataset aperti sul volume di prompt privati per città o regione. Il progetto analizza esclusivamente macro-categorie di ricerca aggregate su Google.
* **Etica e prevenzione:** la dashboard non include né mostra liste di tag estremi, contenuti *pro-ana* o chiavi di ricerca potenzialmente dannose.

### Struttura del repository
* `data/raw/` — CSV originali (Google Trends, ISS) così come esportati.
* `data/processed/` — Dataset puliti e normalizzati (CSV/JSON) generati tramite Google Colab.
* `notebooks/` — Notebook Python (pandas) eseguiti su Google Colab per pulizia e standardizzazione geografica.
* `docs/` — Dashboard web interattiva (HTML5, CSS3, Plotly.js) pubblicata gratuitamente su GitHub Pages.
* `LICENSE` — Licenza MIT (bilingue IT/EN).
* `README.md` — Documentazione, fonti, limiti metodologici e risorse di aiuto.

### Come riprodurre l'analisi
1. Aprire il notebook presente in `notebooks/` direttamente con **Google Colab** (non richiede installazioni locali).
2. Caricare o collegare i CSV presenti in `data/raw/`.
3. Eseguire le celle per generare i dataset puliti in `data/processed/`.

### Risorse di aiuto (Italia)
Se tu o qualcuno che conosci ha bisogno di supporto:
* **Numero Verde SOS Disturbi Alimentari:** **800 180 969** (attivo 24 ore su 24, gratuito e anonimo).

---

## 🇬🇧 English

### Project Goal
Interactive **data journalism** and data analysis dashboard exploring regional trends of **Eating Disorders (DCA)** in Italy. The project aims to raise awareness using verifiable data, comparing official healthcare infrastructure with regional online search interest.

### Verified Data Sources
* **Clinical & territorial data:** Italian National Institute of Health (ISS — Eating Disorders Platform), ISTAT, and official hospital/ministerial reports.
* **Search trends:** Google Trends (manually exported CSV files versioned in `data/raw/`, 5-year range, regional breakdown via ISO 3166-2 codes).

### Methodology & Disclosed Limitations
* **Relative index vs. clinical data:** Google Trends reports a relative search interest index (**0–100**) normalized to the peak of the selected time period and region, **not** absolute counts of individuals.
* **No private AI chat data:** AI platforms do not publish open datasets on private prompt volumes by city or region. This project only analyzes aggregated search macro-categories on Google.
* **Ethics & prevention:** This dashboard never lists extreme tags, *pro-ana* content, or potentially harmful search terms.

### Repository Structure
* `data/raw/` — Original CSVs (Google Trends, ISS) as exported.
* `data/processed/` — Cleaned and normalized datasets (CSV/JSON) generated via Google Colab.
* `notebooks/` — Python (pandas) notebooks run on Google Colab for data cleaning and geographic standardization.
* `docs/` — Interactive web dashboard (HTML5, CSS3, Plotly.js) deployed for free on GitHub Pages.
* `LICENSE` — MIT License (bilingual IT/EN).
* `README.md` — Documentation, sources, methodological limits, and help resources.

### How to Reproduce
1. Open the notebook inside `notebooks/` directly in **Google Colab** (no local installation required).
2. Load or link the raw CSV files from `data/raw/`.
3. Run all cells to generate the cleaned outputs in `data/processed/`.

### Help Resources (Italy)
If you or someone you know needs support:
* **National Eating Disorders Helpline (SOS Disturbi Alimentari):** **800 180 969** (24/7, free and anonymous).

---

## Licenza / License
Distribuito sotto licenza **MIT**. Consulta il file [`LICENSE`](LICENSE) per i dettagli.  
Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
