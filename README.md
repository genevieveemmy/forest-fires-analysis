# Forest Fires Analysis

## Project Overview

This project explores the Forest Fires dataset to understand patterns associated with forest fire burned area in the northeast region of Portugal. It uses exploratory data analysis, regression and classification techniques to examine the data and evaluate how well different models predict burned area.

## Objectives

- Explore the dataset and identify important patterns.
- Investigate relationships between weather, environmental variables and burned area.
- Build regression models to predict burned area.
- Use Logistic Regression to classify observations based on the median burned area.
- Evaluate and compare model performance.

## Dataset

The project uses the **Forest Fires dataset** from the UCI Machine Learning Repository.

- **Source:** [UCI Machine Learning Repository – Forest Fires](https://archive.ics.uci.edu/dataset/162/forest+fires)
- **Original authors:** Paulo Cortez and Aníbal Morais (2007)
- **Observations:** 517
- **Features:** 12 predictors and 1 target variable (`area`)
- **Target:** Burned forest area, measured in hectares.

The dataset contains meteorological, spatial and temporal information. The burned-area variable is highly skewed, so a log transformation was applied during the analysis.

## Methods and Tools

**Programming language:** Python

**Libraries:**
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- ucimlrepo

### Models

- Multiple Linear Regression
- Ridge Regression
- Lasso Regression
- Polynomial Regression
- Interaction Regression
- Logistic Regression

## Key Findings

- Burned area is highly right-skewed, with many observations recording zero burned area.
- Ridge Regression achieved the best test performance among the regression models evaluated, although its predictive performance was modest.
- Logistic Regression achieved 53.40% accuracy, slightly below the 55.34% majority-class baseline.
- Overall, the results show that predicting burned area using the available variables is challenging.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/162/forest+fires), or retrieve it using `ucimlrepo`:

   ```python
   from ucimlrepo import fetch_ucirepo
   import pandas as pd

   # Fetch the Forest Fires dataset
   forest_fires = fetch_ucirepo(id=162)

   # Combine features and target into one DataFrame
   df = pd.concat(
       [forest_fires.data.features, forest_fires.data.targets],
       axis=1
   )

   # Save the dataset
   df.to_csv("forestfires.csv", index=False)
   ```

4. Open `ForestFiresProject.ipynb` in Jupyter Notebook or JupyterLab and run the cells.

## Repository Contents

- `ForestFiresProject.ipynb` – Complete data analysis, preprocessing, modelling and evaluation.
- `README.md` – Project overview and instructions.
- `requirements.txt` – Python dependencies.

## References

Cortez, P., & Morais, A. (2007). *Forest Fires* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5D88D.

The dataset is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

## Academic Note

This project was completed as part of an academic summative assessment.
