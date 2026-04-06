# ADR-001: Town-Level Land “Gold Mines” Analytics for Sri Lanka

**Status:** Proposed  
**Date:** 2026-03-07  
**Owner:** Research/Data Analyst (you)  
**Scope:** Rank Sri Lankan **towns/city-level areas** for **land investment attractiveness** (land banking / appreciation-led), using **simple, explainable metrics** and mostly open data.

---

## 1. Context

You want a practical, non–hyper-analytical approach to identify **which towns/cities in Sri Lanka are most preferable for land investment**, rather than pinpointing micro-hotspots on a 1km grid.

Land returns are largely driven by:
- **Appreciation** (not rental yield)
- **Urban expansion pressure**
- **Planned infrastructure uplift** (new expressways, ports, SEZs)
- **Accessibility improvements**
- **Demand concentration**
- **Basic physical constraints** (e.g., steep terrain)
- **Legal investability** (paddy protection, state land, coastal buffers)

This ADR defines a town-level approach that is:
- Fast to implement (v1 in weeks, not months)
- Transparent (stakeholders can understand rankings)
- Extensible (can drill down to 1km grid later if needed)

---

## 2. Decision

Build a **town-level scoring system** using **administrative boundaries as town proxies**, primarily:
- **Divisional Secretariat (DS) Divisions** (recommended)
- Fallback: **Districts** if DS is too heavy initially

Compute a **Land Opportunity Score** per DS/District by aggregating national gridded datasets (built-up, nightlights, population) and road network indicators.

**Output:**  
- Ranked table of towns/DS divisions, segmented into **investment tier taxonomy** (see §7.4)  
- Map visualizations  
- "Why this town" driver breakdown (top 3 drivers + red flags)
- Post-conflict and legal-constraint flags per DS division

---

## 3. Goals and Non-goals

### Goals
- Identify and rank **preferred towns/areas** for land investment.
- Use **open, scalable proxies** that work across the whole country.
- Produce **explainable** rankings with clear drivers.
- Keep model simple (weighted scoring baseline), with optional later upgrades.
- Flag **legally non-investable or constrained** land at the DS level (paddy, state/crown land, coastal buffers) before scoring.
- Capture **planned infrastructure uplift** (expressways under construction) as a forward-looking appreciation driver.
- Segment output into **investment tiers** (urban overspill, tourism/lifestyle, infrastructure speculation, recovery play) to reflect different risk-return profiles.

### Non-goals
- Not parcel-level due diligence (title, ownership disputes, local approvals).
- Not an automated investment execution system.
- Not a zoning/permitting feasibility engine (skip planning layers in v1).

---

## 4. Analysis Unit

### Chosen unit (v1)
- **DS Divisions** as “town/catchment” proxies

### Why DS divisions?
- Stable administrative units (~331 divisions nationally)
- Good balance between resolution and interpretability
- Easier aggregation and reporting than 1km micro-grids for v1
- Align with census data and government administrative records

### Known caveats
- **Size variation**: Remote Northern/Eastern divisions are very large; area-normalise all zonal statistics (per km²) to avoid dilution bias.
- **Economic catchments span divisions**: Greater Colombo (~3M people) crosses multiple DS units; treat contiguous high-scoring clusters as a single metro zone for reporting.
- **Population-weighting**: Apply a minimum population-activity threshold to suppress very large, very sparse divisions from dominating rankings.

### Optional drill-down (v2)
- Use **1km grid** only to drill into top-ranked towns later.

---

## 5. Data Requirements and Sources

### 5.1 Admin boundaries (required)
- **Sri Lanka COD-AB (Admin boundaries)** via HDX (often includes DS/GN).  
  Source: https://data.humdata.org/dataset/cod-ab-lka

### 5.2 Urbanisation / built-up pressure (required)
- **GHSL GHS-BUILT-S** (Total built-up surface; multi-epoch)  
  Source: https://human-settlement.emergency.copernicus.eu/datasets.php

**Recommended download for v1:**
- Resolution: **1km**
- Epochs: **2000, 2010, 2015, 2020** (or closest available)

### 5.3 Economic activity proxy (required)
- **EOG VIIRS Nighttime Lights (Annual, masked average)**  
  Source: https://eogdata.mines.edu/products/vnl/

**Recommended files per year:**
- `...average_masked...tif.gz`  
Optional (QA only): `...cvg...` coverage layers

### 5.4 Population demand proxy (required)
- **WorldPop Sri Lanka — annual unconstrained time series (2000–2020)**  
  Source: https://hub.worldpop.org/project/categories?id=3  
  *(Download the annual 100m grids for 2000, 2005, 2010, 2015, 2020 to compute population growth rates. The single 2020 snapshot at ID 49952 is insufficient for trend analysis.)*

(Alternative: GHSL POP if you prefer to stay within GHSL ecosystem.)

### 5.5 Accessibility proxy (required)
- **OpenStreetMap** roads (Sri Lanka extract)  
  Source: https://download.geofabrik.de/asia/sri-lanka.html  
  *(Updated daily; as of March 2026 the `.osm.pbf` is 135 MB. Extract road classes `motorway`, `trunk`, `primary`, `secondary` for density metrics. Also extract `railway=rail` lines for rail corridor proximity.)*

### 5.6 Terrain constraint (strongly recommended)
- Global DEM (to compute slope).  
  Example source: NASA SRTM 30m / Copernicus DEM GLO-30 (implementation choice).

### 5.7 Planned infrastructure corridors (required — forward-looking)
- **Sri Lanka Road Development Authority (RDA) expressway alignments**  
  The four active under-construction corridors materially affect land value over the 5–10 year investment horizon. Encode as buffered line geometries (e.g., 5 km buffer = high uplift zone, 10 km = moderate):

  | Corridor | Route | Status (Mar 2026) |
  |---|---|---|
  | E04 Central Expressway Stage 3+4 | Kurunegala → Dambulla (~80 km remaining) | Under construction |
  | E06 Ruwanpura Expressway | Kahathuduwa → Pelmadulla (73.9 km) | Under construction |
  | E09 Port Access Elevated Highway | New Kelani Bridge → Port City (5.3 km) | Near completion |
  | NKB–Athurugiriya Elevated Highway | New Kelani Bridge → Athurugiriya (17.3 km) | Under construction |

  **Acquisition method**: RDA publishes corridor shapefiles/PDFs via https://www.rda.gov.lk. Alternatively, trace from OSM `highway=proposed` / `construction` tags and supplement with news sources. Feasibility note: basic centerline buffers from public maps are sufficient for v1.

### 5.8 Legal investability constraints (required — pre-scoring mask)
Apply as **binary or graded penalty masks** before final scoring:

- **Paddy land protection**: Paddy Lands Act prohibits conversion. Source: Dept. of Agrarian Development GIS layer or proxy via GHSL land cover `cropland` class + field validation.
- **State/Crown/Forest reserves**: Survey Department of Sri Lanka classification. Proxy via: OpenStreetMap `landuse=forest` / `natural=wood` + `boundary=protected_area` tags (feasible from OSM extract already in §5.5).
- **Coastal buffer zone**: 100 m coastal setback (CCD, Sri Lanka). Proxy via: coastline buffer from OSM `natural=coastline`.
- **Vested Lands (Northern/Eastern Province)**: Large areas classified as crown land. Flag Northern and Eastern Province DS divisions with a data-quality note pending ground truth.

### 5.9 Tourism demand proxy (recommended)
- **OSM tourism POI density**: Extract `tourism=*` tags (hotels, guesthouses, attractions) from the OSM extract (§5.5) — zero additional download required.
- **SLTDA registered accommodation count** (optional enhancement): Sri Lanka Tourism Development Authority publishes annual hotel/guest house counts by district at https://www.sltda.gov.lk/statistics — district-level, so aggregate to DS by area share.
- This layer is primarily relevant to the **Southern Coast** (Hikkaduwa→Mirissa→Tangalle) and **Negombo/Ja-Ela** tourism corridors.

---

## 6. Metrics (v1)

Compute metrics per DS/District by aggregating underlying gridded layers and network measures.

### 6.1 Growth rate metrics (primary appreciation driver)
> **Note:** Rate metrics (change over time) are weighted more heavily than level metrics. A high-density area (e.g., Colombo) already has high land prices; what matters for investment is *emerging* growth pressure.

1. **Built-up growth rate**: % change in built-up surface area between epochs (2000→2010, 2010→2015, 2015→2020) — most recent epoch weighted highest
2. **Nightlights trend (slope)**: OLS slope of annual VIIRS radiance (2014–2024) — captures emerging economic activity
3. **Population growth rate**: % change 2010→2020 from WorldPop annual time series (§5.4)

### 6.2 Growth level metrics (secondary — context only)
> High levels indicate already-mature markets; use to contextualize rate metrics, not to reward them equally.

4. **Built-up level**: built-up surface area (m²) per km² — 2020 epoch  
5. **Nightlights level**: mean VIIRS radiance — most recent year  

### 6.3 Demand metrics
6. **Population density**: people per km² (2020)  
7. **Tourism demand proxy**: OSM `tourism=*` POI count per km² — distinguishes coastal/heritage lifestyle demand from pure residential demand

### 6.4 Accessibility metrics
8. **Primary/secondary road density**: km of roads per km² (by class: motorway + trunk + primary + secondary)  
9. **Intersection density**: intersections per km² (connectivity proxy)  
10. **Centrality proxy**: travel distance (km) to nearest major economic center from a curated list of 8–12 centres (Colombo, Kandy, Galle, Negombo, Jaffna, Trincomalee, Hambantota, Kurunegala, Anuradhapura, Ratnapura, Batticaloa, Matara)

### 6.5 Planned infrastructure proximity (forward-looking uplift)
11. **Expressway proximity score**: binary or graded flag — DS division centroid within 5 km of a confirmed under-construction expressway corridor (§5.7) = high uplift; within 10 km = moderate uplift; beyond = no bonus  
    - Source: RDA corridor buffers (§5.7)
    - Feasibility: basic centroid-to-buffer spatial join; implementable in one script

### 6.6 Risk / penalty metrics
12. **Steep terrain share**: % area with slope > 15° (compute from SRTM/Copernicus DEM §5.6)  
13. **Legal constraint share**: % DS division area covered by paddy/forest/coastal buffer mask (§5.8) — reduces investable land area; apply as a graded penalty, not a hard block, to preserve partial-constraint nuance

### 6.7 Post-conflict recovery flag (categorical — not scored)
14. **Post-conflict flag**: Binary indicator for DS divisions in Northern Province (Jaffna, Vavuniya, Kilinochchi, Mullaitivu, Mannar) and Eastern Province (Trincomalee, Batticaloa, Ampara). These divisions may show **high growth rates from a suppressed baseline** — the model must not conflate this with organic urbanization.
    - Implementation: join DS division names against a hardcoded province lookup (no additional data download required)
    - Output treatment: flag in ranked table; surface separately in "Recovery Play" investment tier (§7.4)

### 6.8 Data confidence (optional but useful)
15. **OSM completeness proxy**: road/POI density ratio vs. expected level given population density — flag abnormally sparse DS divisions with a low-confidence note

---

## 7. “Gold Mine” Definition and Scoring

### 7.1 Land return framing
For land, returns are mainly:
- **Expected appreciation** + **optionality**
- Minus holding costs and liquidity/risk penalties

In v1, avoid pretending to predict prices. Publish a **proxy-based opportunity score**.

### 7.2 Sub-score construction
All input metrics are normalized to 0–100 using **robust scaling** (winsorize at 2nd/98th percentile, then min-max scale). This prevents a single outlier DS division (e.g., Colombo) from compressing all other values.

| Sub-score | Inputs | Weight |
|---|---|---|
| **GrowthRateScore** | Built-up growth rate (2015→2020, 60%), nightlights trend slope (30%), population growth rate (10%) | 0.40 |
| **GrowthLevelScore** | Built-up level (50%), nightlights level (50%) | 0.10 |
| **AccessibilityScore** | Road density (40%), intersection density (20%), centrality inverse distance (40%) | 0.20 |
| **InfrastructureScore** | Expressway proximity flag (§6.5): high=100, moderate=50, none=0 | 0.15 |
| **DemandScore** | Population density (60%), tourism POI density (40%) | 0.15 |

**Final score (range guaranteed 0–100):**
$$
OpportunityScore = 0.40 \cdot GrowthRateScore
                + 0.10 \cdot GrowthLevelScore
                + 0.20 \cdot AccessibilityScore
                + 0.15 \cdot InfrastructureScore
                + 0.15 \cdot DemandScore
$$

**Then apply penalty deductions (clamped to 0 minimum):**
$$
FinalScore = \max\!\left(0,\; OpportunityScore - PenaltyDeduction\right)
$$

Where:
$$
PenaltyDeduction = 10 \cdot \hat{p}_{\text{terrain}} + 10 \cdot \hat{p}_{\text{legal}}
$$
- $\hat{p}_{\text{terrain}}$ = steep terrain share normalized 0–1  
- $\hat{p}_{\text{legal}}$ = legal constraint area share normalized 0–1  
- Maximum combined deduction: **20 points**; score is always ≥ 0

> **Why this formula?** The positive weights sum to exactly **1.0**, guaranteeing the raw OpportunityScore is always 0–100. Penalties are then applied additively with a floor clamp, which is mathematically cleaner than embedding a subtraction term inside a weighted average with non-unit weights (the original formula’s flaw).

*(All weights are tunable; run sensitivity tests varying each weight ±20%.)*

### 7.3 Post-conflict adjustment
DS divisions with the **post-conflict flag** (§6.7) are **excluded from the main ranked list** and instead placed in a separate **“Recovery Play” tier** in outputs. This prevents high growth rates inflated by a suppressed 2000-era baseline from displacing genuine organic-growth towns in the main ranking.

### 7.4 Investment tier taxonomy
Output the ranked table segmented into four tiers. Each DS division is assigned to the **best-matching tier** based on its dominant score drivers:

| Tier | Label | Primary Signal | Examples |
|---|---|---|---|
| 🏙️ **A** | Urban Overspill | High GrowthRateScore + high AccessibilityScore, close to metro | Horana, Mirigama, Panadura, Kesbewa |
| 🏝️ **B** | Tourism / Lifestyle | High TourismPOI density + E01/coastal proximity | Hikkaduwa, Ambalangoda, Weligama, Negombo |
| 🛣️ **C** | Infrastructure Speculation | High InfrastructureScore (under-construction corridor) + currently low level | Dambulla, Avissawella, areas along E06/E04 Stage 4 |
| 🌱 **D** | Recovery Play | Post-conflict flag; growth rate high from suppressed baseline | Jaffna, Vavuniya, Trincomalee, Batticaloa |

Tiers A and B feed the primary investor ranking. Tiers C and D are published with explicit risk caveats.

### 7.5 Output requirements per ranked unit
For each DS division in the top list, publish:
- FinalScore (0–100) and assigned investment tier (A/B/C/D)
- Top 3 score drivers (e.g., "built-up grew 18% (2015–2020)", "within 5 km of E06 Ruwanpura Expressway", "high tourism POI density")
- Red flags (e.g., "high slope share", "42% legal constraint area", "post-conflict flag")
- Confidence note (OSM completeness, data vintage)

---

## 8. Tasks and Deliverables

### Phase 0 — Setup (1–2 days)
- Define horizon and strategy (land banking vs value-add)
- Define “town unit” choice (DS vs District)
- Build a data inventory sheet (source, license, dates, resolution)

**Deliverables**
- `docs/investment_thesis.md`
- `docs/data_inventory.csv`

### Phase 1 — Data acquisition (4–8 days)
- Download DS/District boundaries (HDX COD-AB ADM3)
- Download GHSL Built-up Surface R2023A (1km, epochs 2000/2010/2015/2020)
- Download VIIRS annual `average_masked` for 2014–2024
- Download **WorldPop annual unconstrained time series** (2000, 2005, 2010, 2015, 2020) — not just the single 2020 snapshot
- Download OSM Sri Lanka extract (`.osm.pbf`) — roads **and** tourism POIs **and** land use tags
- Acquire **RDA expressway corridor alignments** (E04/E06/E09/NKB–Athurugiriya): trace from public RDA maps or OSM `highway=construction`/`proposed` tags; encode as GeoJSON linestrings
- Build **legal constraint mask**: extract OSM `landuse=forest`, `natural=wood`, `boundary=protected_area`, `natural=coastline` (100 m buffer) from the same OSM extract — no additional download
- Build **post-conflict DS flag lookup**: hardcode Northern and Eastern Province DS division names from the HDX COD-AB ADM3 attribute table

**Deliverables**
- `data/raw/...` (versioned folders, one subfolder per source)
- `data/raw/infrastructure/expressway_corridors.geojson`
- `data/raw/constraints/legal_mask.gpkg`
- `docs/source_licenses.md`

### Phase 2 — Processing & feature engineering (1–2 weeks)
- Reproject all rasters/vectors to common CRS (EPSG:5235 — Sri Lanka Transverse Mercator, or EPSG:32644 UTM Zone 44N) for area calculations
- Clip rasters to Sri Lanka bounding box
- **Zonal statistics** per DS division: built-up level/growth rate, nightlights level/trend, population density/growth rate
- Compute road density & intersection density per DS division
- Compute centrality distances to 10–12 major economic centres
- Compute slope % area per DS division (from DEM)
- **Tourism POI density**: count OSM `tourism=*` nodes per km² per DS division
- **Infrastructure proximity**: spatial join DS division centroids to expressway corridor buffers (5 km / 10 km); assign InfrastructureScore values
- **Legal constraint share**: zonal intersection of legal mask (§5.8) with each DS division; compute % area constrained
- **Post-conflict flag**: join DS division names to hardcoded Northern/Eastern Province lookup
- **Population growth rate**: compute % change 2010→2020 from WorldPop annual grids

**Deliverables**
- `data/features/features_ds.parquet` — one row per DS division, all metrics as columns
- `docs/feature_dictionary.md` — definition, source, unit, and date for every column

### Phase 3 — Scoring & ranking (3–7 days)
- Normalize all metrics (robust scaling: winsorize at 2nd/98th percentile, then min-max to 0–100)
- Compute sub-scores: GrowthRateScore, GrowthLevelScore, AccessibilityScore, InfrastructureScore, DemandScore
- Apply weighted formula → OpportunityScore (0–100)
- Apply penalty deductions (terrain + legal constraint, clamped to 0 minimum)
- Assign investment tier (A/B/C/D) per DS division based on dominant drivers
- Exclude post-conflict-flagged divisions from main ranking; surface separately as Tier D
- Produce ranked tables (Tier A+B main list; Tier C+D with caveats)
- Generate maps: choropleth of FinalScore, tier overlay, expressway corridor overlay
- Generate "why this town" driver narratives (top 3 drivers + red flags)

**Deliverables**
- `outputs/rankings_ds.csv` — full ranked table with scores, tiers, drivers, flags
- `outputs/maps/` — choropleth maps (score, tier, infrastructure overlay)
- `outputs/tear_sheets/` (optional — one-page PDF per top-20 DS division)

### Phase 4 — Validation and iteration (1 week)
- **Sanity checks**: confirm known growth corridors (Horana, Mirigama, Panadura, Galle coast, Kurunegala) appear in the top 20 of their respective tiers
- **Post-conflict bias check**: verify that Northern/Eastern Province DS divisions are correctly isolated in Tier D and not inflating the main Tier A/B ranking
- **Legal mask validation**: spot-check 5–10 DS divisions against Google Maps/satellite imagery to confirm paddy/forest mask coverage is plausible
- **Infrastructure uplift check**: confirm that DS divisions adjacent to E04/E06 corridors receive an InfrastructureScore boost and appear higher than equivalent non-corridor divisions
- **Sensitivity analysis**: vary weights ±20% and record top-10 rank stability; flag any division that drops >5 places as weight-sensitive
- **Ground truth proxy**: cross-reference top-ranked Tier A/B divisions against publicly available property listing platforms (ikman.lk, lankapropertyweb.com) for directional price trend confirmation — qualitative only in v1
- Optional backtest: compute score using 2010-era inputs; check if 2015–2020 built-up growth was higher in divisions ranked high vs. low

**Deliverables**
- `docs/validation_report.md`
- `outputs/sensitivity_analysis.csv`
- `docs/ground_truth_notes.md` (qualitative listing-price observations)

---

## 9. Consequences

### Benefits
- Fast and interpretable town-level insights
- Low data dependence (mostly open datasets; all sources verified accessible as of March 2026)
- Investment tier taxonomy makes output immediately actionable for different investor risk profiles
- Forward-looking InfrastructureScore captures expressway uplift not visible in historical data alone
- Legal constraint mask prevents recommending land that cannot actually be purchased or developed
- Post-conflict flag prevents misleading high-growth signals from distorting the main ranking

### Limitations
- Not parcel-level; cannot address title, ownership disputes, or local planning approvals
- Scores are proxy-based; absolute ROI is not predicted in v1
- Expressway corridor alignments sourced from public maps may have positional inaccuracy of ±1–2 km — sufficient for DS-level analysis but not parcel-level
- Legal constraint mask relies on OSM land use tags, which may be incomplete in rural/Northern areas; flagged in confidence notes
- Northern/Eastern Province divisions isolated as Tier D — investors specifically targeting recovery plays should treat that tier's scores independently

---

## 10. Upgrade Path (Optional)

### v2 (only if needed)
- Drill down within top towns using **1km grid** to identify specific corridors/edges within high-ranked DS divisions
- Add hazard layers beyond slope: **flood risk** (UNDP Sri Lanka / DMC layers) and **landslide susceptibility** (NBRO, Sri Lanka)
- Calibrate proxy scores to actual land price movements using:
  - CBSL Land Valuation Indicator (where published)
  - Listing price samples scraped from ikman.lk / lankapropertyweb.com (feasible with basic scraping)
  - Registrar General's Department transaction data (if accessible)
- Upgrade Tier D (Recovery Play) to a **separate scored model** with calibration to conflict-end baseline year (2009), rather than applying the same growth-rate logic as Tier A/B
- Add **BOI/SEZ zone proximity** as a separate demand amplifier (currently absent from v1)

---

## 11. Acceptance Criteria (v1 "done")
- A ranked list of DS divisions segmented into investment tiers (A/B/C/D) with:
  - FinalScore (0–100, mathematically bounded) and assigned tier per DS division
  - Top 3 score drivers and red flags per division
  - Post-conflict flag and legal constraint share visible in output
  - A choropleth map with tier and expressway corridor overlay
- Scoring formula weights sum to 1.0 on positive terms; penalty deduction clamped to 0 floor
- Post-conflict DS divisions (Northern/Eastern Province) are correctly isolated in Tier D and absent from the main Tier A/B ranking
- At least 3 of the following known growth areas appear in Tier A or B top-20: Horana, Mirigama, Panadura, Galle/Hikkaduwa coast, Kurunegala, Negombo
- Reproducible pipeline (scripts/notebooks) + data inventory and feature dictionary
- Sensitivity analysis showing top-10 rank stability when weights are varied ±20%
- Qualitative ground-truth note comparing top-ranked Tier A/B divisions against publicly visible listing price trends