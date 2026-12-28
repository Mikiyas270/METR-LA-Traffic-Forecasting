# METR-LA Traffic Forecasting

EGN 2203 — Introduction to Data Science, Group 3.

A supervised regression project forecasting freeway speeds 15 minutes ahead at eight Los Angeles METR-LA detectors using five-minute historical speed readings, March–June 2012. The study compares persistence, linear regression and a pooled random forest, with a chronological train/validation/test split. The original version 2 notebook reported a June random-forest MAE of 3.37 mph versus 3.78 mph for persistence. Those results apply only to eligible forecasts at the selected detectors; severe congestion has different error behavior.

## Run the project

1. Use Python 3.12 and install dependencies:
   ```bash
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS/WSL: source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```
2. Obtain the two source CSVs as described in [data/README.md](data/README.md).
3. Start JupyterLab from the repository root (`python -m jupyterlab`). Open each notebook and **Run All** in order, using the same environment:
   - `notebooks/01_data_analysis.ipynb` — cleaning, exploratory analysis and statistical testing.
   - `notebooks/02_machine_learning.ipynb` — lag features, chronological splits, model selection and feature importance.
   - `notebooks/03_model_evaluation.ipynb` — predictions, performance and error diagnostics.
4. The [results handoff](results/README.md) documents intermediate artifacts. No raw or derived data are committed.

The notebook in `reference/` preserves the byte-identical original version 2 project for provenance. Do not use it in place of the three-stage execution order. The original expects its data beside it or in a `data/` directory relative to the working directory; run that reference from the repository root if needed.

## Reproducibility check

The three split notebooks were executed in sequence using a local Python 3.13.15 environment (pandas 3.1.0, NumPy 2.5.4, SciPy 1.18.1, scikit-learn 1.9.1, matplotlib 3.11.2). The pipeline reproduced the source's 34,272 timestamps, eight target sites, 53,460 June test forecasts, -13.32 mph paired difference, selected Calendar feature group and forest depth 18, and test MAE values of 3.776 / 3.708 / 3.366 mph for persistence / linear regression / forest. The source environment is pinned in `requirements.txt`; the newer validation environment can yield small numerical differences (e.g., May forest RMSE 5.856 instead of 5.857 mph).

## Sources

- [METR-LA CSV, Semin Kwak (Zenodo)](https://zenodo.org/records/5146275)
- [DCRNN, Li et al. (ICLR 2018)](https://github.com/liyaguang/DCRNN)

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch responsibilities and review requirements.
