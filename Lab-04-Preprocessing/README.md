# Machine Learning Lab: Data Preprocessing

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Data Preprocessing* |
| **Assignment** | Lab of 18 November 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`notebook.ipynb`](notebook.ipynb) |

## Overview

This is my finished lab notebook. I worked with a made-up dataset of 5,000 online-store customers (age, income, purchases, city, credit score and a premium flag). The data has real-life problems: missing values, one column that is almost empty, and a few very wrong incomes. I did three things with it:

1. **Missing values**: I checked how bad it was, then filled the holes with the mean, median or mode, and also tried deleting rows.
2. **Scaling**: I tried `MinMaxScaler` and `StandardScaler` and saw why a kNN model needs scaling.
3. **Outliers**: I found them with the IQR rule and compared three ways to handle them: remove, winsorize and log transform.

The notebook is fully executed (Restart & Run All). All the code exercises are done, all my answers are written, and I also did the optional mini-project.

## What is inside

### Part 1: Missing values

| Exercise | Topic |
|:-:|---|
| 1 | How much is missing, and mean vs. median |
| 2 | Filling the holes with mean, median and mode |
| 3 | Deleting rows and columns |

### Part 2: Scaling

| Exercise | Topic |
|:-:|---|
| 4 | The two scalers and what outliers do to them |
| 5 | kNN with and without scaling |

### Part 3: Outliers (IQR rule)

| Exercise | Topic |
|:-:|---|
| 6 | Finding the outliers in `income` |
| 7 | Remove, winsorize or log transform, and other multipliers |
| 8 | The full pipeline: winsorize, standardize, kNN |

### Part 4: Open questions

Four questions (Q1 to Q4), answered in the notebook.

### Part 5: Mini-project

Option 2: how many incomes get flagged for IQR multipliers from 1.0 to 3.0.

## Main results

| Experiment | Result |
|---|---|
| Missing values | About 4 to 5.5% in age, income, purchases and city, and 45.4% in credit_score. Only 44.3% of customers are complete |
| Mean vs. median of income | 36,361 vs. 32,655, so a few rich customers pull the mean up. Age is balanced (41.9 vs. 42.1) |
| Income filled with median / mean | The median stays 32,655 with the median, but moves to 33,417 with the mean |
| Deleting incomplete rows | 2,217 of 5,000 customers are left (44.3%). Without credit_score, 4,062 are left |
| MinMaxScaler on income | 99.3% of customers end up below 0.1 because of the outliers |
| kNN test accuracy | No scaling 0.748, standardized 0.883, only income standardized 0.877, only age standardized 0.748 |
| IQR rule on income | Limits 810 and 67,223, 187 values flagged (181 high, 6 low), all 12 planted errors found |
| Mean / median of income | Original 36,164 / 32,655, winsorized 35,028 / 32,655, removed 33,860 / 32,655, log 10.40 / 10.39 |
| Other multipliers | Multiplier 3.0 flags 28 incomes. The 1.5 rule on age flags 37 real values (71.3 to 80) |
| Full pipeline | Winsorized and standardized kNN 0.881, vs. 0.883 with scaling only |
| Mini-project, multiplier 1.0 / 1.5 / 2.0 / 2.5 / 3.0 | 378 / 187 / 87 / 51 / 28 flagged incomes |

**Notes**

- The kNN test set has 1,250 customers, so a difference of 0.002 is about 2 customers. That is too small to mean anything.
- I fit the scaler on the training data only, so no information from the test set leaks in.
- No single IQR multiplier finds only the planted errors. The high errors need a multiplier above about 7, but then the low errors are missed, so a simple rule like "income below 1,000" is also needed.
- The plotting helper uses `orientation="horizontal"` in `boxplot`, so you need Matplotlib 3.10 or newer.

## Folder structure

```
.
├── README.md
├── requirements.txt
└── notebook.ipynb
```

## How to run it

You do not need to download any data. The dataset is created inside the notebook with a fixed random seed, so you get exactly the same numbers as me.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-04-Preprocessing
```

Create and activate a virtual environment (optional, but I recommend it):

**Linux/macOS**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows**

```powershell
python -m venv .venv
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r ../requirements.txt
```

Start Jupyter:

```bash
jupyter notebook notebook.ipynb
```

Then choose **Kernel → Restart & Run All**.

## Environment

Python 3, NumPy, pandas, Matplotlib, scikit-learn and Jupyter. See [`requirements.txt`](requirements.txt).
