# Household Appliance Energy Prediction

CSCI 3052U · Andy Lopez, Hasan Nawaz, and Eliseo Marinez

## Project Summary

We estimate household appliance energy use in watt-hours (Wh) for each 10-minute interval using sensor readings from that interval. We compare k-nearest neighbours, a decision tree, a random forest, and quadratic ridge regression against mean and median baselines. The median baseline had the lowest overall test MAE at 43.26 Wh, and every method underestimated all 107 high-use test intervals.

## Environment Setup

Use **Python 3.12** for the setup below. The original Milestone 5 run used Windows 11 on a 64-bit Intel system with Python 3.14.8. A separate check on 64-bit Linux with Python 3.12.16 refit the selected models from the saved tuning scores and reproduced the main results and peak-error tables. The original package versions and run details are in the [experiment log](tuning_results/experiment_log.json).

Run the commands from the repository root.

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name appliance-energy
```

**Linux or macOS**

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python -m ipykernel install --sys-prefix --name appliance-energy
```

## Data Setup

The [UCI Appliances Energy Prediction dataset](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction) was contributed by Luis Candanedo and is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Use the included [`energydata_complete.csv`](energydata_complete.csv) in the same directory as `MachineLearningProject.ipynb`. If you need a fresh copy, download the dataset from UCI and extract `energydata_complete.csv` into the repository root. The notebook sorts the readings by timestamp and creates the hour and day-of-week features.

## Main Result Regeneration

Run the full notebook from the repository root. It uses a chronological 70/15/15 train, validation, and test split. It tunes models with five expanding-window folds on the training portion and uses random seed `42` for the decision tree and random forest. It then refits the selected models on training plus validation and evaluates them on the same test block as the baselines.

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute MachineLearningProject.ipynb --output Reproduced_Results.ipynb --ExecutePreprocessor.kernel_name=appliance-energy --ExecutePreprocessor.timeout=1800
```

**Linux or macOS**

```bash
./.venv/bin/python -m nbconvert --to notebook --execute MachineLearningProject.ipynb --output Reproduced_Results.ipynb --ExecutePreprocessor.kernel_name=appliance-energy --ExecutePreprocessor.timeout=1800
```

Allow roughly **10–20 minutes** for the full notebook, depending on hardware. The logged tuning sweep took about **5 minutes** on the original machine, with extra time needed for the baseline runs, ablation, and plots.

| Output | Path |
|---|---|
| Main results table | `tuning_results/main_results.csv` |
| Main figure comparing training and test MAE for selected models | `tuning_results/selected_train_vs_test.png` |
| High-use test errors | `tuning_results/test_peak_metrics.csv` |
| Feature ablation summary | `tuning_results/ablation_summary.csv` |
| Experiment settings and environment | `tuning_results/experiment_log.json` |
| Executed notebook | `Reproduced_Results.ipynb` |

## Expected Output

Compare the regenerated `tuning_results/main_results.csv` with the reference values below. MAE and RMSE are in watt-hours, and lower values indicate smaller errors.

| Model | Test MAE (Wh) | Test RMSE (Wh) |
|---|---:|---:|
| k-Nearest Neighbours | 68.59 | 95.41 |
| Random Forest | 48.19 | 87.30 |
| Quadratic Ridge | 50.77 | 84.94 |
| Decision Tree | 48.24 | 87.31 |
| Mean Baseline | 52.40 | 90.88 |
| Median Baseline | 43.26 | 98.09 |

The [Milestone 5 results write-up](Milestone_5_Results.md) explains the model comparison, variability across folds, peak errors, and feature ablation.
