# AIC354 Lab: Reproduction of Hussain et al. (2025), Scientific Reports 15:16124

Ahmed Mohsin Nazir · FA24-BCS-143

Reproduces the comparison of 11 regression models for predicting EV charging-session energy (kWh)
on the City of Boulder "Electric Vehicle Charging Station Data" (CC0, 148,136 rows).

## How to run (Google Colab, CPU is enough)
1. Open `AIC354_Lab4_Reproduction.ipynb` in Colab.
2. (Optional, recommended) mount Google Drive in a first cell and set `OUT_DIR` in the config cell
   to a Drive folder, so results survive a runtime reset.
3. Run all cells top to bottom. Upload the Boulder CSV when asked (or place it in `/content`).
4. Outputs (CSV files, logs, figures, `reproduction_outputs.zip`) are written to `OUT_DIR`.

Expected run time on a free CPU runtime: about 1.5-2 hours in total
(main run ≈ 15-25 min, mostly SVR ≈ 13 min; 10-seed loop ≈ 30-40 min; extra checks ≈ 10 min).
Set `QUICK_TEST=True` in the config for a 1-minute smoke test (not for reporting).

## Settings (all in the config cell)
Seed 42 (main run), seeds 0-9 (repeats), 80/20 random split, library-default hyperparameters,
UNSCALED inputs (`SCALE_INPUTS=False`), GPR trained on 3,000 rows, NRMSE = RMSE / range of the test target.

## Outputs
`metrics.csv` (seed 42), `metrics_runs.csv` and `metrics_summary.csv` (10 seeds), `comparison_reported_vs_reproduced.csv`,
`feature_importance.csv`, `extra_random_vs_chrono.csv`, `extra_dedup_random_split.csv`, `data_check.log`, `checksum.txt`,
`config.json`, `environment.json`, `requirements.txt`, `figures/` (one PNG per model, feature importance, model comparison).

## Deviations from the paper (the paper gives no hyperparameters, seed or code)
- GPR: noise term (WhiteKernel) added for numerical stability and scored on the full test set; a plain default GPR on
  1,000 test rows is reported separately as "GPR (paper-style)". Neither equals the paper's R2 = 0.202.
- SVR is a single run (excluded from the 10-seed loop because it is slow).
- MLP on unscaled inputs is unstable across seeds; report the median and range, not the mean.

## Extra experiments (not part of the reproduction)
Table 3 consistency check, duplicate-record check, chronological split, and a split after removing repeated records.

## Dataset
City of Boulder, Colorado: Electric Vehicle Charging Station Data (CC0 1.0, public, no registration).
- Dataset page: https://open-data.bouldercolorado.gov/datasets/95992b3938be4622b07f0b05eba95d4c_0/explore
- Data dictionary: https://webappsprod.bouldercolorado.gov/opendata/ev_datadictionary.csv
- The CSV is not stored in this repo. The version used here has 148,136 rows and 17 columns,
  SHA-256 `f1f620bb616fa6c0f9382c214c90d491fd1ac085373ffd37643008ae6fe6869a` (see `logs/checksum.txt`).

## Repo layout
Results, logs and figures are sorted into `results/`, `logs/` and `figures/`. The notebook itself writes all of them
into a single `OUT_DIR`.

## Headline results (seed 42)
Nine of eleven models match the paper's Table 3 within 0.0012 in R2 (Extra Trees: R2 0.9596 vs 0.9592, MAE 0.5876 vs 0.5888).
The paper's GPR row could not be reproduced, and MLP matches only at seed 42 (unstable across seeds).
See `results/comparison_reported_vs_reproduced.csv`.

## Note on the saved outputs
`AIC354_Lab4_Reproduction.ipynb` includes the outputs of the original Colab session. The first full pass used standardised inputs;
KNN, Ridge, Lasso and MLP (and SVR, run separately) were then re-run with unscaled inputs, which match the paper. The final
numbers in `results/` are the unscaled ones.
