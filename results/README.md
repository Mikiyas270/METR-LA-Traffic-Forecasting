# Generated handoff files

Run the notebooks in sequence. All outputs here are regenerated and ignored by Git.

| Stage | Files | Contract |
| --- | --- | --- |
| 01 | `cleaned_speeds.csv`, `sensor_metadata.json` | Complete five-minute timeline; one column per required detector; invalid readings blank; ordered target sensors and nearest neighbors. |
| 02 | `forecast_predictions.csv`, `model_metadata.json` | One row per eligible issue timestamp and sensor; target time, true speed, observed current speed, split, and the three predictions; selected features, depth and split counts. |
| 03 | Notebook tables and figures | Fixed-model metrics and diagnostics calculated from Stage 2; no model refitting. |
