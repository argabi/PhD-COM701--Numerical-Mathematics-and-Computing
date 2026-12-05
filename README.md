# Accuracy of Basic Statistics in Low-Precision Floating-Point Arithmetic

**A comparison of naive and stable algorithms**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/argabi/PhD-COM701--Numerical-Mathematics-and-Computing/blob/master/PhD-COM701.ipynb)

Research project for the PhD course **COM701 – Numerical Mathematics and Computing**.

## About

Modern hardware often uses low-precision numbers (such as `float16` and `bfloat16`) to save memory and time. This project measures how much accuracy is lost when basic statistics are computed in these formats, and how much of that loss can be recovered by using numerically stable algorithms instead of the naive formulas.

- **Precisions:** `float16`, `bfloat16`, `float32`, `float64` (reference)
- **Statistics:** mean, variance, correlation, linear regression
- **Methods:** naive formulas vs. stable versions (shifted/scaled and pairwise methods, plus an integer/fraction split method)
- **Data:** real household electricity measurements (about 2 million rows)

## Repository contents

| File | Description |
|------|-------------|
| `NOTEBOOK_NAME.ipynb` | Full project: code, results, figures, and discussion |
| `README.md` | This file |

## How to run

1. Click the **Open in Colab** button above (or open the notebook in Google Colab).
2. Choose **Runtime > Run all**.

The data set is downloaded automatically, and a full run takes a few minutes. The first code cell prints the NumPy and pandas versions used for the reported results, so results can be compared if versions differ.

To run it locally instead, install Python 3 with `numpy`, `pandas`, and `matplotlib`, then open the notebook in Jupyter.

## Data

Individual Household Electric Power Consumption, UCI Machine Learning Repository.

- Source page: <https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption>
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Optional: to look inside a Parquet file in the browser without code, you can use [ParquetView](https://www.parquetview.com/app).

**Citation (IEEE):**

> G. Hebrail and A. Berard, "Individual Household Electric Power Consumption," UCI Machine Learning Repository, 2006. [Online]. Available: https://doi.org/10.24432/C58K54

## Author

Ali Argabi — PhD student

## License

The code in this repository is released under the [MIT License](LICENSE). The data set keeps its own CC BY 4.0 license.
