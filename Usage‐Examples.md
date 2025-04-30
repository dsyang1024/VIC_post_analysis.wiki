# Usage Examples

Below are common usage patterns for running the post-analysis scripts in the VIC model framework.

---

## 🟢 Basic Use Cases

### Run Both Route and Lake Analyses
```bash
python post_analysis.py -r -l
```

### Refresh Result Folders and Run Routing Only
```bash
python post_analysis.py 1 -r
```

### Analyze a Specific Lake Grid
```bash
python post_analysis.py -l l=96044
```

### Analyze Multiple Specific Lake Grids
```bash
python post_analysis.py -l l=96044,82218
```

### Specify Time Range for Analysis (e.g., 2006–2015)
```bash
python post_analysis.py -r t=2006-2015
```

### Sub-daily Routing Output (e.g., hourly)
```bash
python post_analysis.py -r ts=1
```

---

## 🧠 Notes
- Grid IDs are matched using the soil file.
- Output is written to scenario-specific folders.
- Use `-r` and `-l` flags independently or together.

---