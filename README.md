# Retail Product Preprocessing

A scikit-learn practice notebook that cleans a deliberately messy synthetic retail
dataset — encoding categorical columns, imputing missing values, and scaling
features in preparation for modelling.

## Dataset

`synthetic_dataset.csv` — 4,362 rows, 5 columns. Generated data with missing
values injected on purpose, so there is nothing private in it.

| Column | Type | Notes |
| --- | --- | --- |
| `Category` | text | `A`–`D`, ~63% missing |
| `Price` | float | ~4% missing |
| `Rating` | float | 1–5, ~47% missing |
| `Stock` | text | `In Stock` / `Out of Stock`, ~31% missing |
| `Discount` | float | 0–50, ~9% missing |

## What the notebook does

1. Loads the CSV with pandas and inspects it via `df.info()` and `value_counts()`.
2. Encodes the `Stock` column — first mapping `In Stock` / `Out of Stock` to
   booleans, then applying `LabelEncoder`.
3. Imputes missing `Price`, `Rating`, and `Discount` values using
   `SimpleImputer(strategy='mean')`.
4. Explores the `Category` distribution and plots each numeric feature by
   category as a boxplot.
5. Fills missing `Category` values with a placeholder label.
6. Splits into train/test sets — 80/20, `random_state=42`.
7. Scales features with `StandardScaler`, then demonstrates `minmax_scale`
   as an alternative.

## Installation

```bash
git clone https://github.com/<your-username>/retail-product-preprocessing.git
cd retail-product-preprocessing

python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook "sikit learn.ipynb"
```

Run the cells top to bottom. See **Known issues** below before you do — a few
cells do not currently execute cleanly.

## Project structure

```
.
├── sikit learn.ipynb       # The preprocessing walkthrough
├── synthetic_dataset.csv   # Input data (4,362 rows)
├── requirements.txt        # Python dependencies
└── .gitignore
```

## Known issues

This is a work-in-progress learning notebook. Some cells are known to fail:

- **Hardcoded data path** — the notebook reads
  `D:\python\retail product\synthetic_dataset.csv`. Change it to
  `pd.read_csv("synthetic_dataset.csv")` after cloning.
- **Missing seaborn import** — the boxplot cell calls `sns.boxplot` but
  `import seaborn as sns` never appears, so it raises `NameError`.
- **`fillna` with `inplace=True`** — `df['Category'] = df['Category'].fillna(..., inplace=True)`
  assigns `None` to the column, because `inplace=True` returns nothing. Use
  `df['Category'] = df['Category'].fillna('Unassigned')`.
- **DataFrame sliced like a NumPy array** — `X = df[:, :-1]` raises a
  `TypeError` on a pandas DataFrame. Use `df.iloc[:, :-1]`.

## Requirements

Python 3.9+, plus:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter
