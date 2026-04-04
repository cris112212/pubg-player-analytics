# PUBG Player Analytics — Landing Zone Analysis from Game Telemetry

A data science project that analyses PUBG (PlayerUnknown's Battlegrounds) player telemetry to map where players land on drop, identify hotspot clusters, and correlate landing patterns with terrain features (roads and buildings).

Developed in collaboration with **Ubisoft Gaudron** as part of a research and innovation project.

---

## Problem Statement

Understanding where players land at the start of a match is critical for:
- **Game design** — identifying overcrowded or underused map zones
- **Balance** — tuning loot distribution and zone dynamics
- **Analytics** — building data-driven insight into player behaviour

PUBG records detailed telemetry for every match as JSON event logs. This project builds a pipeline from raw telemetry to actionable landing-zone insights.

---

## Methodology

```
Raw JSON telemetry  ──►  01_data_extraction  ──►  landing_coordinates.csv
                                                          │
                         02_eda              ◄─────────────┤
                         03_map_segmentation ◄─────────────┤
                         04_clustering       ◄─────────────┘
```

| Notebook | What it does |
|----------|-------------|
| `01_data_extraction.ipynb` | Parses raw PUBG replay JSON files. Detects the exact moment each player crosses the altitude threshold (z = 150 000 units) and records their landing coordinate. |
| `02_eda.ipynb` | Exploratory visualisation: player path heatmaps, coordinate distributions, overlay on the game map. |
| `03_map_segmentation.ipynb` | Computer vision on the game map: extracts building footprints and road networks using colour-based segmentation. Creates a grid-based terrain feature matrix. |
| `04_clustering_analysis.ipynb` | K-Means clustering of landing coordinates to identify hotspot zones. Spatial statistics, density estimation (KDE), and correlation of landing frequency with terrain features (proximity to roads/buildings). |

---

## Key Findings

- Landing coordinates cluster into **distinct hotspots** corresponding to named locations on the map (high-loot buildings, roads, and open fields).
- Players disproportionately prefer **building-dense areas**, suggesting loot availability dominates drop-zone choice over tactical positioning.
- The new map variant shows different landing patterns, with more dispersed clusters — consistent with different map geometry.

---

## Data

| File | Description | Size |
|------|-------------|------|
| `data/landing_coordinates.csv` | Miramar map — final landing positions for all players across all games | 5.9 MB |
| `data/landing_coordinates_new_map.csv` | New map variant — same format | 1.2 MB |

The raw JSON replay files are not included (proprietary, multi-GB). The CSVs above are the processed output of `01_data_extraction.ipynb` run on those files.

**Columns:** `x`, `y`, `z`, `player_name`

---

## Map Images

| File | Description |
|------|-------------|
| `images/miramar_map.jpg` | Full game map reference |
| `images/buildings.png` | Building footprints extracted via CV |
| `images/roads.png` | Road network extracted via CV |
| `images/grid_10x10_map.png` | 10×10 grid overlay used for zone analysis |
| `images/buildings_new_map.png` | Buildings — new map variant |
| `images/roads_new_map.png` | Roads — new map variant |

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Open notebooks in order: `01_data_extraction` → `02_eda` → `03_map_segmentation` → `04_clustering_analysis`.

> **Note:** `01_data_extraction.ipynb` expects raw PUBG JSON telemetry files in a `json_files/` directory. Skip to `02_eda` if you only have the pre-processed CSVs.

---

## Tech Stack

- **Python** — Pandas, NumPy, SciPy, statsmodels
- **Machine learning** — scikit-learn (K-Means, IsolationForest, PCA, LinearRegression)
- **Computer vision** — Pillow (colour-based map segmentation)
- **Visualisation** — Matplotlib, Seaborn, spatial heatmaps

---

## Background

Developed for the **Research Project / Innovation / Engineering English** course (3rd year, LMATE). The project was proposed and supervised by Ubisoft Gaudron, who provided the PUBG telemetry dataset.