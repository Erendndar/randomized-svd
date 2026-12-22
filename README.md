# Randomized SVD vs. Classical SVD

**Author:** Mehmet Eren Dündar

## Description
This project compares randomized SVD with classical SVD for low-rank
matrix approximation, in accuracy and runtime. `RUNME.ipynb` contains
all the code and generates every figure and number in the report.

## Requirements
Python 3.14 and the packages in `requirements.txt`.

## How to run
```bash
git clone https://github.com/Erendndar/randomized-svd.git
cd randomized-svd
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --output RUNME_executed.ipynb RUNME.ipynb
```
Or open `RUNME.ipynb` in VS Code and choose Restart, then Run All.
It should take about a minute or less.

## Outputs
- `fig1_...pdf` to `fig8_...pdf`: Figures 1 to 8 in the report
- `runtime_results.csv`, `accuracy_trials.csv`, `parameter_trials.csv`

## Data and seeds
No external data is used. Test matrices are generated in the notebook
(seed 42). Other seeds: 0-99 (Figure 3), 100-109 (accuracy and
parameter experiments), 123 (runtime).

## Computing environment
Runtimes were measured on: MacBook Pro (14-inch), Apple M5, 24 GB memory, macOS Tahoe 26.6.
Each time is the median of five runs after a warm-up. Runtimes differ
between machines; the errors agree up to rounding.