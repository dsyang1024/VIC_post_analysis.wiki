# CLI Reference

This page lists all command-line flags supported by the `post_analysis.py` script.

---

## 🏁 Supported Flags

| Flag             | Description                                       |
|------------------|---------------------------------------------------|
| `-r`             | Run route analysis                                |
| `-l`             | Run lake analysis                                 |
| `1` / `0`        | Refresh result folders                            |
| `l=96044`        | Specific lake grid (comma-separated for multiple) |
| `l=all`          | Analyze all lake grids in soil file               |
| `ts=3`           | Timestep in hours (e.g., 3 = 3-hour intervals)    |
| `t=2006-2015`    | Set custom analysis window                        |
| `-g`             | Filter to growing season (April–October)          |
| `-c`             | Check SLURM job logs                              |
| `-h`, `help`     | Print help block                                  |

---

## 🧠 Notes
- Flags are case-sensitive.
- `default_scenario` controls baseline comparisons.
- Lake and route flags are independent and can be combined.

---