# Data Instructions

This analysis uses the **UCI Wine Quality dataset** (combined red and white wines, 6,497 observations, 11 physicochemical predictors plus a sensory quality score). The data is public and is not committed to this repository.

To reproduce:

1. Download the red and white wine CSVs from the UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/186/wine+quality (also mirrored on Kaggle as "Wine Quality").
2. Combine them into a single file named `wine_quality.csv` with the original column names (e.g., `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `pH`, `sulphates`, `alcohol`, `quality`).
3. Place `wine_quality.csv` in the repository root, alongside the notebook.
4. Install dependencies (`pip install -r requirements.txt`) and run `wine_quality_analysis.ipynb` top to bottom.

**Attribution:** P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis. Modeling wine preferences by data mining from physicochemical properties. *Decision Support Systems*, 47(4):547-553, 2009.
