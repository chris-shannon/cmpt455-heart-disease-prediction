# Heart Disease Prediction Project

This project explores and models heart-disease data with Jupyter notebooks.

We are using the [Kaggle: Personal Key Indicators of Heart Disease](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease/data) dataset.

We want heart_2022_with_nans.csv.zip. It is the second data set on page as time of writing.

Keep it in zipped form

Place it in  `data/raw/` folder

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

## Start Jupyter

With the environment activated, from the project root:

```bash
jupyter notebook
```

This opens Jupyter in your browser, using the library versions from `requirements.txt`. (Alternatively, open the folder in VS Code and select the `.venv` kernel.)

## Run the notebooks
The order is:
- `3.2 preprocessing.ipynb`
- `3.1 exploration.ipynb`
- `4 modeling.ipynb`

(3.2 runs before 3.1 as 3.1 compares cleaned to raw data)

## Deactivate the environment

```bash
deactivate
```