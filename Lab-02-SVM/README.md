# Machine Learning Lab: Support Vector Machines

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Support Vector Machines* |
| **Assignment** | Lab of 11 November 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`02-Lab_SVM_completed.ipynb`](02-Lab_SVM_completed.ipynb) |

## Overview

This repository contains my completed lab notebook. It applies the techniques from the lecture to the Iris dataset and to synthetic data, and covers three topics:

1. **Linear SVM classification**: maximum margin, support vectors, feature scaling, and the soft margin controlled by C.
2. **Nonlinear classification**: adding polynomial features and using a linear SVM on `make_moons`.
3. **SVM regression**: the ε-tube and how ε changes the number of support vectors.

The notebook is submitted fully executed (Restart & Run All), with all code exercises completed and all written answers filled in.

## Contents

### Part 1: Linear SVM classification (Iris dataset, petal features)

| Exercise | Topic |
|:-:|---|
| 1 | Maximum-margin street on setosa vs. versicolor: support vectors and street width |
| 2 | The scaling trap: the same SVM with and without `StandardScaler` |
| 3 | Support vectors really matter: removing them vs. removing random flowers |
| 4 | An outlier and the soft margin: C = 1000 vs. C = 1 |
| 5 | The C hyperparameter on versicolor vs. virginica (C = 0.01, 1, 100) |

### Part 2: Nonlinear classification

| Exercise | Topic |
|:-:|---|
| 6 | A 1D dataset that becomes separable after adding the feature x² |
| 7 | Polynomial pipeline on `make_moons`: effect of the degree and of C |

### Part 3: SVM regression

| Exercise | Topic |
|:-:|---|
| 8 | The ε-tube on a noisy quadratic dataset (ε = 0.05, 0.1, 0.5) |

### Part 4: Open questions

Five conceptual questions (Q1 to Q5), answered in the notebook.

## Key results

| Experiment | Result |
|---|---|
| Setosa vs. versicolor, C = 1000 | 2 support vectors (flowers 44 and 98), street width ≈ 1.30, training accuracy 1.00 |
| Scaling trap | Without scaling the boundary is almost flat and ignores x0. With `StandardScaler` it becomes diagonal and uses both features |
| Removing support vectors | The coefficients change from (-1.294, -0.824) to (-1.077, -0.615). Removing 2 random non-support flowers gives the identical model |
| Outlier, C = 1000 / C = 1 | Street width 0.40 / 1.59, training accuracy 0.99 for both |
| Versicolor vs. virginica, C = 0.01 / 1 / 100 | Support vectors 74 / 18 / 7, street width 3.74 / 0.72 / 0.22, test accuracy 0.92 / 0.88 / 0.84 |
| 1D dataset | Accuracy 0.556 on x alone, 1.000 with (x, x²), boundary at x² ≈ 6.5 |
| `make_moons`, polynomial SVM | Training accuracy 0.86 (degree 1), 0.97 (degree 3), 0.98 (degree 10), 0.85 (degree 3 with C = 0.01) |
| SVR, C = 1, ε = 0.05 / 0.1 / 0.5 | Support vectors 71 / 55 / 2 |

**Notes**

- The widths in Exercise 2 are in different units (original units without scaling, standardised units with it), so the plots are the fair comparison, not the numbers.
- The test accuracies in Exercise 5 come from only 25 flowers, so they are a noisy estimate. Cross-validation would be a more reliable evaluation.
- The `make_moons` accuracies in Exercise 7 are training accuracies, so the degree-10 score does not show how well it generalises.

## Repository structure

```
.
├── README.md
├── requirements.txt
└── notebook.ipynb
```

## Reproducing the Results

No external datasets are required. Iris and `make_moons` are loaded directly from `sklearn.datasets`, and the other datasets are generated in the notebook with fixed random seeds.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-02-SVM
```

Create and activate a virtual environment (optional but recommended):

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

Install the project dependencies:

```bash
pip install -r ../requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook 02-Lab_SVM_completed.ipynb
```

Then select **Kernel → Restart & Run All**.

## Environment

Python 3.12, NumPy, Matplotlib, scikit-learn and Jupyter. See [`requirements.txt`](requirements.txt).
