# Machine Learning Lab: Feature Transformation and Dimensionality Reduction

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Data Preprocessing* |
| **Assignment** | Lab of 2 December 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`notebook.ipynb`](notebook.ipynb) |

## Overview

This is my finished lab notebook. I used two made-up datasets: 5,000 apartments (to predict the price with linear regression) and 5,000 machines with 20 sensors each (to predict a failure). I did two things with them:

1. **Feature transformation**: I tried the log transform on the apartment features, and saw when it helps and when it hurts.
2. **PCA on the sensors**: I looked at the explained variance, the loadings and the scatter plot, used the components in a logistic regression, and saw what happens when you forget to standardize.

The notebook is fully executed (Restart & Run All). All the code exercises are done, all my answers are written, and I also did the optional mini-project.

## What is inside

### Part 1: Feature transformation (apartments)

| Exercise | Topic |
|:-:|---|
| 1 | Which features are skewed, and why the balcony column is strange |
| 2 | The log transform in action: `log` for the distance and `log1p` for the balcony |
| 3 | When the log transform makes things worse (`log(area)`) |

### Part 2: PCA (sensors)

| Exercise | Topic |
|:-:|---|
| 4 | Explained variance, scree plot, loadings and the first two components |
| 5 | Logistic regression on k components, and the standardization trap |

### Part 3: Open questions

Four questions (Q1 to Q4), answered in the notebook.

### Part 4: Mini-project

Option 2: the sparsity path of an L1 logistic model for C between 0.001 and 1.

## Main results

| Experiment | Result |
|---|---|
| How uneven each feature is (skewness) | area 0.01, year 0.13, dist_km 1.91, balcony_m2 1.38. 60.4% of the apartments (3,020) have no balcony |
| Linear regression, raw features | Test error (MSE) 93.5 million, a typical miss of 9,669 euros (RMSE) |
| With `log(dist_km)` | MSE 58.9 million |
| With `log(dist_km)` + `log1p(balcony_m2)` | MSE 47.4 million (RMSE 6,887), R² = 0.9766. `np.log` on the balcony gives 3,020 infinities |
| Also `log(area)` | Error 95.9 million, which is 2.0 times worse |
| PCA on the standardized sensors | The first 5 components keep 33.3%, 23.0%, 5.2%, 5.1% and 5.1% of the information. The first 2 give 56.3%, and 15 are needed for 95% |
| Loadings | PC1 is the 8 temperature sensors (about 0.35 each), PC2 is the 6 pressure sensors (about 0.41 each) |
| Logistic regression test accuracy | All 20 sensors 0.818, guessing "no failure" 0.755, 1 component 0.755, 2 components 0.818, RFE with 2 sensors 0.809 |
| PCA on the raw sensors | PC1 and PC2 explain 79.2% and 2.4%, accuracy 0.754. With MinMax scaling it is 0.818 again |
| Mini-project, L1 path | 0 / 5 / 10 / 13 sensors at C = 0.001 / 0.0022 / 0.0046 / 0.01, with test accuracy 0.755 / 0.770 / 0.810 / 0.822 |

**Notes**

- The notebook uses some variables (`Xs_train`, `feat_names`, the RFE and L1 results) from a feature-selection part that is not in this file. I added two cells that create them: a 75/25 split of the sensor data, a scaler fitted on the training data only, and a filter, RFE and L1 on the same 20 sensors.
- The test set has 1,250 samples, so a difference of 0.01 in accuracy is small and I would not trust it too much.
- The L1 model uses `penalty="l1"` with the `liblinear` solver. Newer scikit-learn versions may show a warning about `penalty`, but it still works.
- The plotting code uses `orientation="horizontal"` in an earlier lab, so you need Matplotlib 3.10 or newer for the whole repository.

## Folder structure

```
.
├── README.md
├── requirements.txt
└── 05-Lab-Preprocessing-2_completed.ipynb
```

## How to run it

You do not need to download any data. Both datasets are created inside the notebook with fixed random seeds, so you get exactly the same numbers as me.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-05-Feature-Transformation-PCA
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
jupyter notebook 05-Lab-Preprocessing-2_completed.ipynb
```

Then choose **Kernel → Restart & Run All**.

## Environment

Python 3, NumPy, pandas, Matplotlib, scikit-learn and Jupyter. See [`requirements.txt`](requirements.txt).
