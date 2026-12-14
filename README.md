# Clustering Algorithm Comparison

An academic machine learning exercise comparing unsupervised clustering methods on synthetic two-dimensional data. This is collaborative coursework by Mostafa Sbetan and Islam Baloom.

## Overview

- Generate synthetic blobs, moons and ring-shaped data.
- Standardize features with `StandardScaler`.
- Compare K-Means, Agglomerative Clustering and DBSCAN.
- Explore hyperparameters and evaluate configurations using silhouette scores.
- Track experiments with MLflow and visualize clusters with Matplotlib.
- Export experiment results to Excel.

## Technologies

Python, NumPy, pandas, scikit-learn, Matplotlib, MLflow, Jupyter / Google Colab.

## Getting started

Open `mostafa_sbetan_ex3.ipynb` in Google Colab and run the cells in order. For local Jupyter use, install dependencies with:

```bash
pip install numpy pandas scikit-learn matplotlib mlflow openpyxl jupyter
```

The final download cell is specific to Google Colab and can be skipped locally.

## Evaluation notes

Silhouette scores are used to compare configurations. DBSCAN noise labels are included in the current score calculation; a future improvement is to report noise coverage and scores excluding noise separately. The notebook is an academic experiment, not a production-ready clustering system.
