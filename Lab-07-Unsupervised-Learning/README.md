# Machine Learning Lab: Clustering with k-means and DBSCAN

![Python](https://img.shields.io/badge/python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-orange) ![Jupyter](https://img.shields.io/badge/notebook-Jupyter-informational)

| | |
|---|---|
| **Course** | Machine Learning, module *Unsupervised Learning* |
| **Assignment** | Lab of 16 December 2026 |
| **Submitted to** | Prof. Giacomo Fiumara |
| **Author** | Nasywa Ramadhani, 574106 |
| **Deliverable** | [`notebook.ipynb`](notebook.ipynb) |

## Overview

This is my finished lab notebook. I used three made-up datasets: 5,000 customers in 5 groups (income and spending), two half-moons with 200 random background points, and a "pinwheel" of three long arms. Because the data is made up, I know the true groups, so I could check every result with the adjusted Rand index (ARI). The ARI is 1 when my groups match the true groups, and close to 0 when they do not. I worked on three topics:

1. **k-means**: fitting, hard and soft clustering, bad starts, mini-batch k-means, choosing k and scaling.
2. **The limits of k-means**: long arms, moons and features in different units.
3. **DBSCAN**: choosing `eps`, finding anomalies, making a classifier for new points, and the problem with different densities.

The notebook is fully run (Restart & Run All). All the code exercises are done, all my answers are written, and I also did the optional mini-project.

## What is inside

### Part 1: First date with k-means

| Exercise | Topic |
|:-:|---|
| 1 | Fit, centroids and a check against the true groups |
| 2 | Hard and soft clustering, and the Voronoi plot |

### Part 2: Starts, inertia and mini-batch

| Exercise | Topic |
|:-:|---|
| 3 | Bad random starts against k-means++ |
| 4 | MiniBatchKMeans on 50,000 points |

### Part 3: Choosing k

| Exercise | Topic |
|:-:|---|
| 5 | The elbow curve |
| 6 | Silhouette score and silhouette diagrams |

### Part 4: The limits of k-means

| Exercise | Topic |
|:-:|---|
| 7 | The pinwheel and the moons |
| 8 | Why you must scale the features |

### Part 5: DBSCAN

| Exercise | Topic |
|:-:|---|
| 9 | `eps` too small, right and too big |
| 10 | Choosing `eps` with the k-distance plot |
| 11 | A classifier for the new points, because DBSCAN has no `predict` |
| 12 | DBSCAN against k-means on the pinwheel |

### Part 6: Open questions

Four questions (Q1 to Q4), answered in the notebook.

### Part 7: Mini-project

Option 1: how much the result of DBSCAN changes with `eps` on the moons, for `eps` from 0.04 to 0.20.

## Main results

| Experiment | Result |
|---|---|
| k-means, k = 5 on the customers | Inertia 361,482, ARI 0.992, only 15 of 5,000 customers in the wrong cluster |
| Ten single random starts | 9 reach the best inertia, one is stuck at 3.67 times worse. One k-means++ start reaches the best |
| MiniBatchKMeans, k = 20 / 50 | 3.8 times / 19.7 times faster, with inertia 1.000 / 1.010 times the normal one |
| Elbow | Drops of 41.8%, 42.7%, 48.2% and 63.0% up to k = 5, then 8% to 11%. The elbow is at 5 |
| Silhouette score / ARI | Both best at k = 5 (0.701 / 0.992). At k = 4: 0.612 / 0.756 |
| Pinwheel, k-means k = 3 / k = 4 | ARI 0.508 / 0.443, inertia 14,945 / 10,182 |
| Moons, k-means k = 2 | ARI 0.211 |
| Income in euros, without / with scaling | ARI 0.511 / 0.991 |
| DBSCAN on the moons, eps 0.05 / 0.08 / 0.15 | 4 / 2 / 2 clusters, 9.2% / 4.9% / 3.6% anomalies. At 0.15 the moons merge (cluster sizes 3,081 and 5, ARI 0.005) |
| 5-NN distance, moons / background | Median 0.027 / 0.221, and the knee is around 0.06 to 0.1 |
| Classifier for new points | 2,990 core instances. Plain prediction [1, 1, 0, 1], with the 0.15 limit [1, 1, -1, -1] |
| DBSCAN on the pinwheel | 5 clusters, 24.9% anomalies (19.3%, 20.0% and 46% of the three arms), ARI 0.742 on the kept points |
| Mini-project, eps from 0.04 to 0.20 | Clean 2 moons from 0.07 to 0.12 (ARI 0.951 to 0.963), one cluster at 0.13, ARI about 0.005 from 0.14 to 0.17 |

**Notes**

- The ARI of DBSCAN uses only the points it keeps, so it is not a fair comparison with k-means, which labels all the points.
- The times in Exercise 4 change a little on each run and each computer. The speed-up stays in the same range.
- I did not time DBSCAN, so my answer about its computing cost is general, not measured.
- The datasets are made inside the notebook with fixed seeds. Run the setup cells in order, because they share one random generator.

## Folder structure

```
.
├── README.md
├── requirements.txt
└── notebook.ipynb
```

## How to run it

You do not need to download any data. All three datasets are made inside the notebook with fixed random seeds, so you get the same numbers as me.

Clone the repository:

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs/Lab-07-Unsupervised-Learning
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
