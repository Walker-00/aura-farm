# Populated Dataset Manifest

Reproducible pipeline (run in order):
1. `python3 migrate_v10.py` — Phase 1: normalize existing v10 corpus → base `data/*.json`.
2. `python3 merge_web.py` — Phase 2: merge 6-agent web research + derive pesticides + auto-stub.
3. `python3 fetch_nasa_power.py` — fetch REAL NASA POWER climatology (live network).
4. `python3 merge_opencode.py` — Phase 3: merge open_code datasets + connectors (PPD/CSO/NASA); **my values win on conflict, conflicts logged to `conflicts.json`**.
5. `python3 merge_enrich.py` — Phase 4: fold any `data/research/*_enrich.json` overlays (fill-empty).
6. `python3 enrich_crops_agronomy.py` — Phase 5 (crops-only): additive agronomy enrichment for the AI assistant — `growth_stages`, `fertilizer_management.nutrient_removal_kg_per_ton`, `crop_rotation`, `post_harvest` (storage/processing), `nutrition_per_100g`, variety attributes. Never overwrites; every block carries `confidence`.
7. `python3 recompute_completeness.py` — refresh `data_quality.completeness_score`.
8. `python3 build_sources.py` — generate `data/SOURCES.md` + `data/SOURCES.json` provenance manifest (122 embedded refs + 76 catalogued sources + 3 live connectors + base corpora + tooling).
9. `python3 validate.py data` — three gates (**currently: PASS, 0 issues, 0 Zawgyi**).

## Crops agronomy enrichment (Phase 5)
Additive only — fills only missing fields, never removes/overwrites. `growth_stages` day-windows + GDD are
scaled to each crop's real `growth_duration_days` / `gdd_requirements` so duration, stages and GDD stay
consistent. Coverage (106 real crops; CRP-000 stub excluded):
| Field | before | after |
|---|---:|---:|
| growth_stages | 0 | 106 |
| nutrient_removal_kg_per_ton | 15 | 106 (15 pre-existing topped up: derived P2O5/K2O + Ca/Mg/S) |
| crop_rotation | 0 | 106 |
| post_harvest (storage/processing) | 0 | 106 |
| nutrition_per_100g | 0 | 86 (20 non-food/industrial omitted: cotton, jute, tea, coffee, tobacco, oil palm, rubber, hemp, indigo, kapok, betel nut, citronella, acacia, rose) |
| varieties (attributes added) | — | 29 crops w/ varieties enriched |

Confidence: `high` staple foods (rice/maize/wheat/groundnut/soybean/common fruit & veg nutrition);
`medium` curated per-crop agronomic averages; `low` category-template fills & derived oxide conversions.

## Record counts (2,505 total)
| Dataset | Records | Sources merged |
|---|---:|---|
| crops | 107 | v10 (101) + web enrichment (15) + open_code (5 new, 70 varieties added) |
| locations | 129 | v10 townships (126) + national + stubs; soil micronutrients enriched from open_code on 120 |
| pests | 60 | v10 (5) + web (19) + open_code (36) — scientific-name matched |
| diseases | 40 | v10 (5) + web (18) + open_code (17) |
| soils | 17 | web taxonomy (12) + open_code soil types (5) |
| weather_profiles | 27 | v10 regional (10) + **NASA POWER live (14)** + open_code climatology (3) |
| fertilizers | 21 | v10 (14) + open_code (7) |
| pesticides | 1,978 | derived (35) + open_code registered (55) + **PPD registry (4,620 → collapsed by active ingredient)** |
| crop_calendar | 21 | v10 timelines (6) + open_code regional calendars (15) |
| irrigation | 12 | v10 methods (4) + open_code systems (8) |
| market_prices | 60 | v10 monthly (12) + web (23) + open_code/CSO (25) |
| farming_practices | 22 | web-researched (12) + open_code (10) |
| images_labels | 11 | **filled** from open_code image dataset (was empty) |

## Conflict handling (`conflicts.json`)
On every merge, **my value is kept** and the peer value is only used to fill fields I left empty
(migration placeholder defaults — e.g. pH 5.5–7.5, growth 0–0 — are treated as empty so real data fills them).
Genuine disagreements are logged (currently **275**: 12 vs open_code [pest months, disease conditions,
onion family]; 263 between my own two crop research passes — web-overlay vs agronomy-overlay — where the
first curated value was kept). Inspect `conflicts.json` (each entry has `source`, `kept_mine`, `ignored_theirs`).

## Crop-ID correctness fix
The web/agronomy research agents were given an *assumed* crop-id→name map; 6 IDs were wrong in v10
(CRP-003=Groundnut not Wheat, CRP-043=Spinach not Potato, CRP-050=Guava not Mango, CRP-051=Dragon Fruit
not Banana, CRP-071=Fennel not Coffee, CRP-072=Cumin not Tea). All 28 affected references were remapped
to the real IDs (Wheat→CRP-096, Potato→CRP-014, Mango→CRP-025, Banana→CRP-024, Coffee→CRP-019, Tea→CRP-018)
and the dataset rebuilt from scratch, so no crop carries another crop's agronomy.

## Connectors used (full network permission)
- **NASA POWER** (`fetch_nasa_power.py`) — live climatology for 14 Myanmar locations (the bundled
  connector output had empty climatology; this re-fetches real data: temp/rain/humidity/solar/wind).
- **PPD pesticide registry** (`connectors/ppd_pesticides.json`, 4,620 products) — collapsed by
  active ingredient into pesticide records with brands, manufacturers, WHO class, PHI.
- **CSO market prices** (`connectors/cso_market_prices.json`) — commodity list/units folded into market_prices.
- Source provenance: `open_code_data_files/source_catalog.json` (187 catalogued sources).

## Honest limitations
1. **Zawgyi guard:** open_code soils carried a `soil_name_my_zawgyi` field — **ignored**; only Unicode `_my` used. A sanitize pass drops any `myanmar_unicode` value lacking Myanmar characters.
2. **pesticides completeness ~0.45:** the 1,978 PPD-derived records have brand/AI/toxicity but mostly lack crop/pest target links and dosages (registry data) — flagged `E`.
3. **images_labels:** 11 records reference dataset-internal URIs, not real image files; `confidence:"U"`.
4. **CSO live scrape** returned no live rows (site access); known-commodity list used instead.
5. Auto-stubs (placeholders flagged `U`) keep the graph referentially whole.
6. v10 + open_code are compiled secondary sources; many numeric fields are `E` pending expert/field verification.

## Head-to-head vs open_code (this KB is a strict superset)
| Category | This KB | open_code |
|---|---:|---:|
| crops | 107 | 35 |
| crop varieties | 102 | 71 |
| townships | 126 | 126 |
| pests | 60 | 43 |
| diseases | 40 | 22 |
| pesticides | 1,980 | 55 |
| soils | 17 | 5 |
| fertilizers | 21 | 12 |
| crop_calendar | 21 | 15 |
| market prices | 60 | 25 |
| farming practices | 22 | 11 |
| weather profiles | 27 | 5 |

- **Locations:** per-township soil now matches open_code field-for-field (soil_types, fao_classification,
  texture, texture_class, cec, organic_matter, micronutrients zinc/boron/iron/manganese/copper) PLUS
  open_code's `climate_projections` and `future_suitability` were absorbed. My `locations.json` is a
  smaller file (309 KB vs 606 KB) only because weather and crop_calendar are **normalized into their own
  files** instead of duplicated inside every township — same data, no redundancy.
- **Auxiliary "decision-engine" datasets** absorbed into `data/extensions/` (Zawgyi-stripped): crop_suitability (8 rules),
  pest_forecast (+disease_forecast), farming_guides (3), decision_engine_api, image_detection, agricultural_seasons (3),
  market_centers (5), regional_production (15), pesticide_categories (4). open_code's banned pesticides folded into `pesticides`
  (status=banned); regional_production folded into `crops[].regional_information.production_stats`.

## Verify
```bash
python3 validate.py data    # → RESULT: PASS  (run after the full pipeline + make_extensions.py)
```
