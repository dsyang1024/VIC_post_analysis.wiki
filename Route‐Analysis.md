# Route Analysis

This page provides detailed documentation for all routed discharge analysis functionality available in the VIC post-processing toolkit.

---

## 🔍 Key Functions

### `sim_vali()`
Validates routed output against observed discharge:
- Reads USGS-style observed files
- Converts cfs to cms
- Calculates: R², NSE, RMSE, KGE, PBIAS
- Saves scatter and timeseries plots

### `get_FDC()`
- Generates Flow Duration Curve
- Highlights exceedance percentiles (10, 40, 60, 90%)
- Outputs log-scaled FDC comparison plots

### `hydrograph_plot()`
- Identifies peak flow dates
- Generates event-centered hydrograph plots for each scenario
- Includes lag-based cross-correlation (`xcorr()`)

### `flow_compare()`
- Compares default vs others for flow magnitudes
- Plots year/monthly average, max, and min discharge
- Optional flow-type breakdown: high, mid, low

---

## 📂 Output Folders

| Type              | Directory                            |
|-------------------|---------------------------------------|
| Validation        | `./discharge_validation/<route>/`     |
| FDC Graph         | `./FDC/<route>/`                      |
| Hydrographs       | `./hydrographs/<route>/`              |
| Comparisons       | `./discharge_compare/<route>/`        |

---

## 🧠 Tips

- Observed data must be placed under `../OBSERVED/`
- Default scenario is used for comparison and base FDC
- Use `ts=<hour>` for hourly outputs

---