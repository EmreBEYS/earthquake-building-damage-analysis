# Earthquake Building Damage Analysis

Data-driven analysis of how structural, geographical, and seismic characteristics influence post-earthquake building damage levels.

> **V4 final:** [final report](docs/final-report.md) · [limitations](docs/limitations.md) ·
> [demo guide](docs/demo.md). Research use only; never a building-safety decision.

## Overview

This project investigates relationships between building attributes, ground motion indicators, geographical characteristics, and observed post-earthquake damage.

The primary objective is to develop an **explainable, reproducible, and geographically informed earthquake damage analysis framework**, with a particular focus on Malatya, Türkiye, following the February 6, 2023 earthquakes.

Predictive machine-learning models are intended to support scientific analysis rather than replace engineering judgment.

The research combines two complementary components:

1. **Building Damage Classification:** Analysis and prediction of post-earthquake building damage severity using validated datasets and appropriate machine-learning methods.
2. **Spatial and Temporal Analysis:** Investigation of changes in the built environment across Malatya, particularly Yeşilyurt and Battalgazi, using available pre-event, post-event, and 2026 geographical data.

The current development stage includes the official damage-record pipeline, exploratory machine-
learning baselines, an audited AOI05 map, and a Sprint 00-13 workflow for acquiring real
Sentinel-2 temporal GeoTIFF pixels from the public Earth Search catalogue without an API key.

## Current Dataset Status

### 1. Official Building Damage Records

Official building damage assessment records originating from the Republic of Türkiye Ministry of Environment, Urbanization and Climate Change have been processed from PDF documents.

The extraction workflow uses Python, PyMuPDF, and pandas to convert tabular damage assessment records into a structured dataset.

**Dataset summary — Sprint 00-09**

| Metric | Result |
|---|---:|
| Total PDF documents | 87 |
| Successfully processed PDFs | 87 |
| Failed PDFs | 0 |
| Extracted raw table rows | 55,435 |
| Accepted damage records | 46,563 |
| Records passing automated baseline checks | 46,563 |
| Damage categories | 6 |
| Potential duplicates detected by current rules | 0 |
| Missing neighbourhood values detected | 0 |
| Invalid assessment codes detected | 0 |
| Conflicting damage classifications detected | 0 |

The dataset was assembled from three independently processed groups of source documents.

| Dataset group | Accepted records |
|---|---:|
| Person 01 | 15,413 |
| Person 02 | 16,420 |
| Person 03 | 14,730 |
| **Total** | **46,563** |

#### Damage Class Distribution

| Damage classification | Records |
|---|---:|
| No Damage (Hasarsız) | 10,131 |
| Slight Damage (Az Hasarlı) | 20,706 |
| Moderate Damage (Orta Hasarlı) | 1,593 |
| Heavy Damage (Ağır Hasarlı) | 12,276 |
| Urgent Demolition (Acil Yıktırılacak) | 955 |
| Collapsed (Yıkık) | 902 |
| **Total** | **46,563** |

The dataset is class-imbalanced. Consequently, future classification experiments will prioritize class-aware evaluation metrics.

**Data quality limitations:** Passing automated validation does not guarantee that each observation represents a unique physical building or that geographical information is independently verified. The current neighbourhood attribution and duplicate-detection rules require additional review. Assessment statuses excluded during extraction must also be considered when interpreting dataset coverage.

The accepted records should not be interpreted as a statistically representative sample of all buildings in Malatya without further coverage assessment.

### 2. Copernicus EMSR648 — AOI05

Copernicus EMSR648 AOI05 2023 grading vectors were validated in a prior local workspace.

Validation evidence and checksums are recorded in the repository, while source files are not redistributed.

This dataset is intended to support spatial damage analysis and geographical feature development.

### 3. Geographical and Remote Sensing Data

- A pinned Türkiye ADM2 geoBoundaries/OSM-derived file was previously validated. A clean clone must reacquire it and verify the recorded checksum.
- Sentinel-2 L2A catalogue snapshots were previously collected for 2022, 2023, and 2026. Checksums and a small candidate manifest are committed; snapshots and imagery are not distributed.
- USGS ComCat events, dated pre-event OSM building snapshots, and WorldPop exposure information remain documented acquisition candidates.
- Official neighbourhood boundaries require a stable, documented source with appropriate reuse permissions.
- Private e-Devlet records and proprietary very-high-resolution imagery are explicitly excluded.

See `data/inventory.csv`, `data/validation_report.json`, and `docs/data-sources.md` for source documentation and limitations.

## Research Questions

- Which structural, geographical, and seismic characteristics are most strongly associated with building damage severity?
- How accurately can damage severity be estimated using information available independently of the official damage assessment?
- How do damage distributions differ across neighbourhoods in Yeşilyurt and Battalgazi?
- What changes in the built environment can be identified between pre-event, post-event, and 2026 observations?
- Which machine-learning methods provide the best balance between performance, interpretability, and reliability?
- How robust are model results across different spatial validation strategies?

## Methodology

The project follows a reproducible analytical workflow.

1. Identify and document official and open geographical data sources.
2. Preserve raw source documents without modification.
3. Extract structured data from official damage assessment PDFs.
4. Normalize damage labels and geographical identifiers.
5. Audit missing fields, duplicated observations, invalid values, and class imbalance.
6. Investigate geographical linkage opportunities and independent predictive features.
7. Conduct exploratory data analysis and spatial analysis.
8. Train transparent baseline models followed by stronger machine-learning alternatives.
9. Evaluate classification performance, spatial generalization, and uncertainty.
10. Develop an interactive analysis and visualization interface.
11. Document results, limitations, and reproducibility requirements.

## Development Progress

| Sprint | Scope | Status |
|---|---|---|
| 00-01 | Project foundation and dataset infrastructure | Completed |
| 00-02 | Initial data preparation and preprocessing | Completed |
| 00-08 | Official PDF extraction and dataset construction | Completed |
| 00-09 | Multi-source validation and dataset integration | Completed |
| 00-10 | Exploratory analysis and machine-learning training | Completed |
| 00-11 | Interactive dashboard and spatial visualization | In progress |
| 00-12 | Audited geospatial dashboard layers | Completed |
| 00-13 | Sentinel-2 temporal GeoTIFF acquisition | Completed |
| 00-14 | Geometry validation, metric features and GeoPackage/GeoParquet | Completed |
| 00-15 | Gerçek Hasar Haritası with audited source separation | Completed |
| 00-16 | Existing-model evaluation, spatial split and leakage audit | Completed |
| 00-17 | Building-level prediction GeoJSON and separate map layers | Completed |
| 00-18 | 2022–2023 mapping and spectral change | Completed (OSM part pending) |
| 00-19 | 2023–2026 reconstruction change map and neighbourhood indicators | Completed |
| 00-20 | Neighbourhood damage density, hot spots and comparison table | Completed |
| 00-21 | New dark-theme Streamlit dashboard | Completed |
| 00-22 | Interactive map, period panel and building details | Completed |
| 00-23 | Reporting and download system | Completed |
| 00-24 | Tests, academic validation and demo (V4) | Completed |

### Sprint 00-08 — Official Damage Dataset Extraction

Implemented a structured PDF extraction workflow.

Main script:

`08_build_official_dataset.py`

Implemented capabilities:

- Recursive PDF discovery
- Table extraction using PyMuPDF
- Assessment-code validation
- Standardized damage-label mapping
- Source PDF and page traceability
- Intermediate CSV export
- Per-document extraction quality reporting
- File-based processing cache
- Preservation of original source documents

### Sprint 00-09 — Dataset Validation and Integration

Implemented a consolidated validation and integration pipeline.

Main script:

`09_validate_and_merge.py`

Implemented capabilities:

- Consolidation of three source-document groups
- Neighbourhood name normalization
- Assessment-code format validation
- Damage-category consistency checks
- Potential duplicate identification
- Missing-data identification
- Per-group dataset exports
- Quality-control summaries
- Integrated analysis dataset generation

**Sprint result:** 46,563 accepted records from 87 PDF documents successfully passed the implemented baseline checks.

The integration pipeline preserves source traceability and generates separate reports for records requiring additional inspection.


## Sprint 00-10 — Machine Learning and Spatial Analysis

This sprint establishes reproducible exploratory baselines for
post-earthquake damage analysis in Malatya, Türkiye.

The study uses three complementary approaches:

- V1: Copernicus EMSR648 AOI05 damage classification.
- V2: Six-class official damage-record classification.
- V3: Historical OpenStreetMap features and neighborhood-level
  spatial analysis.

These experiments use different targets and evaluation units.
Their performance metrics must not be compared directly.

### Dataset Overview

| Dataset | Records | Purpose |
|---|---:|---|
| Official damage records | 46,563 | Six-class damage analysis |
| Copernicus EMSR648 AOI05 | 3,619 | Mapped damage polygons |
| Historical OSM buildings | 3,545 | Pre-event building geometry |
| Neighborhood geometries | 91 | Spatial reference |
| Exactly matched neighborhoods | 80 | Official-OSM linkage |
| High-coverage neighborhoods | 62 | Exploratory V3 analysis |

Historical OSM building data represents the mapping state
on February 5, 2023, before the February 6 earthquakes.

The OSM dataset is incomplete and should not be interpreted
as a complete building inventory.

### V1 — Copernicus Damage Classification

Three geometric features were evaluated:

- Polygon area
- Polygon perimeter
- Shape index

Models included Dummy, Logistic Regression, and Random Forest.

Spatial holdout results:

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Random Forest | 0.9177 | 0.2395 |

The model failed to recover the minority damage categories
reliably and is unsuitable for operational damage prediction.

### V2 — Official Damage Classification

The official dataset contains 46,563 records and six classes:

- Hasarsiz
- Az hasarli
- Orta hasarli
- Agir hasarli
- Acil yiktirilacak
- Yikik

Only neighborhood information was used as a baseline predictor.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Dummy | 0.4447 | 0.1026 |
| Balanced Random Forest | 0.3066 | 0.2517 |
| Oversampled Random Forest | 0.3137 | 0.2569 |

These results use a stratified random split. They do not
demonstrate generalization to unseen geographic areas.

### V3 — Historical OSM and Neighborhood Analysis

Historical building footprints were retrieved from OpenStreetMap
for February 5, 2023.

Preparation results:

- 3,629 downloaded OSM building geometries
- 3,545 intersecting the AOI
- 0 invalid geometries
- 47 buildings with floor-count information
- 0 buildings with construction-date information

Geometric matching with Copernicus revealed substantial
differences in mapping units.

- 3,501 intersecting candidate geometry pairs
- 334 single-candidate pairs
- 16 single-candidate pairs with IoU >= 0.5
- 8 high-overlap manual-review candidates

Damage labels were not automatically transferred between
Copernicus polygons and OSM buildings.

### Neighborhood-Level V3 Results

Of the 91 neighborhood geometries:

- 80 matched official neighborhood names exactly and uniquely
- 62 were classified as high AOI coverage
- 26,692 official records belonged to these 62 neighborhoods
- 2,124 historical OSM buildings were assigned to them

The primary outcome was the share of official assessment
records classified as severely damaged, urgently requiring
demolition, or destroyed.

Spearman correlation between mapped OSM building count and
the severe-damage share:

- All 62 neighborhoods: rho = -0.2934
- Neighborhoods with at least 10 mapped buildings:
  rho = -0.5274 (34 neighborhoods)

These are exploratory associations, not causal findings.
Mapping completeness, spatial dependence, and sample selection
may affect the correlations.

### V3 — Spatial Baseline Evaluation

A five-group spatial cross-validation experiment compared
DummyRegressor and Ridge regression.

| Model | MAE | Weighted MAE |
|---|---:|---:|
| DummyRegressor | 0.1785 | 0.1442 |
| Ridge Regression | 0.1784 | 0.1416 |

Ridge did not provide a meaningful improvement over the
mean-prediction baseline.

MAE measures errors in neighborhood-level severe-damage
proportions, not individual-building classification accuracy.

### Reproducibility and Data Limitations

- The study uses a fixed Malatya AOI of approximately 86.68 km².
- Historical OSM data was queried for February 5, 2023.
- Public dataset provenance, licensing, and processing
  assumptions must be preserved.
- Raw source datasets may require separate retrieval.
- Official records are not automatically linked to individual
  OSM building geometries.
- Neighborhood names require cautious normalization and
  geographic verification.
- Full neighborhood-boundary coverage and assessment-record
  comparability require further verification.
- V1, V2, and V3 are research baselines, not engineering
  safety assessments.

Detailed results are stored in `reports/sprint_00-10/`.

## Sprint 00-11 — Streamlit Research Dashboard

Sprint 00-11 adds a Streamlit research dashboard featuring:

- Official damage-class distributions
- Neighborhood-level spatial comparisons and coverage filters
- Historical OSM building coverage
- V1, V2, and V3 experiment summaries
- Dataset provenance and limitations

The dashboard reads compact, version-controlled report files. It does not require
the raw PDFs, large geospatial payloads, or local model artifacts to start. Missing
inputs fail with an explanatory message instead of an opaque traceback.

The interface deliberately does **not** provide building-level inference. V1, V2,
and V3 use different targets and validation units, so their scores are presented
separately and are not directly comparable. Correlations are labelled exploratory,
not causal, and every page carries a non-operational-use warning.

## Sprint 00-12 — Geospatial Layer Integration

Sprint 00-12 adds an audited interactive map to the Streamlit dashboard:

- 87 official neighborhood boundaries: 80 exact OSM relation/name matches plus seven confirmed
  spelling aliases, representing all 46,563 official records;
- a reviewed 27-boundary overlay containing 18 previously missing exact-match geometries,
  seven alias targets and two reference-only boundaries;
- `person_01`, `person_02`, and `person_03` filters that reproduce the original extraction split;
- zero unmatched official records after the seven explicit alias decisions;
- official damage values shown only as aggregates, never as building-level coordinates;
- 3,617 displayable Copernicus EMSR648 damage polygons with damage-class filters;
- explicit CRS, coordinate, geometry, feature-ID, property and name-match validation; and
- committed compact GeoJSON, manifest and validation evidence for clean-clone startup.

Two of the 3,619 source Copernicus features collapse to empty/non-polygonal results during
validity repair. They are not silently fabricated: the map excludes them and the validation
report records the exclusion. See [`docs/sprints/sprint-00-12.md`](docs/sprints/sprint-00-12.md)
for reproduction commands, interface behavior and limitations.

## Sprint 00-13 — Sentinel-2 Temporal GeoTIFF Acquisition

Sprint 00-13 adds a keyless, reproducible Earth Search public STAC workflow:

- three reviewed Sentinel-2 L2A acquisitions: 2022 summer pre-event, February 2023 post-event,
  and season-matched 2023 summer;
- real three-band true-colour Cloud-Optimized GeoTIFFs, not screenshots;
- public Sentinel-2 L2A MGRS tile 37SDC, EPSG:32637, 10 m pixels and deterministic search hashes;
- no API key, OAuth client or cloud account required;
- immutable local GeoTIFF outputs under ignored `data/external/` storage; and
- TIFF signature, band count, CRS, pixel scale and SHA-256 validation.

The Streamlit `Uydu · Zaman Serisi` page shows the reviewed acquisition plan and local file
availability without claiming that satellite pixels are official or building-level damage
records. See [`docs/sprints/sprint-00-13.md`](docs/sprints/sprint-00-13.md).

## Sprint 00-14 — Geometry Validation and Metric Features

Sprint 00-14 validates the committed Copernicus damage polygons and reviewed neighborhood
boundaries, computes area and perimeter in EPSG:32637, assigns polygons to neighborhoods and
computes matched-polygon density per km². Duplicate, overlap, containment and match conditions
remain visible as quality flags. Official assessment labels are never transferred to individual
Copernicus polygons.

The reproducible pipeline writes a two-layer GeoPackage and equivalent GeoParquet files, then
reopens every output to verify layer names, CRS, feature counts and geometry validity. See
[`docs/sprints/sprint-00-14.md`](docs/sprints/sprint-00-14.md).

## Sprint 00-15 — Gerçek Hasar Haritası

Sprint 00-15 adds a dedicated Streamlit **Gerçek Hasar Haritası** page. The page exposes all
six official damage classes, a discrete legend, neighborhood statistics, an attributed satellite
basemap, and the independent Copernicus EMSR648 polygon layer. The 46,563 official PDF records
contain no coordinate or geometry field, so they are mapped only as aggregates on 87 reviewed
neighborhood boundaries. Street and building-number text is not treated as coordinate evidence.

The Sprint 00-15 manifest and validation report explicitly record that official and Copernicus
sources are not joined at building level. Reproduce and verify the committed artifacts with:

```powershell
uv run python scripts/13_prepare_real_damage_map.py
uv run pytest -q
uv run ruff check .
```

See [`docs/sprints/sprint-00-15.md`](docs/sprints/sprint-00-15.md) for the data contract, source
semantics, map controls, and validation results.

## Sprint 00-16 — Existing Model Evaluation

Sprint 00-16 re-evaluates the preserved Dummy, Logistic Regression and Random Forest artifacts
without overwriting them. It reproduces the original stratified holdout, runs an independent
1 km grouped spatial holdout with in-memory model clones, reports macro-F1 bootstrap intervals,
and audits feature leakage, record/group overlap, class imbalance and predictive uncertainty.

The original random-split metrics reproduce exactly. On the spatial holdout, the best macro-F1
is only 0.2397; high accuracy is dominated by the 90.3% `no_visible_damage` majority class. The
saved model hashes and modification times remain unchanged. Reproduce the report with:

```powershell
uv run python scripts/14_evaluate_existing_models.py
uv run pytest -q
uv run ruff check .
```

The main deliverables are `reports/sprint_00-16/model_evaluation_report.json` and
`reports/sprint_00-16/model_evaluation_report.md`. See
[`docs/sprints/sprint-00-16.md`](docs/sprints/sprint-00-16.md) for interpretation limits.

## Repository Structure

```text
earthquake-building-damage-analysis/
├── dashboard.py                 # Streamlit app (Sprint 00-21 design)
├── .streamlit/config.toml       # dark theme
├── configs/                     # one JSON config per sprint
├── data/
│   ├── dashboard/sprint_00-*/   # committed, checksummed map layers and tables
│   ├── processed/               # validated datasets (partly committed)
│   ├── external/                # large or licence-restricted inputs (git-ignored)
│   └── inventory.csv            # every source with licence and SHA-256
├── docs/
│   ├── final-report.md          # V4 final report
│   ├── limitations.md           # uncertainties, limitations and citations
│   ├── demo.md                  # Windows / macOS setup and demo script
│   ├── data-sources.md
│   └── sprints/                 # method notes and checklists per sprint
├── reports/sprint_00-*/         # validation reports, model and data-quality reports
├── scripts/                     # numbered pipeline entry points + demo_check.py
├── src/earthquake_damage/       # analysis, reporting and UI modules
└── tests/                       # unit, end-to-end, dashboard (AppTest) and GIS quality tests
```

## Getting Started

Requirements: Git, Python 3.11 and [uv](https://docs.astral.sh/uv/). The lock file pins every
dependency, so Windows and macOS get the same environment.

**Windows (PowerShell)**

```powershell
git clone https://github.com/EmreBEYS/earthquake-building-damage-analysis.git
cd earthquake-building-damage-analysis
uv sync --locked --all-extras
uv run python scripts/demo_check.py
uv run python -m streamlit run dashboard.py
```

**macOS (MacBook)**

```bash
git clone https://github.com/EmreBEYS/earthquake-building-damage-analysis.git
cd earthquake-building-damage-analysis
uv sync --locked --all-extras
uv run python scripts/demo_check.py
uv run python -m streamlit run dashboard.py
```

Use `python -m streamlit` and `python -m pytest` through uv. On Windows,
`uv run streamlit` can fail with "uv trampoline failed to canonicalize script path".

Checks:

```bash
uv run python -m pytest -q
uv run ruff check .
uv run python scripts/check_project.py
```

A clean clone runs the full dashboard from committed outputs. Only the OSM building layers in
the interactive map need the git-ignored snapshots (see [`docs/demo.md`](docs/demo.md)).
`PyMuPDF` is a runtime dependency because scripts 07 and 08 read the official PDFs.

### Official Damage Dataset Processing
Place authorized source PDFs in the following local structure:

```text
data/raw/official_damage/
├── person_01/
├── person_02/
└── person_03/
```

Run the extraction pipeline:

```bash
python scripts/08_build_official_dataset.py
```

Run dataset validation and integration:

```bash
python scripts/09_validate_and_merge.py
```

Principal local outputs:

```text
data/interim/official_damage/
└── official_damage_records.csv

data/final/
├── malatya_damage_dataset.csv
└── malatya_damage_analysis_ready.csv

reports/sprint_00-09/
├── summary.json
├── person_summary.csv
├── damage_class_distribution.csv
├── duplicate_candidates.csv
├── damage_conflicts.csv
├── missing_mahalle.csv
├── invalid_records.csv
└── review_records.csv
```

The `analysis_ready` filename indicates that automated baseline validation has been applied. Further scientific checks, feature validation, and leakage analysis remain necessary before model training.

Source records and generated building-level datasets are not distributed through this repository unless appropriate permissions and legal grounds are established.

## Evaluation Principles

Damage categories are imbalanced and have a meaningful severity ordering.

Accuracy alone is insufficient.

Planned evaluation measures include:

- Macro F1
- Per-class precision and recall
- Confusion matrix
- Balanced accuracy
- Ordinal-aware classification error
- Cross-validation where appropriate
- Spatial or grouped holdout evaluation

Special attention will be given to avoiding information leakage across records representing the same building, neighbourhood, or geographical area.

A model trained solely on administrative identifiers or location labels would not establish meaningful engineering-level predictive capability.

## Reproducibility

The project aims to ensure reproducibility through:

- Version-controlled processing scripts
- Documented data sources
- Fixed experiment configurations
- Preserved raw inputs
- Source-file traceability
- Automated validation reports
- Recorded library and dependency versions
- Explicit dataset and model limitations

Third-party datasets must be obtained from their respective authorized sources and verified against documented validation evidence.

## Responsible Use

This repository is intended exclusively for academic research, exploratory analysis, and decision-support development.

Predictions must not be interpreted as certified structural safety assessments.

Any practical or operational application requires independent validation and review by appropriately qualified civil and earthquake engineering professionals.

The models are not designed to replace official damage assessment procedures.

## License

The repository's source code is governed by the terms of its [LICENSE](LICENSE) file.

Dataset, map, imagery, and pretrained-model licenses are separate and must be reviewed before redistribution.



## Sprint 00-18 — 2022–2023 mapping and spectral change

A conservative IoU pipeline compares real dated OSM footprints inside the pinned Battalgazi /
Yeşilyurt district boundaries and AOI05 bounding box. Ambiguous overlaps stay uncertain;
unmatched footprints never imply demolition, and newly mapped footprints never imply construction.
The dashboard also exposes a separate real Sentinel-2 candidate-change layer. It compares the
31 December 2022 and 24 February 2023 L2A scenes on one cloud-masked, aligned 10 m EPSG:32637
grid using NDVI, NDBI and NBR. It never converts spectral change into a building-damage label.

```bash
uv run python scripts/16_analyze_building_change.py --acquire
uv run python scripts/17_analyze_satellite_change.py all
```

Current status: the satellite screening is complete with real pixels; 80.86% of AOI pixels are
jointly valid after SCL masking. After the reflectance-offset fix (28 November 2026) the screening
yields 22,048 candidate components (21.7564 km², 13.0% of valid area); the earlier 6,017 figure
was an artefact of ignoring the −0.1 L2A offset. Candidates are screening results, not
damaged-building counts. The dated OSM snapshots (2022-12-31 and 2023-12-31, Overpass attic
queries, completed 29 November 2026) are dominated by coverage growth: 3,627 → 48,371 buildings,
so 44,591 of 49,998 analysis units are `newly_mapped`. This is post-earthquake mapping effort,
not construction; the 164 `unmatched` 2022 buildings cluster in two neighbourhoods and mostly in
EMSR648 "No visible damage" areas, so they are not a demolition count either. Large raster clips
remain ignored.
See [method](docs/sprints/sprint-00-18.md) and
[checklist](docs/sprints/sprint-00-18-checklist.md).

## Sprint 00-19 — 2023–2026 reconstruction

Measures physical urban change from just after the earthquake to today. Dated OSM building
snapshots for 24 February 2023 and 27 July 2026 (Overpass attic queries, ODbL) are matched one to
one with the Sprint 00-18 IoU rules. Each footprint becomes a removed, new, modified, persistent or
uncertain candidate. Season-matched Sentinel-2 L2A scenes (24 February 2023 and 5 March 2026)
add NDVI/NDBI/BSI change evidence per footprint. Change classes are never damage classes:
a guard rejects damage-like fields, and EMSR648 appears only in a separate context CSV.

```bash
uv run python scripts/18_analyze_reconstruction_change.py all
```

Real run: 49,842 → 47,043 footprints in the AOI; 2,414 removed, 166 new and 119 modified
candidates, 45,309 persistent, 3,409 uncertain, plus 8,981 satellite-only change components.
Neighbourhood indicators cover all 87 neighbourhoods. New construction is under-counted because
OSM maps new buildings late. See [method](docs/sprints/sprint-00-19.md) and
[checklist](docs/sprints/sprint-00-19-checklist.md).

## Sprint 00-20 — Spatial analysis and neighbourhood comparison

Puts official damage density, EMSR648 shares, the Sprint 00-17 predictions, OSM building density
and the 2022–2026 change indicators side by side for all 87 neighbourhoods, without merging
their meanings. Clustering is measured with global Moran's I, local Moran (LISA) and
Getis-Ord Gi* on queen contiguity, plus a 500 m grid. Permutation inference is seeded, and Gi*
carries a Benjamini–Hochberg FDR flag.

```bash
uv run python scripts/19_analyze_spatial_neighborhoods.py
```

All five indicators cluster significantly (Moran's I 0.18–0.52, p ≤ 0.006). The official severe
damage ratio forms an FDR-confirmed hot spot in the historic centre (Dabakhane, İsmetiye,
Kavaklıbağ, Yenihamam, Cirikpınar, Salköprü). Neighbourhoods with more severe damage also lost
more buildings by 2026 (Spearman ρ = 0.61). See [method](docs/sprints/sprint-00-20.md) and
[checklist](docs/sprints/sprint-00-20-checklist.md).

## Sprint 00-21 — New dashboard

`dashboard.py` has a dark theme, a left menu, KPI cards, a 2022/2023/2026 period selector and
data-source badges on every page. Earlier pages live as sub-tabs under seven menu headings. Every
home-page number is computed from committed outputs: 46,563 official records, the class shares,
district split and building counts. The model card reports the spatial-split macro-F1 next to
the dummy baseline.

```bash
uv run python scripts/20_prepare_dashboard_overview.py
uv run python -m streamlit run dashboard.py
```

See [design notes](docs/sprints/sprint-00-21.md) and [checklist](docs/sprints/sprint-00-21-checklist.md).

## Sprint 00-22 — Interactive map and time panel

`src/earthquake_damage/interactive_map.py` adds **Harita Analizi → İnteraktif Harita**:
satellite, street or dark basemaps; ten toggleable GIS layers filtered by the 2022/2023/2026
period; neighbourhood focus; side-by-side period or truth-vs-prediction maps; and a building
panel for any EMSR648 polygon. EMSR648 polygons are built-up areas (median 5,111 m²), so the panel
counts the OSM buildings inside each one and how many were removed by 2026, rather than forcing
a one-to-one match.

```bash
uv run python scripts/21_prepare_interactive_map.py
```

See [notes](docs/sprints/sprint-00-22.md) and [checklist](docs/sprints/sprint-00-22-checklist.md).

## Sprint 00-23 — Reporting and downloads

`src/earthquake_damage/reporting.py` builds neighbourhood, building, model-performance and
data-quality reports. Each exports to CSV, Excel, PNG and PDF from the dashboard's
**Rapor & İndirme** page or the command line. The model report recomputes the random-forest
confusion matrix on the exact Sprint 00-16 spatial split (macro-F1 0.2388, identical). It shows
that no minority damage class is recovered.

```bash
uv run python scripts/22_generate_reports.py
```

See [notes](docs/sprints/sprint-00-23.md) and [checklist](docs/sprints/sprint-00-23-checklist.md).

## Sprint 00-24 — Validation and demo (V4)

Adds GIS quality tests on every committed layer:

- WGS84, valid and non-empty geometry, inside a Malatya envelope
- neighbourhood topology without material overlaps
- identical neighbourhood identities and the 46,563 official record total across sprints
- report and manifest checksums matching the committed files
- consistent hot-spot classes

A cross-platform `scripts/demo_check.py` and compile checks for every script complete the
suite. Uncertainties are consolidated in [limitations](docs/limitations.md), setup and the demo
script are in [demo](docs/demo.md), and results are in the [V4 final report](docs/final-report.md).
See [checklist](docs/sprints/sprint-00-24-checklist.md).
