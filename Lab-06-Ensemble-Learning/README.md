# Machine Learning Lab: Ensemble Learning

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Ensemble Learning and Random Forests* |
| **Assignment** | Lab of 9 December 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`notebook.ipynb`](notebook.ipynb) |

## Overview

This is my finished lab notebook. I used four made-up datasets: `patches` and `shapes` (4,000 points on a plane), `churn` (5,000 customers with 11 features, some of them pure noise) and `wave` (800 noisy points of a smooth curve). I worked on four topics:

1. **Voting**: hard voting, soft voting and the law of large numbers.
2. **Bagging and pasting**: one tree against many trees, and the out-of-bag (OOB) score.
3. **Random forests**: the number of trees, feature importance and Extra-Trees.
4. **Boosting**: AdaBoost with stumps, and gradient boosting with a small learning rate and early stopping.

The notebook is fully run (Restart & Run All). All the code exercises are done, all my answers are written, and I also did the optional mini-project.

## What is inside

### Part 1: Voting

| Exercise | Topic |
|:-:|---|
| 1 | Hard voting, and the law of large numbers with the binomial formula |
| 2 | Soft voting, and what a weak model does to the group |

### Part 2: Bagging, pasting and OOB

| Exercise | Topic |
|:-:|---|
| 3 | One tree against 200 bagged trees, in pictures |
| 4 | Bagging, pasting, `max_samples=0.5`, the OOB score and the 63% check |

### Part 3: Random forests

| Exercise | Topic |
|:-:|---|
| 5 | Forest, single tree and bagging, and what more trees do |
| 6 | Feature importance and Extra-Trees |

### Part 4: Boosting

| Exercise | Topic |
|:-:|---|
| 7 | AdaBoost with 500 stumps, and how it slowly overfits |
| 8 | Gradient boosting on the wave: steps, learning rate and early stopping |

### Part 5: Open questions

Four questions (Q1 to Q4), answered in the notebook.

### Part 6: Mini-project

Option 2: a grid of learning rate and number of trees for gradient boosting, chosen by the validation error.

## Main results

| Experiment | Result |
|---|---|
| Models on `patches` (test accuracy) | Logistic 0.644, SVM 0.758, kNN 0.872, tree 0.896 |
| Voting | Hard 0.885, soft 0.901, soft without logistic 0.905, soft with GaussianNB added 0.865 |
| Law of large numbers | With p = 0.55 the vote reaches 0.988 with 501 voters. With p = 0.45 it falls to 0.012 |
| Single tree and bagging on `shapes` | Test 0.895 and 0.926 |
| Churn: bagging / pasting / bagging with `max_samples=0.5` | Test 0.835 (OOB 0.844) / 0.784 / 0.841 (OOB 0.850) |
| Bootstrap sample check | 2,380 different rows out of 3,750, which is 63.5% |
| Churn: single tree / random forest | Test 0.787 / 0.839 (OOB 0.850). The forest curve is flat from about 25 trees |
| Feature importance | charges 0.291, tenure 0.147, satisfaction 0.139, tickets 0.101. The 7 other features share 0.323 |
| Extra-Trees | Test 0.842, OOB 0.846 |
| AdaBoost, 500 stumps | Best test 0.862 at 147 stumps, final test 0.855, final train 0.871 |
| Gradient boosting, test error (MSE) | Learning rate 1.0 with 200 trees: 0.288 (overfits). 0.1 with 200 trees: 0.200. 0.1 with 20 trees: 0.429 (underfits) |
| Early stopping | 66 trees, validation error 0.189, test error 0.193. With all 500 trees the test error is 0.204 |
| Mini-project | Best mix: learning rate 0.1 with 100 trees, validation error 0.191 |

**Notes**

- The datasets have 5% wrong labels on purpose, so even a perfect model cannot reach 100% on `patches` and `shapes`.
- The churn test set has 1,250 customers and the wave test set has 200 points, so small differences (like 0.003 in accuracy) are just noise.
- Pasting with the default `max_samples=1.0` gives almost equal trees, which is why it acts like a single tree.
- The notebook uses `scipy` for the binomial formula, so it is in `requirements.txt` next to scikit-learn.

## Folder structure

```
.
├── README.md
├── requirements.txt
└── notebook.ipynb
```

## How to run it

You do not need to download any data. All four datasets are made inside the notebook with fixed random seeds, so you get exactly the same numbers as me.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-06-Ensemble-Learning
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

Python 3, NumPy, pandas, SciPy, Matplotlib, scikit-learn and Jupyter. See [`requirements.txt`](requirements.txt).
