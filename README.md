# Predicting Residential Building Age at Demolition Using Machine Learning: A Spatial Cross-Validation Study in Zurich

## Overview

This repository contains the dataset and Python notebooks for the
research study titled "Predicting Residential Building Age at Demolition
Using Machine Learning: A Spatial Cross-Validation Study in Zurich".

Five machine learning models are implemented: Random Forest, XGBoost,
CatBoost, SVR, and MLP.

## Repository Contents

``` text
zurich_ML_github/
│
├── README.md
├── LICENSE
├── bau550od5501.csv
├── 01_Data_Preparation_and_Analysis.ipynb
├── 02_Model_Development.ipynb
└── 03_Results_Analysis.ipynb
```

## Dataset and License

**Source:** Open Data Stadt Zürich

**Dataset:** Gebäudebestand der Stadt Zürich, tagesaktuelle Einzeldaten
gemäss GWR-Modell.

**URL:** [Open Data Stadt
Zürich](https://data.stadt-zuerich.ch/dataset/bau_gwr_gebaeude_best_od5501)

**Dataset license:** Creative Commons CC0 1.0 Universal (Public Domain
Dedication).

**Dataset export date used in this study:** December 17, 2026.

The source dataset is updated daily. This repository contains the
specific dataset snapshot used in this study, rather than the latest
version available on the Open Data portal.

## Workflow

1.  **Data Preparation:** Data cleaning, sample selection, spatial
    clustering, and exploratory analysis.
2.  **Model Development:** Five machine learning models using nested
    spatial cross-validation (16 spatial clusters, 4 outer folds, and 3
    inner folds).
3.  **Results Analysis:** Model evaluation, statistical analysis,
    feature importance, and SHAP interpretation.

Notebook 02 automatically generates four intermediate CSV files required
by Notebook 03. These files are not included in the repository and are
generated locally during execution:

-   `oof_predictions.csv`
-   `overall_model_performance.csv`
-   `outer_fold_results.csv`
-   `best_parameters.csv`

## Computational Environment

-   Python 3.13.9
-   JupyterLab (Anaconda)
-   NumPy 2.3.5
-   Pandas 2.3.3
-   SciPy 1.16.3
-   Scikit-learn 1.7.2
-   Matplotlib 3.10.6
-   Statsmodels 0.14.5
-   XGBoost 3.4.1
-   CatBoost 1.2.10
-   SHAP 0.54.1
-   Joblib 1.5.2

## Execution

Run the notebooks sequentially:

1.  `01_Data_Preparation_and_Analysis.ipynb`
2.  `02_Model_Development.ipynb`
3.  `03_Results_Analysis.ipynb`

Keep `bau550od5501.csv` in the repository root directory. It must be the
only CSV input file in the root directory. Run the notebooks from the
repository root so that input and output paths resolve correctly.

## Code License

The original code and notebooks in this repository are licensed under
the MIT License (see `LICENSE`). The dataset is separately provided
under the CC0 1.0 license specified by its source. The MIT License
applies to the original code and does not replace or modify the
dataset's license.

## Reproducibility

Fixed random seeds, SHA-256 dataset integrity verification, and
spatially structured validation are implemented to support
reproducibility.
