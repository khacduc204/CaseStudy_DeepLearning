# Agent Notes

Use these project notes to stay productive and avoid re-discovering basics.

## Quick Start
- Install dependencies: `pip install -r requirements.txt`.
- Run the main workflow: open `notebooks/fault_prediction_pipeline_full.ipynb` and execute cells top-to-bottom.

## Data and Outputs
- Input data lives in `dataset/PROMISE-backup/bug-data/` (see `dataset/PROMISE-backup/README.md`).
- Generated artifacts are written to `outputs/plots/`, `outputs/models/`, and `outputs/results/`.

## Project Conventions
- Keep dataset CSVs in the PROMISE naming/style shown in `dataset/PROMISE-backup/bug-data/`.
- The notebook handles column normalization and target detection; avoid hard-coding column names in new code unless required.
