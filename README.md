# Welding Bead Geometry Prediction

This project uses Machine Learning to predict the geometry of welding beads based on process parameters. The study utilizes a Taguchi L27 Orthogonal Array dataset to model the relationships between input parameters and the resulting bead characteristics.

## Project Overview

The goal is to predict three key bead dimensions:
1. **Bead Height (mm)**
2. **Bead Width (mm)**
3. **Bead Depth (mm)**

Based on four input parameters:
* **Weld Speed (mm/s)**
* **Torch Angle (TA) (deg)**
* **Wire Feed (m/min)**
* **Voltage (V)**

## Repository Structure

* `l27.ipynb`: Main Jupyter notebook containing data preprocessing, model training, and evaluation.
* `L27.xlsx`: The experimental dataset (Taguchi L27 array).
* `README.md`: Project documentation.

## Models Implemented

We compared several regression techniques to find the most accurate model:
* **Artificial Neural Network (ANN)**
* **K-Nearest Neighbors (KNN)**
* **Support Vector Regression (SVR)**
* **Random Forest (RF)**
* **Hybrid Model**: A stacked ensemble combining XGBoost and Random Forest with a Linear Regression meta-model.

## Results

The models were evaluated using R², MSE, RMSE, and MAE. Detailed performance metrics and visualizations (Actual vs. Predicted, Correlation Heatmaps, etc.) can be found in the notebook.

## How to Use

1. Ensure you have the following libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn tensorflow xgboost
   ```
2. Open `l27.ipynb` in Jupyter Notebook or Google Colab.
3. Run the cells to reproduce the analysis and results.
