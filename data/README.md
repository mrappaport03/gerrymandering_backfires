# Data Documentation

## Data Sources

### Election Results
- **2020 Presidential Election:** Dave's Redistricting (DRA 2020)
- **2024 Presidential Election:** [The Downballot — Presidential Results by Congressional District](https://www.the-downballot.com/p/the-downballots-calculations-of-presidential)
  - [Original Data Spreadsheet](https://docs.google.com/spreadsheets/d/1eZfaFI-c-PFOoKx1-zZA2MP0_dxRq_LVK0re3BOQqy0/edit?gid=620838163#gid=620838163)
- **2026 Congressional Election:** [Polling Desk](https://polling-desk.com/press)

### Demographic Data
- **U.S. Census Bureau:** American Community Survey (ACS)

### Geographic Data
- **Congressional District Boundaries:** [U.S. Census Bureau — 2026 TIGER/Line Shapefiles](https://www2.census.gov/geo/tiger/TIGER2026/CD/)
- **Land and Lake Boundaries:** [Natural Earth](https://www.naturalearthdata.com/), 1:10m resolution

### Research and Background
- **New America:** [The History of Gerrymandering in America](https://www.newamerica.org/insights/what-we-know-about-redistricting-and-redistricting-reform/where-we-have-been-the-history-of-gerrymandering-in-america/)

## Raw Data
The `raw/` directory contains original datasets obtained from
external sources before data cleaning and processing.

- `election_results/` — Presidential and congressional election results.
- `demographics/` — Demographic data obtained from the Census Bureau.
- `congressional_boundaries/` — Congressional district geographic boundaries.
- `ne_10m_land/` — Natural Earth land shapefiles.
- `ne_10m_lakes/` — Natural Earth lake shapefiles.

## Processed Data
| File | Description |
|---|---|
| `census_data.csv` | Processed Census demographic data |
| `demographics.csv` | District-level demographic data |
| `district_geo.csv.gz` | Congressional district geographic data |
| `house_2026_district_results.csv` | 2026 congressional election results |
| `pres_2020_district_results.csv` | 2020 presidential results by congressional district |
| `pres_2024_district_results.csv` | 2024 presidential results by congressional district |
| `alabama_pres_2024.geojson` | Alabama geographic and election data |
| `complete_merged.csv.gz` | Merged electoral, demographic, and geographic data |
| `feature_eng_df.csv.gz` | Feature-engineered dataset used for analysis |

## Feature Engineering
The `processed/feature/` directory contains datasets organized
into three feature categories:

- `electoral_feature.csv` — Electoral and partisan characteristics.
- `demographics_feature.csv` — Demographic characteristics.
- `district_geo_feature.csv.gz` — Geographic characteristics.

## Large and Compressed Datasets

Several processed datasets are stored in gzip-compressed
format (.csv.gz) to reduce repository size.

The original 2024 precinct-level TopoJSON dataset
(approximately 610 MB uncompressed) is not included
due to its size.

- **Source:** The New York Times
- **Documentation:** [2024 Presidential Precinct Data](https://github.com/nytimes/presidential-precinct-map-2024)
- **Download:** [National TopoJSON Dataset](https://int.nyt.com/newsgraphics/elections/map-data/2024/national/precincts-with-results.topojson.gz)
- **Destination:** `data/raw/election_results/pres_2024/`

Decompress the downloaded file before running the
relevant data processing notebooks.

## Reproduction Instructions
Data collection, cleaning, feature engineering, and analytical
methods are documented in the notebooks located in the
`technical/` directory.

Decompress the `.csv.gz` files before running notebooks
that reference the original CSV filenames. Alternatively,
pandas can read compressed CSV files directly by updating
the relevant file paths.