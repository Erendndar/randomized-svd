Code, Data, and Results for "Randomized SVD vs. Classical SVD for
Low-Rank Matrix Approximation"
===========================================================================

This repository contains the code, data, and computed results for my final
project in Scientific Computing (MATH-GA.2043 / CSCI-CS.2112, Fall 2026).

The project studies randomized SVD for low-rank matrix approximation and
compares it with classical SVD. The goal is to see how accurate and fast
randomized SVD is, using matrices of different sizes.


## Dependencies and Installation

The code was tested on a 14-inch MacBook Pro with 24 GB of RAM and an
Apple M5 processor running macOS Tahoe version 26.6 with Python 3.14.6.
The required packages and their versions are listed in `requirements.txt`.

To install them, run:

```bash
git clone https://github.com/Erendndar/randomized-svd.git
cd randomized-svd
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```


## Getting Started

The notebook `RUNME.ipynb` reproduces all figures and numbers in the
report. Run it from the top level of the repository:

```bash
jupyter nbconvert --to notebook --execute --output RUNME_executed.ipynb RUNME.ipynb
```

Or open `RUNME.ipynb` in VS Code and choose Restart, then Run All.
It should take about a minute or less.

The notebook sections correspond to the following results:

* Section 2: small 3 x 2 example (Figures 1 to 4)
* Section 4.1: synthetic matrices with fast and slow decay (Figure 5)
* Section 4.2: runtime comparison (Figure 6, `runtime_results.csv`)
* Section 4.3: accuracy for different ranks (Figure 7,
  `accuracy_trials.csv`)
* Section 4.4: oversampling and power iterations (Figure 8,
  `parameter_trials.csv`)

The results are saved to the main folder. Existing results will be
overwritten.


## Data and Random Seeds

No external data is used. The test matrices are generated in the notebook
with seed 42. The other seeds are 0-99 (Figure 3), 100-109 (accuracy and
parameter experiments), and 123 (runtime).

Each runtime is the median of five runs after a warm-up run. Runtimes
depend on the computer, so they will differ from the report. The errors
are the same up to rounding.


## Author

Mehmet Eren Dündar
* affiliation: New York University (USA)