# Capacity Expansion Planning for the IEEE 39-Bus System

This repository provides `Capacity39_final.ipynb`, a Jupyter notebook for generation, battery storage, and transmission capacity expansion planning using the IEEE 39-bus system.

## Overview

The notebook imports a MATPOWER case through pandapower, constructs a PyPSA network, and optimizes investment and hourly operation over 8,760 hours. It includes conventional generation, solar PV, battery storage, and transmission line expansion.

The supplied configuration imposes a 50% solar capacity share on the generator investment variables used in the custom constraint. Storage is excluded from that share. This is a capacity-based constraint, not an annual solar energy target. A separate constraint maintains battery state of charge at or above 20% of installed energy capacity.

This notebook covers the capacity expansion stage only. It does not implement virtual inertia allocation, droop allocation, or time-domain frequency stability validation.

## Framework

![Capacity expansion planning and frequency stability evaluation framework](expansion_framework.png)

The figure shows the broader study framework: target-year load, solar generation, and penetration constraints inform generation and transmission expansion planning. The resulting capacities support virtual inertia and droop evaluation, followed by dynamic simulation for peak-load validation. The supplied notebook implements the capacity expansion planning stage.

## Required Files

Place the following files in the working directory from which Jupyter is launched:

| File | Description |
| --- | --- |
| `Capacity39_final.ipynb` | Capacity expansion model, optimization, plots, and result exports. |
| `expansion_framework.png` | Framework figure; keep beside this README for image rendering. |
| `case39.mat` | MATPOWER case containing the structure `ans`, as expected by the notebook. |
| `hourly_solar_gen.xlsx` | Solar input workbook with sheets `hourly_solar_gen` and `Solar_limits`. |
| `system_hourly_load_fixed.csv` | Hourly load scaling profile containing the column `load_timeseries`. |

The `hourly_solar_gen` sheet must contain the column `PV_timeseries`. The notebook reads PV capacity limits from the first row of `Solar_limits`; its columns must match the PV identifiers used by the model. Supply at least 8,760 hourly entries for both load and PV profiles.

## Requirements

| Package or software | Purpose |
| --- | --- |
| Python and Jupyter Notebook | Runs the notebook. |
| PyPSA | Builds and solves the capacity expansion model. |
| pandapower | Imports and processes the MATPOWER network. |
| NumPy, pandas, and SciPy | Processes network data and time series. |
| Matplotlib | Displays load, PV, and result plots. |
| openpyxl | Reads the Excel workbook. |
| Gurobi and gurobipy | Solves the optimization problem; requires a valid Gurobi license. |

The notebook uses `pypsa.optimization.compat` functions, including `get_var`, `linexpr`, and `define_constraints`. Use a PyPSA version that provides these functions, or adapt the custom constraints to your installed version. Tested package versions are not specified in the supplied notebook.

## Installation

Install the Python dependencies in your environment:

```bash
python -m pip install notebook numpy pandas scipy matplotlib openpyxl pypsa pandapower gurobipy
```

Configure a valid Gurobi license before running the optimization. Check that your installed PyPSA version supports the compatibility functions listed above.

## Usage

1. Place the notebook and required inputs in the same working directory.
2. Update the result-export path in the notebook. Replace the existing Windows-specific `output_dir` assignment with:

   ```python
   output_dir = os.path.join(os.getcwd(), "cap_results", "50")
   os.makedirs(output_dir, exist_ok=True)
   ```

3. Launch Jupyter from that directory:

   ```bash
   jupyter notebook Capacity39_final.ipynb
   ```

4. Select the Python environment containing the dependencies and run the cells in order.
5. Check the solver status and termination condition before interpreting or exporting results.

The notebook creates hourly snapshots for the year 2030. It uses Gurobi with `MIPGap = 0.01` and `TimeLimit = 36000` seconds (10 hours). The gap setting is a solver tolerance, not a guarantee of the final solution quality.

To change the solar capacity share, modify `pen = 0.5` in `fix_solar_penetration`. Update the output folder and filename suffixes to match the new scenario. Technology costs, capacity bounds, storage settings, and network assumptions are defined in the notebook and can be adjusted before solving.

## Outputs

The notebook exports the following CSV files to `output_dir`:

| File | Description |
| --- | --- |
| `optimal_capacities_50.csv` | Optimized generation and storage capacities. |
| `pre-installed_capacity_all_units_50.csv` | Report of pre-installed capacities. |
| `generator_dispatch_timeseries_50.csv` | Hourly generator dispatch. |
| `storage_dispatch_timeseries_50.csv` | Hourly storage dispatch. |
| `storage_soc_timeseries_50.csv` | Hourly battery state of charge. |
| `line_flows_timeseries_50.csv` | Hourly line flows. |
| `dispatch_by_carrier_50.csv` | Dispatch aggregated by carrier. |
| `line_expansion_individual_50.csv` | Individual line capacity expansion results. |
| `line_expansion_total_50.csv` | Total transmission capacity expansion. |
| `cost_summary_by_carrier_50.csv` | Cost summary by carrier. |

Plots are displayed within the notebook.

## Related Paper

P. Basnet and X. Fang, “Frequency Stability Constrained Capacity Expansion Planning through Virtual Inertia and Droop Capacities Allocation of IBRs,” *2026 IEEE/PES Transmission and Distribution Conference and Exposition (T&D)*, 2026. DOI: [10.1109/TD48022.2026.11562562](https://doi.org/10.1109/TD48022.2026.11562562).

The paper describes the broader planning and frequency stability framework; this repository documents only the supplied capacity expansion code.

```bibtex
@inproceedings{Basnet2026Capacity,
  author    = {Basnet, Prasant and Fang, Xin},
  title     = {Frequency Stability Constrained Capacity Expansion Planning through Virtual Inertia and Droop Capacities Allocation of {IBRs}},
  booktitle = {2026 IEEE/PES Transmission and Distribution Conference and Exposition (T\&D)},
  year      = {2026},
  doi       = {10.1109/TD48022.2026.11562562}
}
```
