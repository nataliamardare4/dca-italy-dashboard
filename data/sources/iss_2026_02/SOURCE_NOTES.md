# Source Notes — ISS DNA Mapping (February 2026)

## Files in this folder
- `centri_dna_it_aggiornamento_febbraio_2026.pdf` — Primary official summary report (update: February 2026).
- `capture_dna_map_it_2026.png` — Visual screenshot of the interactive Leaflet/OpenStreetMap view (non-tabular reference only).

## Verified national figures (IT)
- **Fonte:** *Mappa dei Servizi territoriali dedicati ai DNA: le associazioni e i servizi di cura* (Istituto Superiore di Sanità — Centro Nazionale Dipendenze e Doping, aggiornamento febbraio 2026).
- **Totale strutture:** 232 (176 centri di cura + 56 associazioni).
- **Centri di cura:** 141 SSN, 35 privato accreditato/convenzionato; 2.091 professionisti dichiarati; 41% con posti letto dedicati ai DNA.
- **Macro-aree centri di cura:** Nord 85, Centro 36, Sud e Isole 55.
- **Macro-aree associazioni:** Nord 36, Centro 11, Sud 9.

## Data quality & governance rules
- **No `IT-XX` regional table in the PDF:** do not invent or force per-region counts into `sintomi_regions` / `peso_regions`.
- **Map screenshot limitation:** Leaflet/OpenStreetMap cluster markers depend on zoom/clustering and do not map 1:1 to all 20 administrative regions.
- **Separation of scales:** keep official institutional snapshots separate from Google Trends relative indices (0–100).

## Verified national figures (EN)
- **National total:** 232 mapped structures (176 treatment centers + 56 associations).
- **Treatment centers:** 141 SSN, 35 accredited private; 2,091 declared professionals; 41% with dedicated ED beds.
- **Macro-area split:** treatment centers — North 85, Center 36, South & Islands 55; associations — North 36, Center 11, South 9.

# Source Notes — DCA Italy Data Monitor

## Official Institutional Source (ISS)
- **Title:** *Mappa dei Servizi territoriali dedicati ai DNA: le associazioni e i servizi di cura*
- **Institution:** Istituto Superiore di Sanità (ISS) — Centro Nazionale Dipendenze e Doping
- **Snapshot date:** February 2026 (`istituzionali_iss_feb_2026` in `docs/data.json`)
- **Reference files:**
  - `data/sources/iss_2026_02/centri_dna_it_aggiornamento_febbraio_2026.pdf`
  - `data/sources/iss_2026_02/capture_dna_map_it_2026.png`

## Scope & Non-Comparability
- **National totals only:** Regional `IT-XX` breakdowns are not available in this snapshot. Coverage includes **232 structures** (**176 treatment centers**: 141 SSN, 35 accredited private, 2,091 declared professionals, 41% with dedicated beds; **56 associations**) with macro-area counts.
- **Scale separation:** ISS capacity figures must not be merged or cross-tabulated with Google Trends relative search interest (`0–100`), which does not measure clinical prevalence.
- **Search export constraints:** Google Trends exports reflect relative query interest without age filtering; no public datasets exist for private AI chat prompts.

## Mapping & Visualization Caveats
- Leaflet / OpenStreetMap cluster views (where used) aggregate markers at lower zoom levels and can obscure overlapping facilities in high-density areas (especially Northern Italy), without conveying bed capacity, staffing, or accreditation.

## Follow-Up & Pending Extensions
- National ISS data (February 2026) is integrated as a snapshot card in `docs/index.html`.
- Regional `IT-XX` service breakdowns, ISTAT demographic context, and a 12-month moving average on search timelines remain pending.
