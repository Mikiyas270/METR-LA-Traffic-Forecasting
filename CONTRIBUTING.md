# Collaboration workflow

Three team members work in the same repository as collaborators. Proposed branch ownership:

| Owner | Branch | Notebook | Responsibility |
| --- | --- | --- | --- |
| @ezanadinku | `data-analysis` | `01_data_analysis.ipynb` | Source data, sensor selection, cleaning, EDA and congestion test |
| @Mikiyas270 | `machine-learning` | `02_machine_learning.ipynb` | Features, chronological splits, model training, tuning and interpretation |
| @Simachew638 | `model-evaluation` | `03_model_evaluation.ipynb` | Fixed predictions, metrics, error diagnostics and engineering conclusion |

For the initial shared commit, add only README, CONTRIBUTING, requirements, .gitignore and data/results instructions. Keep the local prepared notebooks out of that initial commit. Each member should review, understand, test, and improve their assigned notebook, and commit their actual contribution under their own GitHub identity. This responsibility table is a proposed assignment, not a historical authorship claim. The split is prepared with AI assistance from the existing group notebook.

After invitation acceptance, clone the shared repository. For each stage, branch from the latest `main`, add the assigned notebook, and submit a pull request. Merge in pipeline order after cross-review. After a PR is merged, update local `main` with `git pull --ff-only`. Do not force-push or add the large input CSVs.

The original reference notebook can be added after the three stages are merged as a provenance snapshot; credit the group collectively, not retroactively as individual authors. Do not publish course materials or data without permission.
