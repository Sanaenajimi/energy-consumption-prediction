# Energy consumption · Multiple linear regression

How much of the variation in energy use can building characteristics explain? I fit a linear model using floor area, building type, occupancy, appliance count, temperature and day of week.

**100 rows · 80 training examples · 20 test examples**

## Reading the result

The notebook compares predictions with observed consumption and reports an R² close to 1. The very small residuals and near-round coefficients suggest a formula-like relationship in this sample. A useful next test would be to evaluate on independently collected buildings before using the model for planning.

[Open notebook](Energy_consumption.ipynb) · [Inspect CSV](test_energy_data.csv) · [More projects](https://github.com/Sanaenajimi/Sanaenajimi.github.io)

## Run locally

Keep the notebook and CSV together. From the repository root, run:

```bash
python -m pip install jupyterlab pandas numpy matplotlib statsmodels scikit-learn
python -m jupyter lab Energy_consumption.ipynb
```

The train/test split uses random seed 42. Results above refer to the saved notebook outputs.
