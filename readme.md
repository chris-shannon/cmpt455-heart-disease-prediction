# Heart Disease Prediction Project

This project explores and models heart-disease data with Jupyter notebooks.

We are using the [Kaggle: Personal Key Indicators of Heart Disease](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease/data) dataset.

We want heart_2022_with_nans.csv.zip. It is the second data set on page as time of writing.

Keep it in zipped form

Place it in  `data/raw/` folder

If the data/raw/ and figure folders are missing, create them from the project root:

```bash
mkdir -p data/raw data/processed data/post-feature-selection figures/eda figures/preprocessing figures/modeling
```

On Windows (PowerShell):

```powershell
mkdir data/raw, data/processed, data/post-feature-selection, figures/eda, figures/preprocessing, figures/modeling -Force
```

## Setup

From the project root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, create and activate the environment with:

```powershell
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```


## Run the notebooks
Run the notebooks in this order (the second uses files the first creates):
1. `exploration and preprocessing.ipynb`: exploratory data analysis, cleaning and preprocessing; writes the processed data to `data/processed/`
2. `analysis and evaluation.ipynb`: clustering, outlier detection, feature selection, classification and hyperparameter tuning

## Deactivate the environment

```bash
deactivate
```