# Machine Learning Labs

This repository contains my solutions and implementations for the Machine Learning laboratory sessions at the University of Messina.

Each lab has its own folder with the finished notebook and a README that explains what I did and what I found.

## Topics Covered

- Polynomial and Logistic Regression
- Support Vector Machines (SVM)
- Decision Trees
- Data Preprocessing
- Ensemble Learning
- Unsupervised Learning (k-means and DBSCAN)

## Labs

| Lab | Topic |
|:-:|---|
| [01](Lab-01-Polynomial-Logistic-Regression) | Polynomial and logistic regression |
| [02](Lab-02-SVM) | Support Vector Machines |
| [03](Lab-03-Decision-Trees) | Decision Trees |
| [04](Lab-04-Preprocessing) | Missing values, scaling and outliers |
| [05](Lab-05-Preprocessing-2) | Feature transformation and PCA |
| [06](Lab-06-Ensemble-Learning) | Voting, bagging, random forests and boosting |
| [07](Lab-07-Unsupervised-Learning) | Clustering with k-means and DBSCAN |

## Technologies

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## How to Run

You do not need to download any data, because every notebook makes its own data with fixed random seeds.

```bash
git clone https://github.com/nasywaarr/unime-machine-learning-labs.git
cd unime-machine-learning-labs
pip install -r requirements.txt
jupyter notebook
```

Then open the notebook of the lab you want and choose **Kernel → Restart & Run All**.
