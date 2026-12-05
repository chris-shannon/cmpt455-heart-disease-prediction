# Heart Disease Prediction Project

This project explores and models heart-disease data with Jupyter notebooks.

We are using the [Kaggle: Personal Key Indicators of Heart Disease](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease/data) dataset.

The 2022 dataset with missing data is included in compressed form as `data/raw/heart_2022_with_nans.csv.zip`

Processed data is also included in `data/processed` and  `data/post-feature-selection` which is created by running `3.2 preprocessing.ipynb` and `4.3 feature_selection.ipynb` respectively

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
The recommended order is:
- `3.1 exploration.ipynb`
- `3.2 preprocessing.ipynb`
- `4.1 clustering.ipynb`
- `4.2 outlier_detection.ipynb`
- `4.3 feature_selection.ipynb`
- `4.4 classification.ipynb`

## Deactivate the environment

```bash
deactivate
```