# Machine Learning Lab: Decision Trees

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Decision Trees* |
| **Assignment** | Lab of 16 November 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`notebook.ipynb`](notebook.ipynb) |

## Overview

This repository contains my completed lab notebook. It applies the techniques from the lecture to the wine dataset (178 wines, 3 cultivars, 13 chemical features) and to synthetic data, and covers four topics:

1. **Training and reading a decision tree**: nodes, `samples`, `value`, Gini impurity and decision regions.
2. **Class probabilities** estimated from the leaf a new instance reaches.
3. **CART and regularization**: overfitting, `max_depth` and `min_samples_leaf`, on wine and on `make_moons`.
4. **Decision tree regression**: the step function and the effect of the tree size.

The notebook is submitted fully executed (Restart & Run All), with all code exercises completed, all written answers filled in and the optional mini-project (depth curve) done.

## Contents

### Part 1: Training and visualizing a decision tree (wine, flavanoids and proline)

| Exercise | Topic |
|:-:|---|
| 1 | Depth-2 tree: root split, leaves and what `samples` means |
| 2 | Gini impurity computed by hand for three nodes |
| 3 | Decision regions and why the boundaries are parallel to the axes |

### Part 2: Estimating class probabilities

| Exercise | Topic |
|:-:|---|
| 4 | From the leaf to the probabilities, checked against `predict_proba` |

### Part 3: CART, overfitting and regularization

| Exercise | Topic |
|:-:|---|
| 5 | Unrestricted vs. regularized trees on wine: train accuracy, test accuracy, leaves |
| 6 | The `make_moons` demonstration and a sweep of `min_samples_leaf` |

### Part 4: Decision tree regression

| Exercise | Topic |
|:-:|---|
| 7 | The step function: depth 2 and 3, no restrictions and `min_samples_leaf=10` |

### Part 5: Open questions

Four conceptual questions (Q1 to Q4), answered in the notebook. Two of them (Q2 and Q3) also have a small code cell that checks the claim.

### Part 6: Mini-project

Option 1, the depth curve: train and test accuracy of a tree on wine (all 13 features) for `max_depth` from 1 to 12.

## Key results

| Experiment | Result |
|---|---|
| Depth-2 tree, flavanoids and proline | Root split proline ≤ 755, 4 leaves, training accuracy 0.916 |
| Gini impurity by hand | Root 0.658, small leaf 0.375, big leaf 0.065, matching the values stored in the tree |
| New wine (flavanoids 1.0, proline 500) | Leaf with counts [0, 3, 36], probabilities 0 / 0.077 / 0.923, predicted class_2 |
| Wine, 13 features, train / test / leaves | No restrictions 1.000 / 0.956 / 8, `max_depth=2` 0.940 / 0.867 / 4, `max_depth=3` 0.992 / 0.956 / 7, `min_samples_leaf=5` 0.970 / 0.956 / 6 |
| Moons, no restrictions vs. `min_samples_leaf=5` | Train 1.000 vs. 0.947, test 0.898 vs. 0.920 |
| Moons, sweep of `min_samples_leaf` | Best test accuracy 0.935 at 2, and 0.920 at 5 (my choice, a simpler tree). Test accuracy drops to 0.796 at 15 |
| Regression, leaves / training MSE | Depth 2: 4 / 0.0199, depth 3: 8 / 0.0111, no restrictions: 200 / 0.0000, `min_samples_leaf=10`: 15 / 0.0077 |
| Q2: Gini vs. error rate (wine root) | Gini impurity 0.658, majority-vote error 0.601, so they are not equal |
| Q3: proline divided by 1000 | Same tree structure, thresholds divided by 1000, identical predictions on all 178 wines |
| Mini-project, depth curve | Test accuracy reaches 0.956 at depth 3 and stays flat from there, while training accuracy reaches 1.000 at depth 4 |

**Notes**

- The wine test set has only 45 wines, so small differences in test accuracy (one wine is about 2%) are noisy. Cross-validation would be a more reliable evaluation.
- In Exercise 6 the sweep of `min_samples_leaf` is judged on the same 1000-point test set, so the chosen value is slightly optimistic.
- Recent versions of scikit-learn store the class proportions in `tree_.value` instead of the counts. The notebook multiplies them by `n_node_samples` to show the counts.
- In the regression exercise the added noise has variance 0.01, so a training MSE far below that (like 0.0077 or 0.0000) is a sign of fitting noise.

## Repository structure

```
.
├── README.md
├── requirements.txt
└── notebook.ipynb
```

## Reproducing the Results

No external datasets are required. The wine dataset and `make_moons` come from `sklearn.datasets`, and the other datasets are generated in the notebook with fixed random seeds.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-03-Decision-Trees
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
jupyter notebook 03-Lab_DecisionTrees_completed.ipynb
```

Then select **Kernel → Restart & Run All**.

## Environment

Python 3, NumPy, pandas, Matplotlib, scikit-learn and Jupyter. See [`requirements.txt`](requirements.txt).
