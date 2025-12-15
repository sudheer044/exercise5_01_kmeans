# Exercise 5.01 – K-Means Clustering (scikit-learn)

This repository contains the Jupyter Notebook for **Exercise 5.01**, where K-Means clustering is applied to a 2D sample dataset using **scikit-learn**.

## Contents
- `Exercise5_01_KMeans.ipynb` (the only submission file)

## What the notebook does
1. Loads the sample dataset (x, y points).
2. Visualizes the raw points using a scatter plot.
3. Runs K-Means with **k = 3** (with `random_state=8`) and prints:
   - cluster centers (`cluster_centers_`)
   - labels (`labels_`)
4. Plots clustered points along with cluster centers.
5. Runs K-Means with **k = 2** and repeats the same steps.
6. Uses `predict()` to assign clusters for new points (e.g., `[5,5]` and `[0,10]`).

## Requirements
- Python 3
- pandas
- numpy
- matplotlib
- scikit-learn

## How to run
1. Open the notebook in Jupyter.
2. Run: **Kernel → Restart & Run All**
3. Ensure all outputs and plots are visible before submission.

## Submission
Per assignment instructions, only the executed Jupyter Notebook is included in this repository.

