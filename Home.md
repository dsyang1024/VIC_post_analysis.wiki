# VIC Model Post Analysis - Wiki Home

Welcome to the **Post Analysis Toolkit** for the VIC Model. This wiki provides detailed documentation on using and customizing the post-processing scripts for multi-scenario hydrological analysis.

---

## 📁 Overview
This toolkit allows users to:
- Run **routed discharge validation and comparison**
- Conduct **individual lake analysis** with visualizations
- Compare scenarios across various timeframes

The tools assume a VIC model output structure and support both daily and hourly simulations.

---

## 📂 Modules
### `post_analysis.py`
Main controller script that:
- Handles CLI arguments
- Delegates routing and lake analysis
- Sets up scenario and default analysis config

### `post_analysis_variable.py`
Handles:
- Argument parsing
- Scenario list generation
- Reading global files for start/end years and timesteps

### `post_analysis_route.py`
Responsible for routed output analysis:
- `sim_vali`: Discharge validation
- `get_FDC`: Flow duration curves
- `hydrograph_plot`: Peak flow hydrographs
- `flow_compare`: Discharge scenario comparisons

### `post_analysis_lake.py`
Handles lake analysis including:
- Boxplots, scatter plots
- Yearly depth time series
- Hydrology component plots
- Optional map generation

---

## 📌 Usage Examples
```bash
python post_analysis.py -r -l
python post_analysis.py 1 -r
python post_analysis.py -l l=96044,82218
python post_analysis.py -r t=2006-2015 ts=3
```

---

## 📋 Parameters & Flags
| Flag            | Description                              |
|-----------------|------------------------------------------|
| `-r`            | Route discharge analysis                 |
| `-l`            | Lake grid analysis                       |
| `1` / `0`       | Refresh output folders (1 = true)        |
| `l=96044,...`   | Target specific lake grid codes          |
| `ts=3`          | Output timestep in hours                 |
| `t=YYYY-YYYY`   | Set time of interest                     |
| `-h`, `help`    | Show help instructions                   |
| `-g`            | Apply growing season filter (optional)   |

---

## 📂 Folder Structure
```
Root/
├── FORCINGS/
├── GLOBALFILES/
├── INPUTS/
│   └── withdrawals.txt
├── OUTPUTS/
├── OUTPUTS_ROUTED/
├── SCENARIOS/
│   ├── OUTPUTS_1/
│   ├── OUTPUTS_ROUTED_1/
...
```

---

## 📦 Output Locations
| Analysis                   | Output Folder                        |
|----------------------------|--------------------------------------|
| Discharge validation       | `./discharge_validation/<route>`    |
| FDC graph                  | `./FDC/<route>`                     |
| Hydrograph comparison      | `./hydrographs/<route>`             |
| Discharge comparisons      | `./discharge_compare/<route>`       |
| Lake boxplots              | `./lake_boxplot/<lake>`             |
| Lake precipitation scatter | `./lake_antpcp_scplot/<lake>`      |
| Lake time series           | `./lake_timeseries/<lake>`         |
| Lake hydrology plots       | `./lake_hydrology_timeseries/<lake>`|
| Lake grid map              | `./map/`                             |

---

## 👤 Author
Created by **DK**, 2025.