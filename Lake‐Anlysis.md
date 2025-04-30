# Lake Analysis

This page details all the lake-based post-analysis features in the VIC model toolkit, focusing on lake depth, fluxes, and seasonal behaviors.

---

## 🔍 Key Functions
### `lake_depth_boxplot()`
Creates monthly boxplots of lake depth for each scenario.
- Input: lake output files
- Output: `.png` plots saved per lake + summary figure

### `lake_depth_scplot()`
Creates scatter plots between lake depth and cumulative precipitation:
- Merges forcing data with lake outputs
- Highlights depth vs. antecedent precipitation

### `lake_timeseries_plot()`
Generates time series of lake depth:
- Year-by-year plots across all scenarios
- Includes precipitation bars for context

### `lake_hydrology_timeseries_plot()`
Hydrology component analysis:
- Plots fluxes like baseflow in/out, runoff, channel flow, evaporation
- Supports computation of lake dynamics (net balance)

### `map_lake()`
(Optional) Maps average runoff/baseflow for all lake grids:
- Requires coordinate extraction
- Uses `geopandas` and shapefiles

---

## 📂 Output Directories
| Output Type               | Folder Path                             |
|---------------------------|------------------------------------------|
| Boxplots                  | `./lake_boxplot/<lake>/`                |
| Depth vs. Precipitation   | `./lake_antpcp_scplot/<lake>/`          |
| Depth Time Series         | `./lake_timeseries/<lake>/`             |
| Hydrology Time Series     | `./lake_hydrology_timeseries/<lake>/`   |
| Geographic Mapping        | `./map/`                                 |

---

## 🧠 Tips
- Grid numbers (e.g., `96044`) are mapped to coordinates via the soil file
- Default start/end year comes from `../GLOBALFILES/global_<scenario>.txt`
- Enable map-based summaries by installing `geopandas`

---

Return to [Home](./Home)