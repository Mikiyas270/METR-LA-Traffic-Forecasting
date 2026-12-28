# METR-LA input data

Obtain the exact inputs used by the original project:

- `METR-LA.csv`: [METR-LA CSV on Zenodo (Semin Kwak), record 5146275](https://zenodo.org/records/5146275).
- `graph_sensor_locations.csv`: [DCRNN repository (Li et al., ICLR 2018)](https://github.com/liyaguang/DCRNN), under `data/sensor_graph/`.

Place both files in this folder using those exact filenames. The CSV should contain timestamps in the first column and the 207 detector IDs as the remaining column headers. The coordinates CSV should contain `sensor_id`, `latitude`, and `longitude`. The optional `METR-LA_cleaned_subset.csv` is checked against the freshly cleaned inputs if present; it is not required for the pipeline.

The source datasets and derived data are intentionally ignored by Git; obtain the source files from the original publishers or use the team’s existing local copies. Check their terms before redistributing.
