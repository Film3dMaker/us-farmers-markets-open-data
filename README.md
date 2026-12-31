# U.S. Farmers Markets & SNAP/EBT Open Dataset (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25837904.svg)](https://doi.org/10.5281/zenodo.25837904)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Interactive Map](https://img.shields.io/badge/Live_Directory-farmersmarketsamerica.com-1b4332)](https://farmersmarketsamerica.com/)

An audited, geocoded open dataset of **7,403 U.S. farmers markets** across **50 U.S. states, Washington D.C., and Puerto Rico**, combining USDA AMS Local Food Directories, USDA FNS SNAP Retailer Locator data, and state/municipal agriculture records — together with a curated catalog of **40 state-level SNAP/EBT nutrition incentive programs** (such as *Market Match*, *Double Up Food Bucks*, and *Fresh Access Bucks*).

- **Interactive Map & Directory:** [https://farmersmarketsamerica.com/](https://farmersmarketsamerica.com/)
- **Verification Methodology:** [https://farmersmarketsamerica.com/methodology](https://farmersmarketsamerica.com/methodology)
- **SNAP/EBT & State Incentive Programs:** [https://farmersmarketsamerica.com/snap-ebt](https://farmersmarketsamerica.com/snap-ebt)
- **Year-Round & Winter Markets:** [https://farmersmarketsamerica.com/winter-markets](https://farmersmarketsamerica.com/winter-markets)
- **ZIP & Radius Locator:** [https://farmersmarketsamerica.com/near-me](https://farmersmarketsamerica.com/near-me)
- **Zenodo Archival DOI:** [https://doi.org/10.5281/zenodo.25837904](https://doi.org/10.5281/zenodo.25837904)
- **Kaggle Dataset:** [https://www.kaggle.com/datasets/nexoshape/us-farmers-markets-and-snap-ebt-2026](https://www.kaggle.com/datasets/nexoshape/us-farmers-markets-and-snap-ebt-2026)
- **Hugging Face Dataset:** [https://huggingface.co/datasets/film3dmaker/us-farmers-markets-open-data](https://huggingface.co/datasets/film3dmaker/us-farmers-markets-open-data)

---

## Dataset Snapshot (`v2026.12.31`)

| Metric | Count |
|---|---:|
| Published geocoded U.S. farmers markets | **7,403** |
| Jurisdictions covered (50 U.S. states + D.C. + PR) | **52** |
| Markets with source-verified operating schedules | **3,615** |
| Markets accepting SNAP / EBT | **2,202** |
| Verified year-round markets | **584** |
| Cataloged state SNAP matching programs (`.gov`/`.org` sources) | **40** |

> **Editorial standard:** An unverified fact is never published as verified. Markets without a verified primary-source schedule are explicitly marked `schedule_status = "unverified"` and excluded from verified-schedule counts.

---

## Included Files

| File | Format | Description |
|---|---|---|
| `data/us-farmers-markets.csv` | CSV (UTF-8) | Flat table of all 7,403 publishable markets with coordinates, schedule status, season metadata, SNAP/EBT flags, provenance URLs, and directory links. |
| `data/us-farmers-markets.geojson` | GeoJSON (RFC 7946) | Point `FeatureCollection` ready for QGIS, MapLibre GL, Leaflet, PostGIS, or GeoPandas. |
| `data/snap-state-programs.json` | JSON | Curated registry of 40 U.S. state SNAP/EBT incentive programs (local EBT card name, administering agency, official URLs, and active/paused status notices verified Dec 2026). |
| `data/summary.json` | JSON | Aggregate counts, top states, and SHA-256 checksums for integrity verification. |
| `datapackage.json` | Frictionless Data | Machine-readable package descriptor compatible with Zenodo, CKAN, and Kaggle. |
| `CITATION.cff` | CFF 1.2.0 | Standard citation metadata for academic and journalistic references. |

---

## Schema (`us-farmers-markets.csv`)

| Column | Type | Description |
|---|---|---|
| `uid` | string | Stable record identifier. |
| `slug` | string | URL slug used on `farmersmarketsamerica.com`. |
| `name` | string | Market name. |
| `city`, `state`, `state_name`, `region`, `zip`, `street` | string | Standardized U.S. location fields (Census Gazetteer spelling). |
| `lat`, `lon` | number | Verified WGS84 coordinates within U.S. geographic bounds. |
| `website`, `facebook`, `instagram` | string | Official market links when available. |
| `schedule_status` | enum | `verified`, `unverified`, or `day_verified_hours_unverified`. |
| `days`, `hours` | string | Semicolon-separated operating days and normalized operating hours. |
| `season`, `season_type`, `season_start_month`, `season_end_month` | string/int | Season text, `year_round` / `seasonal`, and structured start/end month (`1..12`). |
| `accepts_snap`, `accepts_ebt`, `organic_certified`, `indoor_market`, `payment_card` | boolean | Verified payment and market attribute flags (`true`, `false`, or empty if unknown). |
| `source`, `source_url`, `license`, `schedule_source_url` | string | Provenance and upstream source URLs. |
| `directory_url` | string | Direct link to the market page (verified schedules) or state hub on `farmersmarketsamerica.com`. |

---

## Quickstart Examples

### DuckDB (SQL directly over CSV)
```sql
SELECT state, COUNT(*) AS markets,
       SUM(CASE WHEN accepts_snap = 'true' OR accepts_ebt = 'true' THEN 1 ELSE 0 END) AS snap_markets
FROM read_csv_auto('data/us-farmers-markets.csv')
GROUP BY state
ORDER BY markets DESC
LIMIT 15;
```

### Python (pandas / GeoPandas)
```python
import pandas as pd

df = pd.read_csv("data/us-farmers-markets.csv")
winter_snap = df[(df["season_type"] == "year_round") & (df["accepts_snap"] == True)]
print(f"Year-round SNAP markets: {len(winter_snap)}")
print(winter_snap[["name", "city", "state", "days", "directory_url"]].head(10))
```

---

## Data Sources & Provenance

Primary upstream sources include:
- **Harvestly Markets — U.S. Farmers Markets 2026** ([Zenodo DOI 10.5281/zenodo.21501780](https://doi.org/10.5281/zenodo.21501780), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), derived from USDA AMS Local Food Directories) — base registry for 7,134 records. *Modifications by NexoShape:* U.S.-bounds geocoding QA and exclusion of unlocated records, primary-source operating schedule verification, structured seasonality months, SNAP/EBT enrichment, and merging with municipal/state open data.
- **USDA Agricultural Marketing Service (AMS)** — Local Food Directories (U.S. Government Works, public domain).
- **USDA Food and Nutrition Service (FNS)** — SNAP Retailer Locator (`Store_Type = 'Farmers and Markets'`, public domain).
- **NYC Open Data / NYC Dept. of Health and Mental Hygiene (DOHMH)** — *NYC Farmers Markets* (`8vwk-6iz2`) and **New York State Dept. of Agriculture & Markets** (`qq4h-8p86`).
- **State Departments of Agriculture, municipal open-data portals, and official market websites** (cited per record in `source`, `source_url`, `license`, and `schedule_source_url`).

*Strict ODbL isolation:* Base map tiles (OpenFreeMap / OpenStreetMap) are used exclusively for visual rendering on the website and are never mixed into this CC BY 4.0 dataset. *No endorsement:* Independent civic compilation by NexoShape; not affiliated with or endorsed by Harvestly Markets, USDA, or any government agency.

---

## License & Citation

This compiled dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [LICENSE](LICENSE).

If you use this dataset in research, journalism, civic apps, or visualizations, please attribute:

> NexoShape (2026). *Farmers Markets America — U.S. Farmers Markets & SNAP/EBT Open Dataset (v1.0.0)*. Zenodo. https://doi.org/10.5281/zenodo.25837904 · Live directory: https://farmersmarketsamerica.com/methodology

Corrections or market updates can be submitted directly at [https://farmersmarketsamerica.com/contact](https://farmersmarketsamerica.com/contact).
