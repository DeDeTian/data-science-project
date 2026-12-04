# data-science-project
## 1. The problem or research question
This project investigates key data patterns through two main analyses:
- How do IQ score distributions and central tendencies compare across different test groups (Group A, B, C, and D)?
- What temporal trends and patterns can be identified in flight passenger volumes or surface temperature anomalies over time?

## 2. Dataset source and usage permissions
- **Datasets**: Includes `iq_scores.csv` and historical flight/temperature datasets.
- **Source**: Provided by the CISC7204 course materials and standard data science libraries (e.g., Seaborn built-in datasets and GISS Surface Temperature Analysis).
- **Permissions**: Utilized strictly for academic study and educational purposes.

## 3. Methods and tools used
- **Language**: Python
- **Libraries**: 
  - `pandas` for data loading, manipulation, and structural transformation.
  - `matplotlib` and `seaborn` for data visualization (such as box plots and customized heatmaps).
- **Techniques**: Group-based statistical comparison, custom color palettes, and axis styling (despining).

## 4. Key findings and one limitation
- **Key Findings**: 
  - The box plot analysis demonstrates clear variations in median IQ scores and data spread across the different test groups.
  - Heatmap visualizations effectively highlight seasonal peaks and long-term upward trends in the temporal datasets.
- **Limitation**: The analysis relies entirely on pre-filtered sample datasets, which may not capture broader external variables or wider population trends.

## 5. Instructions for running the analysis

Tested with Python 3.14 and the package versions in [requirements.txt](requirements.txt).

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.
In Jupyter, open a notebook below and run its cells in order. Each notebook reads the
CSV bundled in its own directory.

- [Activity 7.01](practice01/Activity%207.01/mc664840_Activity7.01.ipynb) uses `flight_details.csv`.
- [Exercise 7.01](practice01/Exercise%207.01/mc664840_Exercise7.01.ipynb) uses `iq_scores.csv`.
- [Exercise 7.02](practice01/Exercise%207.02/mc664840_Exercise7.02.ipynb) uses `northern_surface_temperature.csv`.

The Python cells in all three notebooks were checked with the bundled CSV files.

## 6. Visualization previews

[Monthly flight passengers, 1949–1960](practice01/Activity%207.01/flight_passengers.png) ·
[Northern surface temperature anomalies](practice01/Exercise%207.02/temperature_change.png)
